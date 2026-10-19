[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/walletConnect/wcModalQueue

# api/walletConnect/wcModalQueue

## Enumerations

### WalletConnectModalType

Defined in: [src/api/walletConnect/wcModalQueue.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L10)

#### Enumeration Members

##### EvmSendTransaction

> **EvmSendTransaction**: `"EvmSendTransaction"`

Defined in: [src/api/walletConnect/wcModalQueue.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L12)

##### EvmSignTypedData

> **EvmSignTypedData**: `"EvmSignTypedData"`

Defined in: [src/api/walletConnect/wcModalQueue.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L13)

##### SessionProposal

> **SessionProposal**: `"SessionProposal"`

Defined in: [src/api/walletConnect/wcModalQueue.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L11)

## Classes

### WalletConnectModalQueue

Defined in: [src/api/walletConnect/wcModalQueue.ts:36](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L36)

#### Constructors

##### Constructor

> **new WalletConnectModalQueue**(): [`WalletConnectModalQueue`](#walletconnectmodalqueue)

Defined in: [src/api/walletConnect/wcModalQueue.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L41)

###### Returns

[`WalletConnectModalQueue`](#walletconnectmodalqueue)

#### Properties

##### front

> `readonly` **front**: `Ref`\<`undefined` \| [`WalletConnectQueuedModalInfo`](#walletconnectqueuedmodalinfo), `undefined` \| [`WalletConnectQueuedModalInfo`](#walletconnectqueuedmodalinfo)\>

Defined in: [src/api/walletConnect/wcModalQueue.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L37)

#### Methods

##### pop()

> **pop**(): `boolean`

Defined in: [src/api/walletConnect/wcModalQueue.ts:67](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L67)

###### Returns

`boolean`

##### push()

> **push**(`info`): `string`

Defined in: [src/api/walletConnect/wcModalQueue.ts:60](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L60)

###### Parameters

###### info

[`WalletConnectModalInfo`](#walletconnectmodalinfo)

###### Returns

`string`

## Type Aliases

### WalletConnectModalInfo

> **WalletConnectModalInfo** = \{ `proposal`: [`SessionProposalEventArgs`](wcTypes.md#sessionproposaleventargs); `type`: [`SessionProposal`](#sessionproposal); \} \| \{ `requestEvent`: [`SessionRequestEventArgs`](wcTypes.md#sessionrequesteventargs); `requestSession?`: `SessionTypes.Struct`; `type`: [`EvmSendTransaction`](#evmsendtransaction); \} \| \{ `requestEvent`: [`SessionRequestEventArgs`](wcTypes.md#sessionrequesteventargs); `requestSession?`: `SessionTypes.Struct`; `type`: [`EvmSignTypedData`](#evmsigntypeddata); \}

Defined in: [src/api/walletConnect/wcModalQueue.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L16)

***

### WalletConnectQueuedModalInfo

> **WalletConnectQueuedModalInfo** = [`WalletConnectModalInfo`](#walletconnectmodalinfo) & `object`

Defined in: [src/api/walletConnect/wcModalQueue.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L32)

#### Type Declaration

##### uniqueId

> **uniqueId**: `string`

## Variables

### MODAL\_EVM\_SEND\_TRANSACTION

> `const` **MODAL\_EVM\_SEND\_TRANSACTION**: `"EvmSendTransaction"` = `'EvmSendTransaction'`

Defined in: [src/api/walletConnect/wcModalQueue.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L7)

***

### MODAL\_EVM\_SIGN\_TYPED\_DATA

> `const` **MODAL\_EVM\_SIGN\_TYPED\_DATA**: `"EvmSignTypedData"` = `'EvmSignTypedData'`

Defined in: [src/api/walletConnect/wcModalQueue.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L8)

***

### MODAL\_SESSION\_PROPOSAL

> `const` **MODAL\_SESSION\_PROPOSAL**: `"SessionProposal"` = `'SessionProposal'`

Defined in: [src/api/walletConnect/wcModalQueue.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L6)

***

### wcModalQueue

> `const` **wcModalQueue**: [`WalletConnectModalQueue`](#walletconnectmodalqueue)

Defined in: [src/api/walletConnect/wcModalQueue.ts:72](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcModalQueue.ts#L72)
