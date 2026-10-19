[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/solana/spl-balance-reader

# api/solana/spl-balance-reader

## Classes

### SplBalanceReader

Defined in: [src/api/solana/spl-balance-reader.ts:7](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/solana/spl-balance-reader.ts#L7)

#### Constructors

##### Constructor

> **new SplBalanceReader**(`rpc`): [`SplBalanceReader`](#splbalancereader)

Defined in: [src/api/solana/spl-balance-reader.ts:13](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/solana/spl-balance-reader.ts#L13)

###### Parameters

###### rpc

`Connection`

###### Returns

[`SplBalanceReader`](#splbalancereader)

#### Methods

##### getBalance()

> **getBalance**(`mint`, `owner`): `Promise`\<`string`\>

Defined in: [src/api/solana/spl-balance-reader.ts:18](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/solana/spl-balance-reader.ts#L18)

###### Parameters

###### mint

`PublicKey`

###### owner

`PublicKey`

###### Returns

`Promise`\<`string`\>
