[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/fido

# api/fido

## Functions

### buildFidoRequest()

> **buildFidoRequest**(`args`): `object`

Defined in: [src/api/fido.ts:10](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/fido.ts#L10)

#### Parameters

##### args

###### data

`Uint8Array`

###### hostname

`string`

###### timeout?

`number`

#### Returns

`object`

##### allowCredentials

> **allowCredentials**: `object`[]

##### challenge

> **challenge**: `string`

##### rpId

> **rpId**: `string` = `args.hostname`

##### timeout

> **timeout**: `number`

##### userVerification

> **userVerification**: `string` = `"discouraged"`
