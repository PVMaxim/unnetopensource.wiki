[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/common

# api/common

## Enumerations

### CardErrorCode

Defined in: [src/api/common.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L19)

#### Enumeration Members

##### BadPin

> **BadPin**: `1`

Defined in: [src/api/common.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L21)

##### CardLocked

> **CardLocked**: `2`

Defined in: [src/api/common.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L22)

##### Success

> **Success**: `0`

Defined in: [src/api/common.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L20)

## Interfaces

### BlockchainManager

Defined in: [src/api/common.ts:134](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L134)

#### Properties

##### nativeCoin

> `readonly` **nativeCoin**: [`Token`](#token)

Defined in: [src/api/common.ts:136](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L136)

##### type

> `readonly` **type**: `"bitcoin"` \| `"evm"` \| `"solana"` \| `"ton"` \| `"tron"` \| `"venom"` \| `"xrpl"`

Defined in: [src/api/common.ts:135](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L135)

#### Methods

##### addToken()

> **addToken**(`token`): `void`

Defined in: [src/api/common.ts:138](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L138)

###### Parameters

###### token

[`Token`](#token)

###### Returns

`void`

##### addTokenByMetadata()

> **addTokenByMetadata**(`metadata`): `void`

Defined in: [src/api/common.ts:139](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L139)

###### Parameters

###### metadata

[`TokenMetadataInput`](#tokenmetadatainput)

###### Returns

`void`

##### findTokens()

> **findTokens**(`text`): `Promise`\<[`Token`](#token)[]\>

Defined in: [src/api/common.ts:143](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L143)

###### Parameters

###### text

`string`

###### Returns

`Promise`\<[`Token`](#token)[]\>

##### getToken()

> **getToken**(`id`): `undefined` \| [`Token`](#token)

Defined in: [src/api/common.ts:141](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L141)

###### Parameters

###### id

`string`

###### Returns

`undefined` \| [`Token`](#token)

##### getTokens()

> **getTokens**(): [`Token`](#token)[]

Defined in: [src/api/common.ts:142](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L142)

###### Returns

[`Token`](#token)[]

##### getWalletAddress()

> **getWalletAddress**(`keys`): `Promise`\<`string`\>

Defined in: [src/api/common.ts:145](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L145)

###### Parameters

###### keys

[`CardKeys`](#cardkeys)

###### Returns

`Promise`\<`string`\>

##### isValidAddress()

> **isValidAddress**(`address`): `boolean`

Defined in: [src/api/common.ts:146](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L146)

###### Parameters

###### address

`string`

###### Returns

`boolean`

***

### CardKeys

Defined in: [src/api/common.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L11)

#### Properties

##### ed25519?

> `optional` **ed25519**: `string`

Defined in: [src/api/common.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L14)

##### ioPublicKey?

> `optional` **ioPublicKey**: `string`

Defined in: [src/api/common.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L12)

##### secp256k1?

> `optional` **secp256k1**: `string`

Defined in: [src/api/common.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L13)

***

### HistoryProvider

Defined in: [src/api/common.ts:40](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L40)

#### Methods

##### getNativeTransactions()

> **getNativeTransactions**(`owner`): `Promise`\<[`TransactionInfo`](#transactioninfo)[]\>

Defined in: [src/api/common.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L41)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<[`TransactionInfo`](#transactioninfo)[]\>

##### getTokenTransactions()

> **getTokenTransactions**(`args`): `Promise`\<[`TransactionInfo`](#transactioninfo)[]\>

Defined in: [src/api/common.ts:43](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L43)

###### Parameters

###### args

###### owner

`string`

###### token

`string`

###### Returns

`Promise`\<[`TransactionInfo`](#transactioninfo)[]\>

***

### Logger

Defined in: [src/api/common.ts:2](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L2)

#### Methods

##### debug()

> **debug**(`message`): `any`

Defined in: [src/api/common.ts:3](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L3)

###### Parameters

###### message

`string`

###### Returns

`any`

##### error()

> **error**(`message`): `any`

Defined in: [src/api/common.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L6)

###### Parameters

###### message

`string`

###### Returns

`any`

##### info()

> **info**(`message`): `any`

Defined in: [src/api/common.ts:4](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L4)

###### Parameters

###### message

`string`

###### Returns

`any`

##### warn()

> **warn**(`message`): `any`

Defined in: [src/api/common.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L5)

###### Parameters

###### message

`string`

###### Returns

`any`

***

### Request

Defined in: [src/api/common.ts:66](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L66)

#### Properties

##### chunks

> `readonly` **chunks**: [`RequestChunk`](#requestchunk)[]

Defined in: [src/api/common.ts:67](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L67)

#### Methods

##### estimateFee()

> **estimateFee**(): `Promise`\<`string`\>

Defined in: [src/api/common.ts:68](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L68)

###### Returns

`Promise`\<`string`\>

##### send()

> **send**(): `Promise`\<`string`\>

Defined in: [src/api/common.ts:69](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L69)

###### Returns

`Promise`\<`string`\>

***

### RequestChunk

Defined in: [src/api/common.ts:50](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L50)

#### Methods

##### buildCardRequest()

> **buildCardRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/common.ts:53](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L53)

###### Parameters

###### args

###### pin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

##### getExpectedResponseSize()

> **getExpectedResponseSize**(): `number`

Defined in: [src/api/common.ts:57](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L57)

###### Returns

`number`

##### isSigned()

> **isSigned**(): `boolean`

Defined in: [src/api/common.ts:51](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L51)

###### Returns

`boolean`

##### processCardResponse()

> **processCardResponse**(`rawData`): `object`

Defined in: [src/api/common.ts:59](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L59)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### errorCode

> **errorCode**: [`CardErrorCode`](#carderrorcode)

###### keys

> **keys**: [`CardKeys`](#cardkeys)

###### pinRemaining

> **pinRemaining**: `number`

***

### Token

Defined in: [src/api/common.ts:81](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L81)

#### Properties

##### id

> `readonly` **id**: `string`

Defined in: [src/api/common.ts:83](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L83)

##### isMandatory

> `readonly` **isMandatory**: `boolean`

Defined in: [src/api/common.ts:85](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L85)

##### isNative

> `readonly` **isNative**: `boolean`

Defined in: [src/api/common.ts:84](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L84)

#### Methods

##### getAddress()

> **getAddress**(): `string`

Defined in: [src/api/common.ts:94](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L94)

###### Returns

`string`

##### getApprovedAmount()?

> `optional` **getApprovedAmount**(`args`): `Promise`\<`string`\>

Defined in: [src/api/common.ts:95](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L95)

###### Parameters

###### args

###### owner

`string`

###### spender

`string`

###### Returns

`Promise`\<`string`\>

##### getAvailableBalance()

> **getAvailableBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/common.ts:90](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L90)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

##### getBalance()

> **getBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/common.ts:89](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L89)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

##### getDecimals()

> **getDecimals**(): `Promise`\<`number`\>

Defined in: [src/api/common.ts:92](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L92)

###### Returns

`Promise`\<`number`\>

##### getIconUrl()

> **getIconUrl**(): `Promise`\<`undefined` \| `string`\>

Defined in: [src/api/common.ts:93](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L93)

###### Returns

`Promise`\<`undefined` \| `string`\>

##### getName()

> **getName**(): `Promise`\<`string`\>

Defined in: [src/api/common.ts:87](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L87)

###### Returns

`Promise`\<`string`\>

##### getPrice()

> **getPrice**(): `Promise`\<`undefined` \| [`TokenPriceInfo`](#tokenpriceinfo)\>

Defined in: [src/api/common.ts:91](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L91)

###### Returns

`Promise`\<`undefined` \| [`TokenPriceInfo`](#tokenpriceinfo)\>

##### getSymbol()

> **getSymbol**(): `Promise`\<`string`\>

Defined in: [src/api/common.ts:88](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L88)

###### Returns

`Promise`\<`string`\>

##### getTransactions()

> **getTransactions**(`args`): `Promise`\<\{ `items`: [`TransactionInfo`](#transactioninfo)[]; `total`: `number`; \}\>

Defined in: [src/api/common.ts:108](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L108)

###### Parameters

###### args

###### limit

`number`

###### offset?

`number`

###### owner

`string`

###### Returns

`Promise`\<\{ `items`: [`TransactionInfo`](#transactioninfo)[]; `total`: `number`; \}\>

##### getWalletAddress()?

> `optional` **getWalletAddress**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/common.ts:100](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L100)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

##### swap()?

> `optional` **swap**(`args`): `Promise`\<[`Request`](#request)\>

Defined in: [src/api/common.ts:117](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L117)

###### Parameters

###### args

`any`

###### Returns

`Promise`\<[`Request`](#request)\>

##### transfer()

> **transfer**(`args`): `Promise`\<[`Request`](#request)\>

Defined in: [src/api/common.ts:102](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L102)

###### Parameters

###### args

###### amount

`string` \| `number`

###### keys?

[`CardKeys`](#cardkeys)

###### recipient

`string`

###### Returns

`Promise`\<[`Request`](#request)\>

***

### TokenMetadataInput

Defined in: [src/api/common.ts:122](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L122)

#### Properties

##### address

> **address**: `string`

Defined in: [src/api/common.ts:123](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L123)

##### decimals?

> `optional` **decimals**: `number`

Defined in: [src/api/common.ts:126](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L126)

##### icon?

> `optional` **icon**: `string`

Defined in: [src/api/common.ts:129](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L129)

##### isMandatory?

> `optional` **isMandatory**: `boolean`

Defined in: [src/api/common.ts:128](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L128)

##### name?

> `optional` **name**: `string`

Defined in: [src/api/common.ts:124](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L124)

##### symbol?

> `optional` **symbol**: `string`

Defined in: [src/api/common.ts:125](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L125)

##### ticker?

> `optional` **ticker**: `string`

Defined in: [src/api/common.ts:127](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L127)

***

### TokenPriceInfo

Defined in: [src/api/common.ts:74](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L74)

#### Properties

##### usd24hChange

> **usd24hChange**: `string`

Defined in: [src/api/common.ts:76](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L76)

##### usdPrice

> **usdPrice**: `string`

Defined in: [src/api/common.ts:75](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L75)

***

### TransactionInfo

Defined in: [src/api/common.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L29)

#### Properties

##### amount

> **amount**: `string`

Defined in: [src/api/common.ts:35](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L35)

##### confirmed

> **confirmed**: `boolean`

Defined in: [src/api/common.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L32)

##### direction

> **direction**: [`TransactionDirection`](#transactiondirection)

Defined in: [src/api/common.ts:33](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L33)

##### id

> **id**: `string`

Defined in: [src/api/common.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L30)

##### scannerUrl

> **scannerUrl**: `string`

Defined in: [src/api/common.ts:36](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L36)

##### success

> **success**: `boolean`

Defined in: [src/api/common.ts:31](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L31)

##### timestamp

> **timestamp**: `number`

Defined in: [src/api/common.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L34)

## Type Aliases

### TransactionDirection

> **TransactionDirection** = `"in"` \| `"out"`

Defined in: [src/api/common.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/common.ts#L27)
