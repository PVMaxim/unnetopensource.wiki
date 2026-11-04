# Send Tokens

Implementation and usage of the **Send** page in the United Non-Custodial Wallet. The Send page enables users to transfer native coins and tokens across all supported blockchains using card-based hardware signing.

The Send page provides a user interface for:
1. Selecting a token to transfer.
2. Entering the recipient's wallet address.
3. Specifying the amount to send.
4. Signing the transaction chunks using a physical United Card via NFC or FIDO.
5. Broadcasting the signed payload and tracking transaction status.

---

## Transfer Requirements

To successfully transfer tokens, the following conditions must be met:
- **Authorization**: The user must be authorized (card public keys recovered and wallet address generated).
- **Token Balance**: The selected token must have a balance greater than or equal to the amount being sent plus required network fees.
- **Public Keys**: The `publicKeyCard` (`ed25519` and `secp256k1`) must be available in the application store.
- **PIN Code**: A valid PIN code is required to authorize the transaction chunks on the card.
- **NFC/FIDO Support**: The device must support WebNFC or FIDO (WebAuthn) for card communication.

---

## Key Functions

### 1. `getToken(id: string)`
Retrieves a `Token` instance for the specified token ID (root address or native coin symbol) for the active blockchain manager.
- **Location**: `src/api/ApiHandler.ts`
- **Returns**: A `Token` object with methods for balance checking and transfers.

### 2. `token.transfer(transactionData)`
Prepares a transaction request for the specified recipient and amount.
- **Arguments**:
  - `recipient`: Destination wallet address.
  - `amount`: Number of tokens to transfer (as string).
  - `keys`: Public keys from the card (`store.state.user.publicKeyCard`).
- **Returns**: A `Request` object containing transaction chunks for card signing.

### 3. `nfcProgressChunksHandler(request, pin, isTransaction)`
Executes chunked card signing via NFC or FIDO.
- **Component**: `src/components/NFCHandlerWindow.vue`
- **Arguments**:
  - `request`: Prepared transaction request.
  - `pin`: User's PIN code.
  - `isTransaction`: Boolean flag set to `true` for transaction signing.

### 4. `request.send()`
Broadcasts the signed transaction payload to the blockchain network.
- **Returns**: A transaction hash or receipt.

---

## Wallet Implementation Flow

The production transfer logic resides in `submitFormOrderHandler` within `src/pages/Send.vue`:

```typescript
import { ref, shallowRef } from 'vue';
import { useStore } from 'vuex';
import { getToken } from '@/api/ApiHandler';
import { setUniSettings } from '@/api/global-settings';

const store = useStore();
const isLoading = ref(false);
const success = ref(false);
const error = ref(false);
const errorMessage = ref('');

async function executeTransfer(formData: { wallet: string; amount: string }, pin: string, nfcHandler: any) {
  isLoading.value = true;
  error.value = false;

  try {
    // 1. Configure card transport method based on user preferences
    setUniSettings({
      ioMethod: store.state.settings.cardReaderPriority === 'fido' ? 'fido' : 'nfc'
    });

    // 2. Obtain token instance and build transaction payload
    const tokenRoot = store.state.user.selectedToken?.[store.state.settings.rpcProvider?.name]?.root;
    const token = await getToken(tokenRoot);

    const request = await token.transfer({
      recipient: formData.wallet,
      amount: formData.amount,
      keys: store.state.user.publicKeyCard
    });

    // 3. Prompt user card tap and sign transaction chunks
    const signResult = await nfcHandler.nfcProgressChunksHandler(request, pin, true);
    if (!signResult) {
      isLoading.value = false;
      return;
    }

    // 4. Broadcast signed transaction to the blockchain
    const txReceipt = await request.send();

    // 5. Update and re-verify ONLY the balance of the token that was sent
    const activeProviderName = store.state.settings.rpcProvider?.name;
    const sentTokenRoot = store.state.user.selectedToken?.[activeProviderName]?.root;
    if (sentTokenRoot && activeProviderName) {
      setTokenBalance(sentTokenRoot, activeProviderName, true);
    }

    // 6. Cache PIN hash for 15 minutes if session caching is enabled
    if (pin && store.state.user.pinHash === null) {
      await store.dispatch('user/setPinHash', {
        pin,
        date: Date.now() + 1000 * 60 * 15 // 15-minute TTL
      });
    }

    success.value = true;
  } catch (err: any) {
    error.value = true;
    errorMessage.value = err?.message || 'Transaction transfer failed';
  } finally {
    isLoading.value = false;
  }
}
```

---

## Error Handling

The Send page handles transfer scenarios with user feedback:
- **Insufficient Funds**: Checked against gas estimates prior to building the transaction.
- **Invalid Address**: Verified via the blockchain manager's `isValidAddress` before request construction.
- **Card Errors & Retries**: Invalid PIN or card removal during signing triggers localized error modals.
- **RPC Broadcast Rejections**: Exceptions thrown by `request.send()` are captured and surfaced with error details.
