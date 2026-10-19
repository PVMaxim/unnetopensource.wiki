[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/errors

# api/errors

## Classes

### UniError

Defined in: [src/api/errors.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L24)

#### Extends

- `Error`

#### Extended by

- [`UniLowBalanceError`](#unilowbalanceerror)

#### Constructors

##### Constructor

> **new UniError**(`code`, `message?`): [`UniError`](#unierror)

Defined in: [src/api/errors.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L27)

###### Parameters

###### code

`"INTERNAL_ERROR"` | `"INVALID_ARGUMENT"` | `"NETWORK_ERROR"` | `"SERVER_ERROR"` | `"INVALID_CARD_RESPONSE"` | `"WALLET_NOT_DEPLOYED"` | `"WALLET_ALREADY_DEPLOYED"` | `"PUBLIC_KEY_MISMATCH"` | `"NOT_SUPPORTED"` | `"LOW_BALANCE"` | `"SAME_SENDER_AND_RECIPIENT"` | `"AMOUNT_TOO_SMALL"` | `"NOT_SIGNED"` | `"OUTDATED_TRANSACTION"`

###### message?

`string`

###### Returns

[`UniError`](#unierror)

###### Overrides

`Error.constructor`

#### Properties

##### code

> **code**: `"INTERNAL_ERROR"` \| `"INVALID_ARGUMENT"` \| `"NETWORK_ERROR"` \| `"SERVER_ERROR"` \| `"INVALID_CARD_RESPONSE"` \| `"WALLET_NOT_DEPLOYED"` \| `"WALLET_ALREADY_DEPLOYED"` \| `"PUBLIC_KEY_MISMATCH"` \| `"NOT_SUPPORTED"` \| `"LOW_BALANCE"` \| `"SAME_SENDER_AND_RECIPIENT"` \| `"AMOUNT_TOO_SMALL"` \| `"NOT_SIGNED"` \| `"OUTDATED_TRANSACTION"`

Defined in: [src/api/errors.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L25)

#### Methods

##### toJSON()

> **toJSON**(): `any`

Defined in: [src/api/errors.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L32)

###### Returns

`any`

***

### UniLowBalanceError

Defined in: [src/api/errors.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L37)

#### Extends

- [`UniError`](#unierror)

#### Constructors

##### Constructor

> **new UniLowBalanceError**(`tokenId`): [`UniLowBalanceError`](#unilowbalanceerror)

Defined in: [src/api/errors.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L38)

###### Parameters

###### tokenId

`string`

###### Returns

[`UniLowBalanceError`](#unilowbalanceerror)

###### Overrides

[`UniError`](#unierror).[`constructor`](#constructor)

#### Properties

##### code

> **code**: `"INTERNAL_ERROR"` \| `"INVALID_ARGUMENT"` \| `"NETWORK_ERROR"` \| `"SERVER_ERROR"` \| `"INVALID_CARD_RESPONSE"` \| `"WALLET_NOT_DEPLOYED"` \| `"WALLET_ALREADY_DEPLOYED"` \| `"PUBLIC_KEY_MISMATCH"` \| `"NOT_SUPPORTED"` \| `"LOW_BALANCE"` \| `"SAME_SENDER_AND_RECIPIENT"` \| `"AMOUNT_TOO_SMALL"` \| `"NOT_SIGNED"` \| `"OUTDATED_TRANSACTION"`

Defined in: [src/api/errors.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L25)

###### Inherited from

[`UniError`](#unierror).[`code`](#code)

##### tokenId

> `readonly` **tokenId**: `string`

Defined in: [src/api/errors.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L38)

#### Methods

##### toJSON()

> **toJSON**(): `any`

Defined in: [src/api/errors.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L32)

###### Returns

`any`

###### Inherited from

[`UniError`](#unierror).[`toJSON`](#tojson)

## Functions

### assert()

> **assert**(`condition`, `message?`): `asserts condition`

Defined in: [src/api/errors.ts:45](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L45)

#### Parameters

##### condition

`unknown`

##### message?

`string`

#### Returns

`asserts condition`

***

### assertArgument()

> **assertArgument**(`condition`, `message?`): `asserts condition`

Defined in: [src/api/errors.ts:51](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/errors.ts#L51)

#### Parameters

##### condition

`unknown`

##### message?

`string`

#### Returns

`asserts condition`
