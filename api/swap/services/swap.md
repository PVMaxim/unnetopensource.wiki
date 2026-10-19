[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/swap/services/swap

# api/swap/services/swap

## Classes

### SwapService

Defined in: [src/api/swap/services/swap.ts:3](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/services/swap.ts#L3)

#### Constructors

##### Constructor

> **new SwapService**(`supportedProviders`): [`SwapService`](#swapservice)

Defined in: [src/api/swap/services/swap.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/services/swap.ts#L6)

###### Parameters

###### supportedProviders

`string`[]

###### Returns

[`SwapService`](#swapservice)

#### Properties

##### \_suportedProviders

> `protected` **\_suportedProviders**: `string`[] = `[]`

Defined in: [src/api/swap/services/swap.ts:4](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/services/swap.ts#L4)

#### Methods

##### checkDirection()

> **checkDirection**(`fromToken`, `toToken`): `boolean`

Defined in: [src/api/swap/services/swap.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/services/swap.ts#L9)

###### Parameters

###### fromToken

[`SwapToken`](../types.md#swaptoken)

###### toToken

[`SwapToken`](../types.md#swaptoken)

###### Returns

`boolean`
