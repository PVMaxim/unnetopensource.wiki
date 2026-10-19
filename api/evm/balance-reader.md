[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/evm/balance-reader

# api/evm/balance-reader

## Classes

### BasicEvmBalanceReader

Defined in: [src/api/evm/balance-reader.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L24)

#### Implements

- [`BalanceReader`](#balancereader)

#### Constructors

##### Constructor

> **new BasicEvmBalanceReader**(`provider`): [`BasicEvmBalanceReader`](#basicevmbalancereader)

Defined in: [src/api/evm/balance-reader.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L30)

###### Parameters

###### provider

`Provider`

###### Returns

[`BasicEvmBalanceReader`](#basicevmbalancereader)

#### Methods

##### clearCache()

> **clearCache**(): `void`

Defined in: [src/api/evm/balance-reader.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L38)

###### Returns

`void`

###### Implementation of

[`BalanceReader`](#balancereader).[`clearCache`](#clearcache-4)

##### getTokenBalance()

> **getTokenBalance**(`token`, `owner`, `force?`): `Promise`\<`bigint`\>

Defined in: [src/api/evm/balance-reader.ts:42](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L42)

###### Parameters

###### token

`string`

###### owner

`string`

###### force?

`boolean`

###### Returns

`Promise`\<`bigint`\>

###### Implementation of

[`BalanceReader`](#balancereader).[`getTokenBalance`](#gettokenbalance-4)

##### registerToken()

> **registerToken**(`_address`): `void`

Defined in: [src/api/evm/balance-reader.ts:36](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L36)

###### Parameters

###### \_address

`string`

###### Returns

`void`

###### Implementation of

[`BalanceReader`](#balancereader).[`registerToken`](#registertoken-4)

***

### BatchEvmBalanceReader

Defined in: [src/api/evm/balance-reader.ts:102](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L102)

#### Implements

- [`BalanceReader`](#balancereader)

#### Constructors

##### Constructor

> **new BatchEvmBalanceReader**(`multicall`): [`BatchEvmBalanceReader`](#batchevmbalancereader)

Defined in: [src/api/evm/balance-reader.ts:109](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L109)

###### Parameters

###### multicall

[`Multicall`](multicall.md#multicall)

###### Returns

[`BatchEvmBalanceReader`](#batchevmbalancereader)

#### Methods

##### clearCache()

> **clearCache**(): `void`

Defined in: [src/api/evm/balance-reader.ts:120](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L120)

###### Returns

`void`

###### Implementation of

[`BalanceReader`](#balancereader).[`clearCache`](#clearcache-4)

##### getTokenBalance()

> **getTokenBalance**(`token`, `owner`, `force?`): `Promise`\<`bigint`\>

Defined in: [src/api/evm/balance-reader.ts:126](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L126)

###### Parameters

###### token

`string`

###### owner

`string`

###### force?

`boolean`

###### Returns

`Promise`\<`bigint`\>

###### Implementation of

[`BalanceReader`](#balancereader).[`getTokenBalance`](#gettokenbalance-4)

##### registerToken()

> **registerToken**(`address`): `void`

Defined in: [src/api/evm/balance-reader.ts:116](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L116)

###### Parameters

###### address

`string`

###### Returns

`void`

###### Implementation of

[`BalanceReader`](#balancereader).[`registerToken`](#registertoken-4)

## Interfaces

### BalanceReader

Defined in: [src/api/evm/balance-reader.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L15)

#### Methods

##### clearCache()

> **clearCache**(): `void`

Defined in: [src/api/evm/balance-reader.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L19)

###### Returns

`void`

##### getTokenBalance()

> **getTokenBalance**(`token`, `owner`, `force?`): `Promise`\<`bigint`\>

Defined in: [src/api/evm/balance-reader.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L18)

###### Parameters

###### token

`string`

###### owner

`string`

###### force?

`boolean`

###### Returns

`Promise`\<`bigint`\>

##### registerToken()

> **registerToken**(`address`): `void`

Defined in: [src/api/evm/balance-reader.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/balance-reader.ts#L17)

###### Parameters

###### address

`string`

###### Returns

`void`
