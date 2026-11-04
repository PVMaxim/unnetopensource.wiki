# Quotes & Transaction Execution

This guide covers the technical lifecycle of quote discovery, route selection, unsigned transaction construction, hardware card signing, and post-broadcast handling in the United Network Swap engine.

---

## Key Features

- **Concurrent Multi-Provider Racing**: Queries all eligible swap providers simultaneously using `Promise.allSettled`, with `AbortController` cancellation when inputs change.
- **Three-Tier Route Optimization (`chooseQuote`)**: Automatically selects the winning route based on route priority rules, minimum deposit constraints, and maximum net token return.
- **Dynamic ERC-20 Allowance Handling**: Detects whether an approval transaction is required on EVM chains and constructs the necessary approval payload.
- **Hardware-Enforced Security**: Raw unsigned transaction payloads are wrapped in `Request` objects and signed on the physical United Card via NFC or FIDO.
- **Asynchronous Order Tracking**: Post-broadcast hash upload and status polling for cross-chain bridges (`updateOrderAnaUploadHash`).

---

## Data Structures & Type Definitions

### 1. `GetQuoteParams`
Input parameters supplied to `coreSwapService.getQuote()` (`src/api/swap/types.ts`):

```typescript
type GetQuoteParams = {
  fromToken: SwapToken;        // Source token definition
  toToken: SwapToken;          // Destination token definition
  amount: string;              // Human-readable amount (e.g. "0.5", NOT in atomic units)
  accountAddress: string;      // User's sender wallet address on the source chain
  slippage: number;            // Slippage tolerance percentage (e.g. 0.1 for 0.1%)
};
```

Default slippage is configured in `src/api/swap/configs.ts`:

```typescript
export const INITIAL_SLIPPAGE = 0.1; // 0.1% default slippage
```

### 2. `QuoteResponse`
Standardized response returned by each provider's `getQuote()` method:

```typescript
interface QuoteResponse {
  txData: {
    fromTokenAmount: string;       // Input amount in atomic units (wei-equivalent)
    fromTokenDecimal: number;      // Decimals of source token
    toTokenAmount: string;         // Estimated output amount in human-readable units
    toTokenDecimal: number;        // Decimals of destination token
    dex: string;                   // Identifier of the winning provider (SWAP_SERVICES)
    path: string[];                // Route hops or pool addresses
    fee: number;                   // Protocol or provider fee
    feeToken: string;              // Fee asset symbol
    contractAddress: string;       // Spender contract address for ERC-20 approval checks
    logoUrl: string;               // Provider logo icon URL
    chainFee: string;              // Estimated network fee
    depositMin?: string;           // Minimum allowable swap deposit
    depositMax?: string;           // Maximum allowable swap deposit
    amountOutMin: string;          // Slippage-adjusted minimum guaranteed output
    estimatedTime?: number;        // Estimated settlement duration in seconds
    instantRate?: string;          // Direct exchange rate string
    crossSwapPayload?: { method: string }; // Metadata for Fusion Plus atomic swaps
    quote?: SwapQuoteResponse;     // Omniston WebSocket quote object (pass-through)
  };
}
```

### 3. `GetTransactionParams`
Input parameters supplied to `coreSwapService.createTransaction()`:

```typescript
type GetTransactionParams = {
  fromToken: SwapToken;          // Source token
  toToken: SwapToken;            // Destination token
  fromAmount: string;            // Input amount
  amountOutMin: string;          // Guaranteed minimum output from quote
  fromProvider: string;          // Source chain identifier (from SWAP_CHAINS)
  toProvider: string;            // Destination chain identifier (from SWAP_CHAINS)
  slippage: string;              // Slippage percentage as string
  publicKeyCard: CardKeys;       // Ed25519 & Secp256k1 public keys from the United Card
  crossSwapPayload?: any;        // Cross-chain payload (Fusion Plus only)
  quote?: SwapQuoteResponse;     // Required when provider is Omniston (pass quote.txData.quote)
};
```

---

## Quote Discovery Flow

The quote aggregation process in `coreSwapService.getQuote()` proceeds through four distinct stages:

```
[1. Filter Providers] ──> [2. Query in Parallel] ──> [3. chooseQuote() Ranking] ──> [4. Expose Results]
```

### Step 1 — Filter Providers (`checkDirection`)
`CoreSwapService` inspects its internal `_services` array and checks which providers support the selected pair:

```typescript
const supportedServices = this._services.filter((service) =>
  service.checkDirection(params.fromToken, params.toToken)
);

if (supportedServices.length === 0) {
  throw new Error("No swap service supports the selected tokens.");
}
```

### Step 2 — Parallel Request Racing
All filtered providers are queried concurrently using `Promise.allSettled`. Failed queries are silently dropped:

```typescript
const results = (
  await Promise.allSettled(
    supportedServices.map((service) => service.getQuote(params, signal))
  )
)
  .filter(
    (r): r is PromiseFulfilledResult<QuoteResponse> =>
      r.status === "fulfilled" && !!r.value
  )
  .map((r) => r.value);

if (results.length === 0) {
  throw new Error("Not supported direction");
}
```

### Step 3 — Route Optimization (`chooseQuote`)
The winning quote is selected via `chooseQuote` (`src/api/swap/utils/quote.ts`) using a three-tier decision hierarchy:

1. **Route-Specific Priority**: Looks up `serviceDexPriorityByRoute` for a key matching `fromChain|toChain`. If a configured provider returned a valid quote (`toTokenAmount > 0`), it is selected immediately.
   - *Example*: For `TON|TON`, Omniston is always prioritized over Bridgers.
2. **Lowest Minimum Deposit (`depositMin`)**: If no route priority matches, quotes are filtered to prioritize providers with smaller deposit minimums to avoid "amount below threshold" rejections.
3. **Maximum Net Return (`toTokenAmount`)**: Among eligible candidates, the provider offering the highest output amount is crowned the winner.

### Step 4 — Competing Results for UI
All competing quotes are transformed and stored in `coreSwapService.results`:

```typescript
this._servicesResult = results.map((result) => ({
  service: result.txData.dex,
  amount: formatAmount(result.txData.toTokenAmount, 2),
  minAmount: formatAmount(result.txData.depositMin ?? "0", 2),
  maxAmount: formatAmount(result.txData.depositMax ?? "0", 2),
  isSelected: selectedQuote.txData.dex === result.txData.dex,
}));
```

This data is rendered in the UI to let users compare competing providers and manually select an alternative if desired.

---

## Transaction Construction & Hardware Card Signing

### Step 1 — Quote Validation & DEX Alignment (`useSwapActions`)
Prior to initiating transaction construction or requesting physical card interaction, the swap action controller (`src/features/swap-form/model/useSwapActions.js`) performs strict pre-flight state validation:

1. **Quote Availability:** Confirms that `quoteData.value?.txData` is defined and contains valid routing data. If missing, it throws `'No quote data available'`.
2. **DEX Alignment Assertion:** Verifies that the user-selected DEX matches the active quote's provider:
   ```javascript
   if (
     selectedQuoteServiceName.value &&
     quoteData.value.txData.dex &&
     selectedQuoteServiceName.value !== quoteData.value.txData.dex
   ) {
     throw new Error('Quote mismatch with selected DEX');
   }
   ```
   This assertion prevents race conditions where a user switches providers while an asynchronous quote resolution completes.

### Step 2 — ERC-20 Allowance Check & Approval
For non-native EVM tokens, verify that the router contract (`quote.txData.contractAddress`) has sufficient allowance:

```typescript
const needsApproval =
  !SWAP_CHAINS_NOT_NEEDING_APPROVAL.includes(fromToken.chain) &&
  quote.txData.contractAddress !== "";

if (needsApproval) {
  const currentAllowance = await token.getAllowance(walletAddress, quote.txData.contractAddress);
  if (BigNumber(currentAllowance).lt(amountInWei)) {
    // Prepare approval transaction
    const approveTx = await token.approve(quote.txData.contractAddress, amountInWei);
    await approveTx.send(); // Signed via NFC card
  }
}
```

### Step 3 — Constructing the Swap Transaction (`createTransaction`)
Delegates construction to the winning provider:

```typescript
const { tx, orderId } = await coreSwapService.createTransaction({
  fromToken,
  toToken,
  fromAmount: '1.0',
  amountOutMin: quote.txData.amountOutMin,
  fromProvider: fromToken.chain,
  toProvider: toToken.chain,
  slippage: String(INITIAL_SLIPPAGE),
  publicKeyCard: cardKeys,
  quote: quote.txData.quote, // Omniston only
});
```

Each provider constructs a chain-specific transaction wrapped in a `Request` object:

| Provider | Transaction Generation Mechanism |
|:---|:---|
| **Bridgers** | Calls `bridgersApi.getSwapData()` and passes calldata to `token.swap()` |
| **OmniBridge** | Creates OmniBridge order and submits deposit transaction payload |
| **Changelly** | Creates Changelly order and builds a standard `token.transfer` to `payinAddress` |
| **Web3World** | Calls `web3WorldApi.getSwapPayload()` to build Venom wrap/unwrap or DEX payload |
| **1inch Classic** | Calls `oneInchApi.getTxData()` and wraps `{ to, data, value }` in `token.swap()` |
| **Omniston** | Calls `omnistonApi.buildTransaction(quote)` to craft a TON internal message |

### Step 4 — Fee Estimation (`createPrepareTransaction`)
Before confirming the swap, the UI estimates gas and network fees using `createPrepareTransaction`:

```typescript
const prepareTx = await coreSwapService.createPrepareTransaction(params);
const feeEstimate = await prepareTx.estimateFee();
```

*Note: For Changelly, `createPrepareTransaction` uses mock addresses so no order is registered on the exchange during fee calculation.*

### Step 5 — Physical NFC Card Signing & Broadcast
The returned `tx` is a `Request` instance. Calling `tx.send()` invokes `NFCHandlerWindow.vue`, chunking the transaction data and transmitting it to the card via FIDO or WebNFC:

```typescript
const txHash = await tx.send();
```

### Step 6 — Post-Broadcast Hash Upload (Bridgers & OmniBridge)
For Bridgers and OmniBridge, the signed transaction hash must be uploaded to their backend to initiate cross-chain fulfillment:

```typescript
if (quote.txData.dex === 'Bridgers' || quote.txData.dex === 'OmniBridgs') {
  const uploadResult = await bridgersService.updateOrderAnaUploadHash({
    hash: txHash,
    fromToken,
    toToken,
    fromAmount,
    fromAddress,
    toAddress,
    amountOutMin: quote.txData.amountOutMin,
  });

  // uploadResult:
  // 100 -> Order successfully confirmed and queued for execution
  // 101 -> Maximum retries reached (polling will continue in background)
}
```

---

## Full End-to-End Implementation Example

```typescript
import coreSwapService from '@/api/swap/services/core';
import { INITIAL_SLIPPAGE, SWAP_CHAINS_NOT_NEEDING_APPROVAL } from '@/api/swap/configs';

async function performSwapFlow() {
  const abortController = new AbortController();

  // 1. Fetch best quote
  const quote = await coreSwapService.getQuote(
    {
      fromToken,
      toToken,
      amount: '100',
      accountAddress: userAddress,
      slippage: INITIAL_SLIPPAGE,
    },
    abortController.signal
  );

  // Winning route and minimum output assigned to reactive UI state
  const bestDex = quote.txData.dex;
  const expectedOutput = quote.txData.toTokenAmount;
  const minReceived = quote.txData.amountOutMin;

  // 2. Conditional ERC-20 approval
  if (
    !SWAP_CHAINS_NOT_NEEDING_APPROVAL.includes(fromToken.chain) &&
    quote.txData.contractAddress
  ) {
    const approveTx = await token.approve(quote.txData.contractAddress, quote.txData.fromTokenAmount);
    await approveTx.send();
  }

  // 3. Build unsigned transaction payload
  const { tx, orderId } = await coreSwapService.createTransaction({
    fromToken,
    toToken,
    fromAmount: '100',
    amountOutMin: quote.txData.amountOutMin,
    fromProvider: fromToken.chain,
    toProvider: toToken.chain,
    slippage: String(INITIAL_SLIPPAGE),
    publicKeyCard: cardKeys,
    quote: quote.txData.quote,
  });

  // 4. Sign on card and broadcast
  const txHash = await tx.send();

  // 5. Post-broadcast registration if using Bridgers
  if (quote.txData.dex === 'Bridgers') {
    await bridgersService.updateOrderAnaUploadHash({
      hash: txHash,
      fromToken,
      toToken,
      fromAmount: '100',
      fromAddress: userAddress,
      toAddress: recipientAddress,
      amountOutMin: quote.txData.amountOutMin,
    });
  }

  return { txHash, orderId };
}
```
