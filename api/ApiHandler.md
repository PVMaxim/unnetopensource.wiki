[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/ApiHandler

# api/ApiHandler

## Variables

### checkFidoSupport

> `const` **checkFidoSupport**: `ComputedRef`\<`boolean`\>

Defined in: [src/api/ApiHandler.ts:631](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L631)

***

### checkNfcPermissionIsGranted

> `const` **checkNfcPermissionIsGranted**: `ComputedRef`\<`boolean`\>

Defined in: [src/api/ApiHandler.ts:645](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L645)

***

### checkNfcSupport

> `const` **checkNfcSupport**: `ComputedRef`\<`boolean`\>

Defined in: [src/api/ApiHandler.ts:638](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L638)

***

### prefixStore

> `const` **prefixStore**: `Ref`\<`string` \| `null`\>

Defined in: [src/api/ApiHandler.ts:44](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L44)

***

### rpcList

> `const` **rpcList**: [`rpcListType`](constants-types.md#rpclisttype)[]

Defined in: [src/api/ApiHandler.ts:74](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L74)

## Functions

### clearData()

> **clearData**(): `boolean`

Defined in: [src/api/ApiHandler.ts:616](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L616)

#### Returns

`boolean`

***

### clearUserSettings()

> **clearUserSettings**(): `boolean`

Defined in: [src/api/ApiHandler.ts:623](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L623)

#### Returns

`boolean`

***

### getCustomTokenBase()

> **getCustomTokenBase**(): [`CustomTokenBase`](constants-types.md#customtokenbase)

Defined in: [src/api/ApiHandler.ts:108](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L108)

#### Returns

[`CustomTokenBase`](constants-types.md#customtokenbase)

***

### getHost()

> **getHost**(): `string`

Defined in: [src/api/ApiHandler.ts:33](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L33)

#### Returns

`string`

***

### getNativeCoinSymbol()

> **getNativeCoinSymbol**(): `Promise`\<`null` \| `string`\>

Defined in: [src/api/ApiHandler.ts:354](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L354)

#### Returns

`Promise`\<`null` \| `string`\>

***

### getSelectedToken()

> **getSelectedToken**(): [`SelectedTokenList`](constants-types.md#selectedtokenlist)

Defined in: [src/api/ApiHandler.ts:89](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L89)

#### Returns

[`SelectedTokenList`](constants-types.md#selectedtokenlist)

***

### getStorePrefix()

> **getStorePrefix**(): `null` \| `string`

Defined in: [src/api/ApiHandler.ts:56](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L56)

#### Returns

`null` \| `string`

***

### getStorePrefixByKey()

> **getStorePrefixByKey**(`key`): `null` \| `string`

Defined in: [src/api/ApiHandler.ts:47](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L47)

#### Parameters

##### key

[`PublicKeyCardType`](constants-types.md#publickeycardtype)

#### Returns

`null` \| `string`

***

### getToken()

> **getToken**(`id`): `any`

Defined in: [src/api/ApiHandler.ts:524](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L524)

#### Parameters

##### id

`string`

#### Returns

`any`

***

### getTokenObject()

> **getTokenObject**(`id`, `rpcProvider`): `Promise`\<`Object`\>

Defined in: [src/api/ApiHandler.ts:428](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L428)

#### Parameters

##### id

`string`

##### rpcProvider

`string` | \{ `ARBITRUM`: `string`; `AVALANCHE`: `string`; `BASE`: `string`; `BSC`: `string`; `BTC`: `string`; `ETH`: `string`; `POLYGON`: `string`; `SOLANA`: `string`; `TON`: `string`; `TRON`: `string`; `VENOM`: `string`; `XRP`: `string`; \}

#### Returns

`Promise`\<`Object`\>

***

### getTokensList()

> **getTokensList**(`isForced`): `any`[]

Defined in: [src/api/ApiHandler.ts:518](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L518)

#### Parameters

##### isForced

`boolean` = `false`

#### Returns

`any`[]

***

### getWallet()

> **getWallet**(`publicKeyCard`, `isForced`): `Promise`\<`null` \| `string`\>

Defined in: [src/api/ApiHandler.ts:366](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L366)

#### Parameters

##### publicKeyCard

###### ARBITRUM

`string` = `"Arbitrum"`

###### AVALANCHE

`string` = `"Avalanche"`

###### BASE

`string` = `"Base"`

###### BSC

`string` = `"BNB Chain"`

###### BTC

`string` = `"Bitcoin"`

###### ETH

`string` = `"Ethereum"`

###### POLYGON

`string` = `"Polygon"`

###### SOLANA

`string` = `"Solana"`

###### TON

`string` = `"Ton"`

###### TRON

`string` = `"Tron"`

###### VENOM

`string` = `"Venom"`

###### XRP

`string` = `"Xrp"`

##### isForced

`boolean` = `false`

#### Returns

`Promise`\<`null` \| `string`\>

***

### initialArbitrumManager()

> **initialArbitrumManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:246](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L246)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialAvalancheManager()

> **initialAvalancheManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:291](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L291)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialBaseManager()

> **initialBaseManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:261](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L261)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialBitcoinManager()

> **initialBitcoinManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:217](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L217)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialBnbManager()

> **initialBnbManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:172](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L172)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialEvmManager()

> **initialEvmManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:157](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L157)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialManager()

> **initialManager**(`isForced`, `rpcProvider`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:321](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L321)

#### Parameters

##### isForced

`boolean` = `false`

##### rpcProvider

`string` | \{ `ARBITRUM`: `string`; `AVALANCHE`: `string`; `BASE`: `string`; `BSC`: `string`; `BTC`: `string`; `ETH`: `string`; `POLYGON`: `string`; `SOLANA`: `string`; `TON`: `string`; `TRON`: `string`; `VENOM`: `string`; `XRP`: `string`; \}

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialPolygonManager()

> **initialPolygonManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:276](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L276)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialSolanaManager()

> **initialSolanaManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:231](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L231)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialTonManager()

> **initialTonManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:202](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L202)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialTronManager()

> **initialTronManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:187](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L187)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialVenomWalletManager()

> **initialVenomWalletManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:140](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L140)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### initialXrplManager()

> **initialXrplManager**(`isForced`): `string` \| [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/ApiHandler.ts:306](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L306)

#### Parameters

##### isForced

`boolean`

#### Returns

`string` \| [`BlockchainManager`](common.md#blockchainmanager)

***

### isValidWalletAddress()

> **isValidWalletAddress**(`address`): `boolean`

Defined in: [src/api/ApiHandler.ts:349](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L349)

#### Parameters

##### address

`string`

#### Returns

`boolean`

***

### setBalances()

> **setBalances**(): `Promise`\<`void`\>

Defined in: [src/api/ApiHandler.ts:543](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L543)

#### Returns

`Promise`\<`void`\>

***

### setDefaultSelectedToken()

> **setDefaultSelectedToken**(`isForced`): `Promise`\<`void`\>

Defined in: [src/api/ApiHandler.ts:394](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L394)

#### Parameters

##### isForced

`boolean` = `false`

#### Returns

`Promise`\<`void`\>

***

### setProviderUSDBalance()

> **setProviderUSDBalance**(`rpcProvider`): `Promise`\<`boolean` \| `void`\>

Defined in: [src/api/ApiHandler.ts:378](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L378)

#### Parameters

##### rpcProvider

`string` | \{ `ARBITRUM`: `string`; `AVALANCHE`: `string`; `BASE`: `string`; `BSC`: `string`; `BTC`: `string`; `ETH`: `string`; `POLYGON`: `string`; `SOLANA`: `string`; `TON`: `string`; `TRON`: `string`; `VENOM`: `string`; `XRP`: `string`; \}

#### Returns

`Promise`\<`boolean` \| `void`\>

***

### setTokenBalance()

> **setTokenBalance**(`id`, `rpcProvider`): `Promise`\<`void`\>

Defined in: [src/api/ApiHandler.ts:440](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L440)

#### Parameters

##### id

`string`

##### rpcProvider

`string` | \{ `ARBITRUM`: `string`; `AVALANCHE`: `string`; `BASE`: `string`; `BSC`: `string`; `BTC`: `string`; `ETH`: `string`; `POLYGON`: `string`; `SOLANA`: `string`; `TON`: `string`; `TRON`: `string`; `VENOM`: `string`; `XRP`: `string`; \}

#### Returns

`Promise`\<`void`\>

***

### setTokensBalances()

> **setTokensBalances**(`isForced`): `Promise`\<`void`\>

Defined in: [src/api/ApiHandler.ts:530](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L530)

#### Parameters

##### isForced

`boolean` = `false`

#### Returns

`Promise`\<`void`\>

***

### setupEruda()

> **setupEruda**(): `Eruda`

Defined in: [src/api/ApiHandler.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/ApiHandler.ts#L27)

#### Returns

`Eruda`
