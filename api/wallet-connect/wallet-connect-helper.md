[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/wallet-connect/wallet-connect-helper

# api/wallet-connect/wallet-connect-helper

## Classes

### WalletConnectHelper

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L7)

#### Methods

##### connect()

> **connect**(`uri`): `Promise`\<`void`\>

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:303](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L303)

###### Parameters

###### uri

`string`

###### Returns

`Promise`\<`void`\>

##### disconnectSession()

> **disconnectSession**(`topic`): `Promise`\<`void`\>

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:330](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L330)

###### Parameters

###### topic

`string`

###### Returns

`Promise`\<`void`\>

##### getPairings()

> **getPairings**(): `Struct`[]

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:299](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L299)

###### Returns

`Struct`[]

##### onSessionAuthenticate()

> **onSessionAuthenticate**(`authRequest`): `Promise`\<`void`\>

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:292](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L292)

###### Parameters

###### authRequest

`object` & `BaseEventArgs`\<`AuthRequestEventArgs`\>

###### Returns

`Promise`\<`void`\>

##### onSessionProposal()

> **onSessionProposal**(`proposal`): `Promise`\<`void`\>

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:82](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L82)

###### Parameters

###### proposal

`object` & `Omit`\<`BaseEventArgs`\<`Struct`\>, `"topic"`\>

###### Returns

`Promise`\<`void`\>

##### onSessionRequest()

> **onSessionRequest**(`requestEvent`): `Promise`\<`void`\>

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:119](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L119)

###### Parameters

###### requestEvent

`object` & `BaseEventArgs`\<\{ \}\>

###### Returns

`Promise`\<`void`\>

##### isReady()

> `static` **isReady**(): `boolean`

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L10)

###### Returns

`boolean`

##### recreateIfNeeded()

> `static` **recreateIfNeeded**(`relayUrl?`): `Promise`\<[`WalletConnectHelper`](#walletconnecthelper)\>

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L22)

###### Parameters

###### relayUrl?

`string`

###### Returns

`Promise`\<[`WalletConnectHelper`](#walletconnecthelper)\>

##### required()

> `static` **required**(): [`WalletConnectHelper`](#walletconnecthelper)

Defined in: [src/api/wallet-connect/wallet-connect-helper.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/wallet-connect/wallet-connect-helper.ts#L14)

###### Returns

[`WalletConnectHelper`](#walletconnecthelper)
