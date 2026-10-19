[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/solana/core

# api/solana/core

## Classes

### SolanaCore

Defined in: [src/api/solana/core.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L24)

#### Constructors

##### Constructor

> **new SolanaCore**(`args`): [`SolanaCore`](#solanacore)

Defined in: [src/api/solana/core.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L32)

###### Parameters

###### args

###### formatTxUrl

(`txHash`) => `string`

###### rpc

`Connection`

###### scannerApiUrl?

`string`

###### Returns

[`SolanaCore`](#solanacore)

#### Properties

##### rpc

> `readonly` **rpc**: `Connection`

Defined in: [src/api/solana/core.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L26)

##### scannerApiClient?

> `readonly` `optional` **scannerApiClient**: [`SolScan`](solscan.md#solscan)

Defined in: [src/api/solana/core.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L27)

##### splBalanceReader

> `readonly` **splBalanceReader**: [`SplBalanceReader`](spl-balance-reader.md#splbalancereader)

Defined in: [src/api/solana/core.ts:28](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L28)

#### Methods

##### createRequest()

> **createRequest**(`args`): `Promise`\<[`SolanaRequest`](#solanarequest)\>

Defined in: [src/api/solana/core.ts:69](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L69)

###### Parameters

###### args

###### instructions

`TransactionInstruction`[]

###### senderPublicKey

`string`

###### solAmount?

`bigint`

###### Returns

`Promise`\<[`SolanaRequest`](#solanarequest)\>

##### getPublicKey()

> **getPublicKey**(`keys?`): `string`

Defined in: [src/api/solana/core.ts:57](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L57)

###### Parameters

###### keys?

[`CardKeys`](../common.md#cardkeys)

###### Returns

`string`

##### getTransactionLink()

> **getTransactionLink**(`signature`): `string`

Defined in: [src/api/solana/core.ts:65](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L65)

###### Parameters

###### signature

`string`

###### Returns

`string`

##### getWalletAddress()

> **getWalletAddress**(`keys`): `string`

Defined in: [src/api/solana/core.ts:61](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L61)

###### Parameters

###### keys

[`CardKeys`](../common.md#cardkeys)

###### Returns

`string`

##### isValidAddress()

> **isValidAddress**(`address`): `boolean`

Defined in: [src/api/solana/core.ts:49](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L49)

###### Parameters

###### address

`string`

###### Returns

`boolean`

***

### SolanaRequest

Defined in: [src/api/solana/core.ts:110](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L110)

#### Implements

- [`Request`](../common.md#request)

#### Constructors

##### Constructor

> **new SolanaRequest**(`args`): [`SolanaRequest`](#solanarequest)

Defined in: [src/api/solana/core.ts:119](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L119)

###### Parameters

###### args

###### deadline

`number`

###### fee

`bigint`

###### rpc

`Connection`

###### senderPublicKey

`string`

###### tx

`Transaction`

###### Returns

[`SolanaRequest`](#solanarequest)

#### Properties

##### chunks

> `readonly` **chunks**: [`Ed25519RequestChunk`](../request-chunks.md#ed25519requestchunk)[]

Defined in: [src/api/solana/core.ts:112](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L112)

###### Implementation of

[`Request`](../common.md#request).[`chunks`](../common.md#chunks)

#### Methods

##### estimateFee()

> **estimateFee**(): `Promise`\<`string`\>

Defined in: [src/api/solana/core.ts:139](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L139)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`estimateFee`](../common.md#estimatefee)

##### send()

> **send**(): `Promise`\<`string`\>

Defined in: [src/api/solana/core.ts:143](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L143)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`send`](../common.md#send)

## Variables

### SOLANA\_NATIVE\_DECIMALS

> `const` **SOLANA\_NATIVE\_DECIMALS**: `9` = `9`

Defined in: [src/api/solana/core.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L20)

***

### SOLANA\_TX\_CONFIRM\_TIMEOUT

> `const` **SOLANA\_TX\_CONFIRM\_TIMEOUT**: `number`

Defined in: [src/api/solana/core.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L19)

## Functions

### solanaPublicKeyFromHex()

> **solanaPublicKeyFromHex**(`src`): `PublicKey`

Defined in: [src/api/solana/core.ts:174](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/core.ts#L174)

#### Parameters

##### src

`string`

#### Returns

`PublicKey`
