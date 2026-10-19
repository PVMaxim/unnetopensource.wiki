[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/evm/multicall

# api/evm/multicall

## Classes

### EvmMulticall

Defined in: [src/api/evm/multicall.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L27)

#### Implements

- [`Multicall`](#multicall)

#### Constructors

##### Constructor

> **new EvmMulticall**(`provider`, `address`): [`EvmMulticall`](#evmmulticall)

Defined in: [src/api/evm/multicall.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L32)

###### Parameters

###### provider

`Provider`

###### address

`string`

###### Returns

[`EvmMulticall`](#evmmulticall)

#### Properties

##### address

> `readonly` **address**: `string`

Defined in: [src/api/evm/multicall.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L30)

##### contract

> `readonly` **contract**: `Contract`

Defined in: [src/api/evm/multicall.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L29)

#### Methods

##### buildGetBlockNumber()

> **buildGetBlockNumber**(): [`MulticallCall`](#multicallcall)

Defined in: [src/api/evm/multicall.ts:46](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L46)

###### Returns

[`MulticallCall`](#multicallcall)

###### Implementation of

[`Multicall`](#multicall).[`buildGetBlockNumber`](#buildgetblocknumber-2)

##### buildGetEthBalance()

> **buildGetEthBalance**(`owner`): [`MulticallCall`](#multicallcall)

Defined in: [src/api/evm/multicall.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L37)

###### Parameters

###### owner

`string`

###### Returns

[`MulticallCall`](#multicallcall)

###### Implementation of

[`Multicall`](#multicall).[`buildGetEthBalance`](#buildgetethbalance-2)

##### execute()

> **execute**(`calls`): `Promise`\<[`MulticallCallResult`](#multicallcallresult)[]\>

Defined in: [src/api/evm/multicall.ts:54](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L54)

###### Parameters

###### calls

[`MulticallCall`](#multicallcall)[]

###### Returns

`Promise`\<[`MulticallCallResult`](#multicallcallresult)[]\>

###### Implementation of

[`Multicall`](#multicall).[`execute`](#execute-2)

## Interfaces

### Multicall

Defined in: [src/api/evm/multicall.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L19)

#### Methods

##### buildGetBlockNumber()

> **buildGetBlockNumber**(): [`MulticallCall`](#multicallcall)

Defined in: [src/api/evm/multicall.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L21)

###### Returns

[`MulticallCall`](#multicallcall)

##### buildGetEthBalance()

> **buildGetEthBalance**(`owner`): [`MulticallCall`](#multicallcall)

Defined in: [src/api/evm/multicall.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L20)

###### Parameters

###### owner

`string`

###### Returns

[`MulticallCall`](#multicallcall)

##### execute()

> **execute**(`calls`): `Promise`\<[`MulticallCallResult`](#multicallcallresult)[]\>

Defined in: [src/api/evm/multicall.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L22)

###### Parameters

###### calls

[`MulticallCall`](#multicallcall)[]

###### Returns

`Promise`\<[`MulticallCallResult`](#multicallcallresult)[]\>

***

### MulticallCall

Defined in: [src/api/evm/multicall.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L7)

#### Properties

##### fnArgs?

> `optional` **fnArgs**: `any`[]

Defined in: [src/api/evm/multicall.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L11)

##### fnName

> **fnName**: `string`

Defined in: [src/api/evm/multicall.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L10)

##### interface

> **interface**: `Interface`

Defined in: [src/api/evm/multicall.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L9)

##### target

> **target**: `string`

Defined in: [src/api/evm/multicall.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L8)

***

### MulticallCallResult

Defined in: [src/api/evm/multicall.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L14)

#### Properties

##### data

> **data**: `any`

Defined in: [src/api/evm/multicall.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L16)

##### success

> **success**: `boolean`

Defined in: [src/api/evm/multicall.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L15)

## Variables

### MulticallABI

> `const` **MulticallABI**: `string`[]

Defined in: [src/api/evm/multicall.ts:90](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/multicall.ts#L90)
