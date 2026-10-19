[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/factory

# api/factory

## Functions

### createManager()

> **createManager**(`args`): [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/factory.ts:33](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/factory.ts#L33)

#### Parameters

##### args

###### extraTokens?

`string`[]

###### manifest

`unknown`

#### Returns

[`BlockchainManager`](common.md#blockchainmanager)

***

### createPriceProvider()

> **createPriceProvider**(`args`): [`PriceProvider`](pricing.md#priceprovider)

Defined in: [src/api/factory.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/factory.ts#L16)

#### Parameters

##### args

###### blockchain

`string`

###### type

`string`

###### url

`string`

#### Returns

[`PriceProvider`](pricing.md#priceprovider)
