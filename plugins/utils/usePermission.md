[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/usePermission

# plugins/utils/usePermission

## Interfaces

### UsePermissionOptions

Defined in: [src/plugins/utils/usePermission.ts:31](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L31)

#### Extends

- [`ConfigurableNavigator`](datas.md#configurablenavigator)

#### Type Parameters

##### Controls

`Controls` *extends* `boolean`

#### Properties

##### controls?

> `optional` **controls**: `Controls`

Defined in: [src/plugins/utils/usePermission.ts:37](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L37)

Expose more controls

###### Default

```ts
false
```

##### navigator?

> `optional` **navigator**: `Navigator`

Defined in: [src/plugins/utils/datas.ts:38](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/datas.ts#L38)

###### Inherited from

[`ConfigurableNavigator`](datas.md#configurablenavigator).[`navigator`](datas.md#navigator)

***

### UsePermissionReturnWithControls

Defined in: [src/plugins/utils/usePermission.ts:41](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L41)

#### Properties

##### isSupported

> **isSupported**: `ComputedRef`\<`boolean`\>

Defined in: [src/plugins/utils/usePermission.ts:43](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L43)

##### query()

> **query**: () => `Promise`\<`undefined` \| `PermissionStatus`\>

Defined in: [src/plugins/utils/usePermission.ts:44](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L44)

###### Returns

`Promise`\<`undefined` \| `PermissionStatus`\>

##### state

> **state**: [`UsePermissionReturn`](#usepermissionreturn)

Defined in: [src/plugins/utils/usePermission.ts:42](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L42)

## Type Aliases

### GeneralPermissionDescriptor

> **GeneralPermissionDescriptor** = `PermissionDescriptor` \| \{ `name`: `DescriptorNamePolyfill`; \}

Defined in: [src/plugins/utils/usePermission.ts:27](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L27)

***

### UsePermissionReturn

> **UsePermissionReturn** = `Readonly`\<`ShallowRef`\<`PermissionState` \| `undefined`\>\>

Defined in: [src/plugins/utils/usePermission.ts:40](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L40)

## Functions

### usePermission()

#### Call Signature

> **usePermission**(`permissionDesc`, `options?`): [`UsePermissionReturn`](#usepermissionreturn)

Defined in: [src/plugins/utils/usePermission.ts:50](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L50)

Reactive Permissions API.

##### Parameters

###### permissionDesc

`"push"` | [`GeneralPermissionDescriptor`](#generalpermissiondescriptor) | `"geolocation"` | `"midi"` | `"notifications"` | `"persistent-storage"` | `"screen-wake-lock"` | `"storage-access"` | `"accelerometer"` | `"accessibility-events"` | `"ambient-light-sensor"` | `"background-sync"` | `"camera"` | `"clipboard-read"` | `"clipboard-write"` | `"gyroscope"` | `"magnetometer"` | `"microphone"` | `"payment-handler"` | `"speaker"` | `"local-fonts"`

###### options?

[`UsePermissionOptions`](#usepermissionoptions)\<`false`\>

##### Returns

[`UsePermissionReturn`](#usepermissionreturn)

#### Call Signature

> **usePermission**(`permissionDesc`, `options`): [`UsePermissionReturnWithControls`](#usepermissionreturnwithcontrols)

Defined in: [src/plugins/utils/usePermission.ts:54](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/usePermission.ts#L54)

Reactive Permissions API.

##### Parameters

###### permissionDesc

`"push"` | [`GeneralPermissionDescriptor`](#generalpermissiondescriptor) | `"geolocation"` | `"midi"` | `"notifications"` | `"persistent-storage"` | `"screen-wake-lock"` | `"storage-access"` | `"accelerometer"` | `"accessibility-events"` | `"ambient-light-sensor"` | `"background-sync"` | `"camera"` | `"clipboard-read"` | `"clipboard-write"` | `"gyroscope"` | `"magnetometer"` | `"microphone"` | `"payment-handler"` | `"speaker"` | `"local-fonts"`

###### options

[`UsePermissionOptions`](#usepermissionoptions)\<`true`\>

##### Returns

[`UsePermissionReturnWithControls`](#usepermissionreturnwithcontrols)
