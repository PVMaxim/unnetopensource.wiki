[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/swap/utils/tokenBalances

# api/swap/utils/tokenBalances

## Functions

### checkBalance()

> **checkBalance**(`value`, `token`): `Promise`\<`boolean`\>

Defined in: [src/api/swap/utils/tokenBalances.ts:107](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/tokenBalances.ts#L107)

#### Parameters

##### value

`string`

##### token

[`SwapToken`](../types.md#swaptoken)

#### Returns

`Promise`\<`boolean`\>

***

### checkIsAmountIsApproved()

> **checkIsAmountIsApproved**(`__namedParameters`): `Promise`\<`boolean`\>

Defined in: [src/api/swap/utils/tokenBalances.ts:90](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/tokenBalances.ts#L90)

#### Parameters

##### \_\_namedParameters

[`CheckIsAmountIsApprovedParams`](../types.md#checkisamountisapprovedparams)

#### Returns

`Promise`\<`boolean`\>

***

### createProviderManagerAndToken()

> **createProviderManagerAndToken**(`provider`, `swapToken`): `Promise`\<\{ `providerManager`: [`BlockchainManager`](../../common.md#blockchainmanager); `token`: [`Token`](../../common.md#token); \}\>

Defined in: [src/api/swap/utils/tokenBalances.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/tokenBalances.ts#L37)

#### Parameters

##### provider

[`SwapProvider`](../types.md#swapprovider)

##### swapToken

[`SwapToken`](../types.md#swaptoken)

#### Returns

`Promise`\<\{ `providerManager`: [`BlockchainManager`](../../common.md#blockchainmanager); `token`: [`Token`](../../common.md#token); \}\>

***

### getToken()

> **getToken**(`swapToken`): [`Token`](../../common.md#token)

Defined in: [src/api/swap/utils/tokenBalances.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/tokenBalances.ts#L13)

#### Parameters

##### swapToken

[`SwapToken`](../types.md#swaptoken)

#### Returns

[`Token`](../../common.md#token)

***

### getTokenBalance()

> **getTokenBalance**(`token`): `Promise`\<`any`\>

Defined in: [src/api/swap/utils/tokenBalances.ts:65](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/tokenBalances.ts#L65)

#### Parameters

##### token

[`SwapToken`](../types.md#swaptoken)

#### Returns

`Promise`\<`any`\>

***

### updateAndGetTokenBalance()

> **updateAndGetTokenBalance**(`ownerAddress`, `token`): `Promise`\<`void`\>

Defined in: [src/api/swap/utils/tokenBalances.ts:60](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/tokenBalances.ts#L60)

#### Parameters

##### ownerAddress

`string`

##### token

[`SwapToken`](../types.md#swaptoken)

#### Returns

`Promise`\<`void`\>
