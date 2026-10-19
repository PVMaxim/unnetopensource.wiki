[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/walletConnect/wcHelper

# api/walletConnect/wcHelper

## Classes

### WalletConnectHelper

Defined in: [src/api/walletConnect/wcHelper.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L29)

#### Methods

##### approveSession()

> **approveSession**(`proposal`, `namespaces`): `Promise`\<`void`\>

Defined in: [src/api/walletConnect/wcHelper.ts:223](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L223)

###### Parameters

###### proposal

`object` & `Omit`\<`BaseEventArgs`\<`Struct`\>, `"topic"`\>

###### namespaces

`Record`\<`string`, `SessionTypes.Namespace`\>

###### Returns

`Promise`\<`void`\>

##### connect()

> **connect**(`uri`): `Promise`\<`void`\>

Defined in: [src/api/walletConnect/wcHelper.ts:196](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L196)

###### Parameters

###### uri

`string`

###### Returns

`Promise`\<`void`\>

##### disconnectSession()

> **disconnectSession**(`topic`): `Promise`\<`void`\>

Defined in: [src/api/walletConnect/wcHelper.ts:240](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L240)

###### Parameters

###### topic

`string`

###### Returns

`Promise`\<`void`\>

##### getConnectedApps()

> **getConnectedApps**(): [`ConnectedAppsList`](#connectedappslist)

Defined in: [src/api/walletConnect/wcHelper.ts:154](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L154)

###### Returns

[`ConnectedAppsList`](#connectedappslist)

##### onSessionAuthenticate()

> **onSessionAuthenticate**(`authRequest`): `Promise`\<`void`\>

Defined in: [src/api/walletConnect/wcHelper.ts:150](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L150)

###### Parameters

###### authRequest

`object` & `BaseEventArgs`\<`AuthRequestEventArgs`\>

###### Returns

`Promise`\<`void`\>

##### onSessionDelete()

> **onSessionDelete**(`args`): `void`

Defined in: [src/api/walletConnect/wcHelper.ts:141](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L141)

###### Parameters

###### args

[`SessionDeleteEventArgs`](wcTypes.md#sessiondeleteeventargs)

###### Returns

`void`

##### onSessionPing()

> **onSessionPing**(`args`): `void`

Defined in: [src/api/walletConnect/wcHelper.ts:146](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L146)

###### Parameters

###### args

[`SessionPingEventArgs`](wcTypes.md#sessionpingeventargs)

###### Returns

`void`

##### onSessionProposal()

> **onSessionProposal**(`proposal`): `void`

Defined in: [src/api/walletConnect/wcHelper.ts:86](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L86)

###### Parameters

###### proposal

`object` & `Omit`\<`BaseEventArgs`\<`Struct`\>, `"topic"`\>

###### Returns

`void`

##### onSessionRequest()

> **onSessionRequest**(`requestEvent`): `Promise`\<`void`\>

Defined in: [src/api/walletConnect/wcHelper.ts:95](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L95)

###### Parameters

###### requestEvent

`object` & `BaseEventArgs`\<\{ \}\>

###### Returns

`Promise`\<`void`\>

##### rejectSession()

> **rejectSession**(`proposal`): `Promise`\<`void`\>

Defined in: [src/api/walletConnect/wcHelper.ts:233](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L233)

###### Parameters

###### proposal

`object` & `Omit`\<`BaseEventArgs`\<`Struct`\>, `"topic"`\>

###### Returns

`Promise`\<`void`\>

##### respondSessionRequest()

> **respondSessionRequest**(`request`, `response`): `Promise`\<`void`\>

Defined in: [src/api/walletConnect/wcHelper.ts:247](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L247)

###### Parameters

###### request

`object` & `BaseEventArgs`\<\{ \}\>

###### response

`JsonRpcResponse`

###### Returns

`Promise`\<`void`\>

##### test()

> **test**(): `void`

Defined in: [src/api/walletConnect/wcHelper.ts:258](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L258)

###### Returns

`void`

##### create()

> `static` **create**(`relayUrl?`): `Promise`\<[`WalletConnectHelper`](#walletconnecthelper)\>

Defined in: [src/api/walletConnect/wcHelper.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L32)

###### Parameters

###### relayUrl?

`string`

###### Returns

`Promise`\<[`WalletConnectHelper`](#walletconnecthelper)\>

## Interfaces

### ConnectedAppSession

Defined in: [src/api/walletConnect/wcHelper.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L19)

#### Properties

##### peerMetadata

> **peerMetadata**: `Metadata`

Defined in: [src/api/walletConnect/wcHelper.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L20)

##### topic

> **topic**: `string`

Defined in: [src/api/walletConnect/wcHelper.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L21)

## Type Aliases

### ConnectedAppsList

> **ConnectedAppsList** = `object`[]

Defined in: [src/api/walletConnect/wcHelper.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L24)

#### Type Declaration

##### key

> **key**: `string`

##### sessions

> **sessions**: [`ConnectedAppSession`](#connectedappsession)[]

## Variables

### connectedAppsCache

> `const` **connectedAppsCache**: `Ref`\<`object`[], [`ConnectedAppsList`](#connectedappslist) \| `object`[]\>

Defined in: [src/api/walletConnect/wcHelper.ts:450](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L450)

***

### walletConnectHelper

> `const` **walletConnectHelper**: `Ref`\<`undefined` \| [`WalletConnectHelper`](#walletconnecthelper), `undefined` \| [`WalletConnectHelper`](#walletconnecthelper)\>

Defined in: [src/api/walletConnect/wcHelper.ts:448](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L448)

## Functions

### initWalletConnectHelper()

> **initWalletConnectHelper**(`relayUrl`): `Promise`\<`void`\>

Defined in: [src/api/walletConnect/wcHelper.ts:464](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L464)

#### Parameters

##### relayUrl

`any`

#### Returns

`Promise`\<`void`\>

***

### invalidateConnectedAppsCache()

> **invalidateConnectedAppsCache**(): `void`

Defined in: [src/api/walletConnect/wcHelper.ts:470](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcHelper.ts#L470)

#### Returns

`void`
