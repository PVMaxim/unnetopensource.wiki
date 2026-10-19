[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/tron/multicall

# api/tron/multicall

## Classes

### TronMulticall

Defined in: [src/api/tron/multicall.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/multicall.ts#L8)

#### Implements

- [`Multicall`](../evm/multicall.md#multicall)

#### Constructors

##### Constructor

> **new TronMulticall**(`provider`, `address`): [`TronMulticall`](#tronmulticall)

Defined in: [src/api/tron/multicall.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/multicall.ts#L14)

###### Parameters

###### provider

`TronWeb`

###### address

`string`

###### Returns

[`TronMulticall`](#tronmulticall)

#### Properties

##### address

> `readonly` **address**: `string`

Defined in: [src/api/tron/multicall.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/multicall.ts#L11)

##### provider

> `readonly` **provider**: `TronWeb`

Defined in: [src/api/tron/multicall.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/multicall.ts#L10)

#### Methods

##### buildGetBlockNumber()

> **buildGetBlockNumber**(): [`MulticallCall`](../evm/multicall.md#multicallcall)

Defined in: [src/api/tron/multicall.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/multicall.ts#L29)

###### Returns

[`MulticallCall`](../evm/multicall.md#multicallcall)

###### Implementation of

[`Multicall`](../evm/multicall.md#multicall).[`buildGetBlockNumber`](../evm/multicall.md#buildgetblocknumber-2)

##### buildGetEthBalance()

> **buildGetEthBalance**(`owner`): [`MulticallCall`](../evm/multicall.md#multicallcall)

Defined in: [src/api/tron/multicall.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/multicall.ts#L20)

###### Parameters

###### owner

`string`

###### Returns

[`MulticallCall`](../evm/multicall.md#multicallcall)

###### Implementation of

[`Multicall`](../evm/multicall.md#multicall).[`buildGetEthBalance`](../evm/multicall.md#buildgetethbalance-2)

##### execute()

> **execute**(`calls`): `Promise`\<[`MulticallCallResult`](../evm/multicall.md#multicallcallresult)[]\>

Defined in: [src/api/tron/multicall.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/multicall.ts#L37)

###### Parameters

###### calls

[`MulticallCall`](../evm/multicall.md#multicallcall)[]

###### Returns

`Promise`\<[`MulticallCallResult`](../evm/multicall.md#multicallcallresult)[]\>

###### Implementation of

[`Multicall`](../evm/multicall.md#multicall).[`execute`](../evm/multicall.md#execute-2)
