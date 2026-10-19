[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/constants-types

# api/constants-types

## Interfaces

### CustomTokenBase

Defined in: [src/api/constants-types.ts:105](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L105)

#### Indexable

\[`key`: `string`\]: [`TokenType`](#tokentype)[]

***

### PublicKeyCardType

Defined in: [src/api/constants-types.ts:85](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L85)

#### Properties

##### ed25519?

> `optional` **ed25519**: `string`

Defined in: [src/api/constants-types.ts:87](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L87)

##### secp256k1?

> `optional` **secp256k1**: `string`

Defined in: [src/api/constants-types.ts:86](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L86)

***

### rpcListType

Defined in: [src/api/constants-types.ts:78](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L78)

#### Properties

##### name

> **name**: `string`

Defined in: [src/api/constants-types.ts:79](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L79)

##### serialnumber

> **serialnumber**: `number`

Defined in: [src/api/constants-types.ts:82](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L82)

##### swapChain

> **swapChain**: `string`

Defined in: [src/api/constants-types.ts:81](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L81)

##### type

> **type**: `string`

Defined in: [src/api/constants-types.ts:80](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L80)

***

### SelectedTokenList

Defined in: [src/api/constants-types.ts:101](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L101)

#### Indexable

\[`key`: `string`\]: `null` \| [`TokenType`](#tokentype)

***

### TokenType

Defined in: [src/api/constants-types.ts:90](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L90)

#### Properties

##### additionalData

> **additionalData**: `null` \| `object`

Defined in: [src/api/constants-types.ts:98](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L98)

##### balance

> **balance**: `null` \| `string` \| `number`

Defined in: [src/api/constants-types.ts:93](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L93)

##### iconUrl

> **iconUrl**: `null` \| `string`

Defined in: [src/api/constants-types.ts:97](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L97)

##### isMandatory?

> `optional` **isMandatory**: `boolean`

Defined in: [src/api/constants-types.ts:96](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L96)

##### name

> **name**: `null` \| `string`

Defined in: [src/api/constants-types.ts:95](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L95)

##### price

> **price**: `null` \| \{ `usd24hChange`: `number`; `usdPrice`: `number`; \}

Defined in: [src/api/constants-types.ts:94](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L94)

##### root

> **root**: `null` \| `string`

Defined in: [src/api/constants-types.ts:91](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L91)

##### symbol

> **symbol**: `null` \| `string`

Defined in: [src/api/constants-types.ts:92](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L92)

## Type Aliases

### cardVersionType

> **cardVersionType** = `object`

Defined in: [src/api/constants-types.ts:109](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L109)

#### Properties

##### date

> **date**: `string`

Defined in: [src/api/constants-types.ts:112](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L112)

##### versionCard

> **versionCard**: `string`

Defined in: [src/api/constants-types.ts:111](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L111)

##### versionUrl

> **versionUrl**: `string`

Defined in: [src/api/constants-types.ts:110](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L110)

***

### RpcNamesType

> **RpcNamesType** = *typeof* [`RPC_NAMES`](#rpc_names)

Defined in: [src/api/constants-types.ts:75](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L75)

***

### SwapChainsType

> **SwapChainsType** = *typeof* [`SWAP_CHAINS`](#swap_chains)

Defined in: [src/api/constants-types.ts:76](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L76)

## Variables

### ALLOWED\_PING\_LENGTH

> `const` **ALLOWED\_PING\_LENGTH**: `number`[]

Defined in: [src/api/constants-types.ts:73](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L73)

***

### cardVersionHistory

> `const` **cardVersionHistory**: [`cardVersionType`](#cardversiontype)[]

Defined in: [src/api/constants-types.ts:115](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L115)

***

### DEPLOYER\_MIN\_BALANCE

> `const` **DEPLOYER\_MIN\_BALANCE**: `0.01` = `0.01`

Defined in: [src/api/constants-types.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L9)

***

### ETH\_USDT\_ADDRESS

> `const` **ETH\_USDT\_ADDRESS**: `"0xdac17f958d2ee523a2206206994597c13d831ec7"` = `"0xdac17f958d2ee523a2206206994597c13d831ec7"`

Defined in: [src/api/constants-types.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L24)

***

### FIDO\_DEFAULT\_TIMEOUT

> `const` **FIDO\_DEFAULT\_TIMEOUT**: `60` = `60`

Defined in: [src/api/constants-types.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L15)

***

### NATIVE\_COIN\_DECIMALS

> `const` **NATIVE\_COIN\_DECIMALS**: `9` = `9`

Defined in: [src/api/constants-types.ts:2](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L2)

***

### NATIVE\_COIN\_NAME

> `const` **NATIVE\_COIN\_NAME**: `"VENOM"` = `"VENOM"`

Defined in: [src/api/constants-types.ts:4](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L4)

***

### NATIVE\_COIN\_SYMBOL

> `const` **NATIVE\_COIN\_SYMBOL**: `"VENOM"` = `"VENOM"`

Defined in: [src/api/constants-types.ts:3](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L3)

***

### PING\_LENGTH\_MAX

> `const` **PING\_LENGTH\_MAX**: `8` = `8`

Defined in: [src/api/constants-types.ts:72](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L72)

***

### PING\_LENGTH\_MIN

> `const` **PING\_LENGTH\_MIN**: `4` = `4`

Defined in: [src/api/constants-types.ts:71](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L71)

***

### RPC\_NAMES

> `const` **RPC\_NAMES**: `object`

Defined in: [src/api/constants-types.ts:56](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L56)

#### Type Declaration

##### ARBITRUM

> **ARBITRUM**: `string` = `"Arbitrum"`

##### AVALANCHE

> **AVALANCHE**: `string` = `"Avalanche"`

##### BASE

> **BASE**: `string` = `"Base"`

##### BSC

> **BSC**: `string` = `"BNB Chain"`

##### BTC

> **BTC**: `string` = `"Bitcoin"`

##### ETH

> **ETH**: `string` = `"Ethereum"`

##### POLYGON

> **POLYGON**: `string` = `"Polygon"`

##### SOLANA

> **SOLANA**: `string` = `"Solana"`

##### TON

> **TON**: `string` = `"Ton"`

##### TRON

> **TRON**: `string` = `"Tron"`

##### VENOM

> **VENOM**: `string` = `"Venom"`

##### XRP

> **XRP**: `string` = `"Xrp"`

***

### SWAP\_CHAINS

> `const` **SWAP\_CHAINS**: `object`

Defined in: [src/api/constants-types.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L25)

#### Type Declaration

##### ARBITRUM

> **ARBITRUM**: `string` = `'ARBITRUM'`

##### AVALANCHE

> **AVALANCHE**: `string` = `'AVALANCHE'`

##### BASE

> **BASE**: `string` = `'BASE'`

##### BSC

> **BSC**: `string` = `"BSC"`

##### BTC

> **BTC**: `string` = `'BTC'`

##### ETH

> **ETH**: `string` = `"ETH"`

##### POLYGON

> **POLYGON**: `string` = `'POLYGON'`

##### SOLANA

> **SOLANA**: `string` = `'SOLANA'`

##### TON

> **TON**: `string` = `"TON"`

##### TRON

> **TRON**: `string` = `"TRON"`

##### VENOM

> **VENOM**: `string` = `'VENOM'`

***

### SWAP\_HISTORY\_STATUSES

> `const` **SWAP\_HISTORY\_STATUSES**: `object`

Defined in: [src/api/constants-types.ts:39](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L39)

#### Type Declaration

##### FAILED

> **FAILED**: `string` = `"FAILED"`

##### HOLD

> **HOLD**: `string` = `"HOLD"`

##### PENDING

> **PENDING**: `string` = `"PENDING"`

##### SUCCESS

> **SUCCESS**: `string` = `"SUCCESS"`

***

### SWAP\_MIN\_VALUE\_AMOUNT

> `const` **SWAP\_MIN\_VALUE\_AMOUNT**: `"1000000000"` = `"1000000000"`

Defined in: [src/api/constants-types.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L22)

***

### SWAP\_NATIVE\_ADDRESS

> `const` **SWAP\_NATIVE\_ADDRESS**: `"0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee"` = `"0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee"`

Defined in: [src/api/constants-types.ts:54](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L54)

***

### SWAP\_SERVICES

> `const` **SWAP\_SERVICES**: `object`

Defined in: [src/api/constants-types.ts:46](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L46)

#### Type Declaration

##### Bridgers

> **Bridgers**: `string` = `"Bridgers"`

##### Changelly

> **Changelly**: `string` = `"Changelly"`

##### OmniBridgs

> **OmniBridgs**: `string` = `"OmniBridgs"`

##### OneInch

> **OneInch**: `string` = `"1Inch"`

##### Web3World

> **Web3World**: `string` = `"Web3World"`

***

### TIP3\_DEPLOY\_WALLET\_COST

> `const` **TIP3\_DEPLOY\_WALLET\_COST**: `"100000000"` = `"100000000"`

Defined in: [src/api/constants-types.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L13)

***

### TIP3\_TRANSFER\_COST

> `const` **TIP3\_TRANSFER\_COST**: `"100000000"` = `"100000000"`

Defined in: [src/api/constants-types.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L12)

***

### TRANSACTION\_LIFE\_TIME

> `const` **TRANSACTION\_LIFE\_TIME**: `number`

Defined in: [src/api/constants-types.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L8)

***

### TRANSACTION\_WAIT\_DELAY

> `const` **TRANSACTION\_WAIT\_DELAY**: `5` = `5`

Defined in: [src/api/constants-types.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L19)

***

### TRANSACTION\_WAIT\_TIMEOUT

> `const` **TRANSACTION\_WAIT\_TIMEOUT**: `60` = `60`

Defined in: [src/api/constants-types.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L18)

***

### TX\_COLLECTOR\_CHUNK\_SIZE

> `const` **TX\_COLLECTOR\_CHUNK\_SIZE**: `5` = `5`

Defined in: [src/api/constants-types.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L17)

***

### WALLET\_DEPLOYMENT\_TIMEOUT

> `const` **WALLET\_DEPLOYMENT\_TIMEOUT**: `60` = `60`

Defined in: [src/api/constants-types.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L7)

***

### WRAPPED\_VENOM\_ADDRESS

> `const` **WRAPPED\_VENOM\_ADDRESS**: `"0:77d36848bb159fa485628bc38dc37eadb74befa514395e09910f601b841f749e"` = `"0:77d36848bb159fa485628bc38dc37eadb74befa514395e09910f601b841f749e"`

Defined in: [src/api/constants-types.ts:23](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/constants-types.ts#L23)
