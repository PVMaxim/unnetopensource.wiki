[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/venom/keystore

# api/venom/keystore

## Classes

### CustomKeyStore

Defined in: [src/api/venom/keystore.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L7)

#### Implements

- `Keystore`

#### Constructors

##### Constructor

> **new CustomKeyStore**(): [`CustomKeyStore`](#customkeystore)

Defined in: [src/api/venom/keystore.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L10)

###### Returns

[`CustomKeyStore`](#customkeystore)

#### Methods

##### addSigner()

> **addSigner**(`signer`): `void`

Defined in: [src/api/venom/keystore.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L14)

###### Parameters

###### signer

`Signer`

###### Returns

`void`

##### getSigner()

> **getSigner**(`id`): `Promise`\<`undefined` \| `Signer`\>

Defined in: [src/api/venom/keystore.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L26)

Returns signer for given id

###### Parameters

###### id

`string`

###### Returns

`Promise`\<`undefined` \| `Signer`\>

###### Implementation of

`Keystore.getSigner`

##### removeSigner()

> **removeSigner**(`id`): `void`

Defined in: [src/api/venom/keystore.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L22)

###### Parameters

###### id

`string`

###### Returns

`void`

***

### DummySIDSigner

Defined in: [src/api/venom/keystore.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L34)

#### Implements

- `Signer`

#### Constructors

##### Constructor

> **new DummySIDSigner**(`publicKey`): [`DummySIDSigner`](#dummysidsigner)

Defined in: [src/api/venom/keystore.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L37)

###### Parameters

###### publicKey

`string`

###### Returns

[`DummySIDSigner`](#dummysidsigner)

#### Properties

##### lastSignatureId?

> `optional` **lastSignatureId**: `number`

Defined in: [src/api/venom/keystore.ts:35](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L35)

##### publicKey

> `readonly` **publicKey**: `string`

Defined in: [src/api/venom/keystore.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L37)

###### Implementation of

`Signer.publicKey`

#### Methods

##### sign()

> **sign**(`_rawData`, `signatureId?`): `Promise`\<`string`\>

Defined in: [src/api/venom/keystore.ts:39](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/keystore.ts#L39)

Sign data as is and return a signature

###### Parameters

###### \_rawData

`string`

###### signatureId?

`number`

###### Returns

`Promise`\<`string`\>

###### Implementation of

`Signer.sign`
