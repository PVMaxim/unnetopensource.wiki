[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/check-guards

# api/check-guards

## Functions

### checkAndSetVersionFromUrl()

> **checkAndSetVersionFromUrl**(`query`): `void`

Defined in: [src/api/check-guards.ts:100](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/check-guards.ts#L100)

#### Parameters

##### query

`object`

#### Returns

`void`

***

### getCardVersion()

> **getCardVersion**(`input`): `null` \| [`cardVersionType`](constants-types.md#cardversiontype)

Defined in: [src/api/check-guards.ts:78](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/check-guards.ts#L78)

#### Parameters

##### input

`string`

#### Returns

`null` \| [`cardVersionType`](constants-types.md#cardversiontype)

***

### getVersionFromUrl()

> **getVersionFromUrl**(`query`): `null` \| `string`

Defined in: [src/api/check-guards.ts:93](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/check-guards.ts#L93)

Validates if the given string is a specific format of a tag hash.

#### Parameters

##### query

`object`

The object to validate.

#### Returns

`null` \| `string`

Card version if the url has it or null.

***

### isCardBroken()

> **isCardBroken**(): `boolean`

Defined in: [src/api/check-guards.ts:55](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/check-guards.ts#L55)

Checks if the card is in a broken or inconsistent state.
This occurs if one public key is initialized (valid and non-zero) while the other is not (zero-filled).

#### Returns

`boolean`

`true` if one key is valid and the other is zero-filled.

***

### isCardIsNew()

> **isCardIsNew**(): `boolean`

Defined in: [src/api/check-guards.ts:28](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/check-guards.ts#L28)

Checks if the card is new by verifying if its public keys are all zeros.
A new card has not been initialized with a seed phrase.

#### Returns

`boolean`

`true` if both secp256k1 and ed25519 keys are zero-filled, otherwise `false`.

***

### isCardRegistered()

> **isCardRegistered**(): `boolean`

Defined in: [src/api/check-guards.ts:39](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/check-guards.ts#L39)

Checks if the card has been registered and initialized.
A registered card has valid, non-zero public keys.

#### Returns

`boolean`

`true` if both keys are valid hex strings and not zero-filled.

***

### isTagHash()

> **isTagHash**(`url`): `boolean`

Defined in: [src/api/check-guards.ts:74](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/check-guards.ts#L74)

Validates if the given string is a specific format of a tag hash.

#### Parameters

##### url

`string`

The string to validate.

#### Returns

`boolean`

`true` if the string is a 134-character hex string.
