[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/sub-utils

# api/sub-utils

## Functions

### copyToClipboard()

> **copyToClipboard**(`str`): `Promise`\<`boolean`\>

Defined in: [src/api/sub-utils.ts:241](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L241)

#### Parameters

##### str

`string`

#### Returns

`Promise`\<`boolean`\>

***

### deniteAndroid201()

> **deniteAndroid201**(): `boolean`

Defined in: [src/api/sub-utils.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L24)

Detects if card version 201 and run on Android.

#### Returns

`boolean`

True if running in not on Android device adn card version not 201.

***

### getDecodedVersion()

> **getDecodedVersion**(`data`): `null` \| `string`

Defined in: [src/api/sub-utils.ts:181](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L181)

Converts a hexadecimal string into a dot-separated version string.

#### Parameters

##### data

`string`

Hexadecimal version data.

#### Returns

`null` \| `string`

- Dot-separated version or null if invalid.

***

### getDefaultCardListner()

> **getDefaultCardListner**(): `void`

Defined in: [src/api/sub-utils.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L32)

Sets default card reader priority based on device type or WebView environment.

#### Returns

`void`

***

### getErrorMessage()

> **getErrorMessage**(`err`, `moduleName`): `object`

Defined in: [src/api/sub-utils.ts:191](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L191)

Extracts and formats an error message from the given error object.

#### Parameters

##### err

`any`

The error object.

##### moduleName

`null` | `string`

#### Returns

`object`

- Formatted error message.

##### message

> **message**: `null` \| `string`

##### title

> **title**: `null` \| `string`

***

### getPriceMultiplie()

> **getPriceMultiplie**(`one`, `two`): `BigNumber`

Defined in: [src/api/sub-utils.ts:103](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L103)

Multiplies two numbers and returns the result.

#### Parameters

##### one

The first factor.

`string` | `number`

##### two

The second factor.

`string` | `number`

#### Returns

`BigNumber`

- The multiplication result.

***

### getPricePercent()

> **getPricePercent**(`sum`, `percent`): `BigNumber`

Defined in: [src/api/sub-utils.ts:92](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L92)

Calculates the new sum after applying a percentage to it.
Adds or subtracts the percentage based on its sign.

#### Parameters

##### sum

The base value.

`string` | `number`

##### percent

The percentage to apply.

`string` | `number`

#### Returns

`BigNumber`

- Resulting BigNumber after percentage adjustment.

***

### getTokenIcon()

> **getTokenIcon**(`providerName`): `null`

Defined in: [src/api/sub-utils.ts:64](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L64)

#### Parameters

##### providerName

`any`

#### Returns

`null`

***

### isTheSamePublicKey()

> **isTheSamePublicKey**(`key`): `boolean`

Defined in: [src/api/sub-utils.ts:149](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L149)

Checks if the provided public key matches the stored one.
Clears data and unregisters token store if not matching.

#### Parameters

##### key

`any`

The public key to compare.

#### Returns

`boolean`

- True if keys match, false otherwise.

***

### isTheSamePublicKeyGuard()

> **isTheSamePublicKeyGuard**(`key`): `boolean` \| `void`

Defined in: [src/api/sub-utils.ts:165](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L165)

Similar to isTheSamePublicKey but redirects to authorization on mismatch.

#### Parameters

##### key

`any`

The public key to compare.

#### Returns

`boolean` \| `void`

- True if keys match, false if redirected.

***

### isWebViewApp()

> **isWebViewApp**(): `boolean`

Defined in: [src/api/sub-utils.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L16)

Detects if the app is running inside a Flutter WebView.

#### Returns

`boolean`

True if running in a WebView, false otherwise.

***

### roundNumber()

> **roundNumber**(`str`, `val`): `string` \| `BigNumber`

Defined in: [src/api/sub-utils.ts:115](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L115)

Rounds a number to a fixed number of decimal places using ROUND_UP mode.

#### Parameters

##### str

The number to round.

`string` | `number`

##### val

`number`

The number of decimal places.

#### Returns

`string` \| `BigNumber`

- The rounded number or '-' if invalid input.

***

### roundNumberIntMin()

> **roundNumberIntMin**(`str`): `string` \| `BigNumber`

Defined in: [src/api/sub-utils.ts:126](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L126)

Rounds a integer number t using ROUND_DOWN mode.

#### Parameters

##### str

The number to round.

`string` | `number`

#### Returns

`string` \| `BigNumber`

- The rounded number or '-' if invalid input.

***

### wait()

> **wait**(`interval`): `Promise`\<`void`\>

Defined in: [src/api/sub-utils.ts:137](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/sub-utils.ts#L137)

Delays execution for the given time interval.

#### Parameters

##### interval

`number`

Time to wait in milliseconds.

#### Returns

`Promise`\<`void`\>

- Promise resolved after the delay.
