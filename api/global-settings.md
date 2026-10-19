[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/global-settings

# api/global-settings

## Interfaces

### UniGlobalSettings

Defined in: [src/api/global-settings.ts:3](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/global-settings.ts#L3)

#### Properties

##### ioMethod

> **ioMethod**: [`CardIoMethod`](#cardiomethod)

Defined in: [src/api/global-settings.ts:4](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/global-settings.ts#L4)

## Type Aliases

### CardIoMethod

> **CardIoMethod** = `"fido"` \| `"nfc"`

Defined in: [src/api/global-settings.ts:1](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/global-settings.ts#L1)

## Functions

### getUniSettings()

> **getUniSettings**(): [`UniGlobalSettings`](#uniglobalsettings)

Defined in: [src/api/global-settings.ts:11](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/global-settings.ts#L11)

#### Returns

[`UniGlobalSettings`](#uniglobalsettings)

***

### setUniSettings()

> **setUniSettings**(`settings`): `void`

Defined in: [src/api/global-settings.ts:15](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/global-settings.ts#L15)

#### Parameters

##### settings

[`UniGlobalSettings`](#uniglobalsettings)

#### Returns

`void`
