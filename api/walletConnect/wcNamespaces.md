[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/walletConnect/wcNamespaces

# api/walletConnect/wcNamespaces

## Variables

### SUPPORTED\_CHAINS

> `const` **SUPPORTED\_CHAINS**: `object`

Defined in: [src/api/walletConnect/wcNamespaces.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcNamespaces.ts#L9)

#### Index Signature

\[`key`: `string`\]: [`ChainData`](wcChains.md#chaindata)

## Functions

### getSupportedNamespaces()

> **getSupportedNamespaces**(`keys`): `Promise`\<`Record`\<`string`, \{ `accounts`: `string`[]; `chains`: `string`[]; `events`: `string`[]; `methods`: `string`[]; \}\>\>

Defined in: [src/api/walletConnect/wcNamespaces.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcNamespaces.ts#L13)

#### Parameters

##### keys

[`CardKeys`](../common.md#cardkeys)

#### Returns

`Promise`\<`Record`\<`string`, \{ `accounts`: `string`[]; `chains`: `string`[]; `events`: `string`[]; `methods`: `string`[]; \}\>\>
