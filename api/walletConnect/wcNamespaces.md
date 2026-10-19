[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/walletConnect/wcNamespaces

# api/walletConnect/wcNamespaces

## Variables

### SUPPORTED\_CHAINS

> `const` **SUPPORTED\_CHAINS**: `object`

Defined in: [src/api/walletConnect/wcNamespaces.ts:9](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/wcNamespaces.ts#L9)

#### Index Signature

\[`key`: `string`\]: [`ChainData`](wcChains.md#chaindata)

## Functions

### getSupportedNamespaces()

> **getSupportedNamespaces**(`keys`): `Promise`\<`Record`\<`string`, \{ `accounts`: `string`[]; `chains`: `string`[]; `events`: `string`[]; `methods`: `string`[]; \}\>\>

Defined in: [src/api/walletConnect/wcNamespaces.ts:13](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/wcNamespaces.ts#L13)

#### Parameters

##### keys

[`CardKeys`](../common.md#cardkeys)

#### Returns

`Promise`\<`Record`\<`string`, \{ `accounts`: `string`[]; `chains`: `string`[]; `events`: `string`[]; `methods`: `string`[]; \}\>\>
