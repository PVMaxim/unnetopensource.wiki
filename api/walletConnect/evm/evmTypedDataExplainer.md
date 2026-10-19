[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/evmTypedDataExplainer

# api/walletConnect/evm/evmTypedDataExplainer

## Enumerations

### EvmTypedDataExplanationType

Defined in: [src/api/walletConnect/evm/evmTypedDataExplainer.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTypedDataExplainer.ts#L17)

#### Enumeration Members

##### Permit2PermitTokens

> **Permit2PermitTokens**: `"EVM_PERMIT2_PERMIT_TOKENS"`

Defined in: [src/api/walletConnect/evm/evmTypedDataExplainer.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTypedDataExplainer.ts#L18)

## Interfaces

### EvmPermit2PermitTokensExplanation

Defined in: [src/api/walletConnect/evm/evmTypedDataExplainer.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTypedDataExplainer.ts#L21)

#### Properties

##### details

> **details**: `object`[]

Defined in: [src/api/walletConnect/evm/evmTypedDataExplainer.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTypedDataExplainer.ts#L24)

###### amount

> **amount**: [`EvmAmountRef`](evmAmount.md#evmamountref)

###### tokenActor

> **tokenActor**: [`EvmActorRecognizedRef`](evmActorRecognizer.md#evmactorrecognizedref)

##### spender

> **spender**: [`EvmActorRecognizedRef`](evmActorRecognizer.md#evmactorrecognizedref)

Defined in: [src/api/walletConnect/evm/evmTypedDataExplainer.ts:23](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTypedDataExplainer.ts#L23)

##### type

> **type**: [`Permit2PermitTokens`](#permit2permittokens)

Defined in: [src/api/walletConnect/evm/evmTypedDataExplainer.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTypedDataExplainer.ts#L22)

## Type Aliases

### EvmTypedDataExplanation

> **EvmTypedDataExplanation** = [`EvmPermit2PermitTokensExplanation`](#evmpermit2permittokensexplanation)

Defined in: [src/api/walletConnect/evm/evmTypedDataExplainer.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTypedDataExplainer.ts#L30)

## Variables

### EVM\_PERMIT2\_PERMIT\_TOKENS

> `const` **EVM\_PERMIT2\_PERMIT\_TOKENS**: `"EVM_PERMIT2_PERMIT_TOKENS"` = `'EVM_PERMIT2_PERMIT_TOKENS'`

Defined in: [src/api/walletConnect/evm/evmTypedDataExplainer.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTypedDataExplainer.ts#L15)

***

### evmTypedDataExplainer

> `const` **evmTypedDataExplainer**: `EvmTypedDataExplainer`

Defined in: [src/api/walletConnect/evm/evmTypedDataExplainer.ts:127](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTypedDataExplainer.ts#L127)
