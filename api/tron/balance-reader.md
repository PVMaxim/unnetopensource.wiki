[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/tron/balance-reader

# api/tron/balance-reader

## Classes

### BasicTronBalanceReader

Defined in: [src/api/tron/balance-reader.ts:12](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/tron/balance-reader.ts#L12)

#### Implements

- [`BalanceReader`](../evm/balance-reader.md#balancereader)

#### Constructors

##### Constructor

> **new BasicTronBalanceReader**(`provider`): [`BasicTronBalanceReader`](#basictronbalancereader)

Defined in: [src/api/tron/balance-reader.ts:17](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/tron/balance-reader.ts#L17)

###### Parameters

###### provider

`TronWeb`

###### Returns

[`BasicTronBalanceReader`](#basictronbalancereader)

#### Methods

##### clearCache()

> **clearCache**(): `void`

Defined in: [src/api/tron/balance-reader.ts:24](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/tron/balance-reader.ts#L24)

###### Returns

`void`

###### Implementation of

[`BalanceReader`](../evm/balance-reader.md#balancereader).[`clearCache`](../evm/balance-reader.md#clearcache-4)

##### getTokenBalance()

> **getTokenBalance**(`token`, `owner`, `force?`): `Promise`\<`bigint`\>

Defined in: [src/api/tron/balance-reader.ts:28](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/tron/balance-reader.ts#L28)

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

[`BalanceReader`](../evm/balance-reader.md#balancereader).[`getTokenBalance`](../evm/balance-reader.md#gettokenbalance-4)

##### registerToken()

> **registerToken**(`_address`): `void`

Defined in: [src/api/tron/balance-reader.ts:22](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/tron/balance-reader.ts#L22)

###### Parameters

###### \_address

`string`

###### Returns

`void`

###### Implementation of

[`BalanceReader`](../evm/balance-reader.md#balancereader).[`registerToken`](../evm/balance-reader.md#registertoken-4)
