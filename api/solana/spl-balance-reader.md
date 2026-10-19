[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/solana/spl-balance-reader

# api/solana/spl-balance-reader

## Classes

### SplBalanceReader

Defined in: [src/api/solana/spl-balance-reader.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-balance-reader.ts#L7)

#### Constructors

##### Constructor

> **new SplBalanceReader**(`rpc`): [`SplBalanceReader`](#splbalancereader)

Defined in: [src/api/solana/spl-balance-reader.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-balance-reader.ts#L13)

###### Parameters

###### rpc

`Connection`

###### Returns

[`SplBalanceReader`](#splbalancereader)

#### Methods

##### getBalance()

> **getBalance**(`mint`, `owner`): `Promise`\<`string`\>

Defined in: [src/api/solana/spl-balance-reader.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-balance-reader.ts#L18)

###### Parameters

###### mint

`PublicKey`

###### owner

`PublicKey`

###### Returns

`Promise`\<`string`\>
