[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/factory

# api/factory

## Functions

### createManager()

> **createManager**(`args`): [`BlockchainManager`](common.md#blockchainmanager)

Defined in: [src/api/factory.ts:33](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/factory.ts#L33)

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

Defined in: [src/api/factory.ts:16](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/factory.ts#L16)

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
