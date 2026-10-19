[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/encrypt-decrypt

# api/encrypt-decrypt

## Functions

### decryptData()

> **decryptData**(`data`): `undefined` \| `string`

Defined in: [src/api/encrypt-decrypt.ts:38](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/encrypt-decrypt.ts#L38)

Decrypts data using AES with a pre-computed key and IV.

#### Parameters

##### data

The hex string to decrypt.

`null` | `string`

#### Returns

`undefined` \| `string`

The decrypted data as a UTF-8 string, or undefined if input data is falsy or decryption fails.

***

### encryptData()

> **encryptData**(`data`): `undefined` \| `string`

Defined in: [src/api/encrypt-decrypt.ts:24](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/encrypt-decrypt.ts#L24)

Encrypts data using AES with a pre-computed key and IV.

#### Parameters

##### data

`string`

The string data to encrypt.

#### Returns

`undefined` \| `string`

The encrypted data as a hex string, or undefined if input data is falsy.
