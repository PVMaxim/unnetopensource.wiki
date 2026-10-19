[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/useNetwork

# plugins/utils/useNetwork

## Interfaces

### ConfigurableWindow

Defined in: [src/plugins/utils/useNetwork.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L9)

#### Properties

##### window?

> `optional` **window**: `Window`

Defined in: [src/plugins/utils/useNetwork.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L13)

***

### NetworkState

Defined in: [src/plugins/utils/useNetwork.ts:31](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L31)

#### Properties

##### downlink

> **downlink**: `Readonly`\<`ShallowRef`\<`number` \| `undefined`\>\>

Defined in: [src/plugins/utils/useNetwork.ts:48](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L48)

The download speed in Mbps.

##### downlinkMax

> **downlinkMax**: `Readonly`\<`ShallowRef`\<`number` \| `undefined`\>\>

Defined in: [src/plugins/utils/useNetwork.ts:52](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L52)

The max reachable download speed in Mbps.

##### effectiveType

> **effectiveType**: `Readonly`\<`ShallowRef`\<[`NetworkEffectiveType`](#networkeffectivetype) \| `undefined`\>\>

Defined in: [src/plugins/utils/useNetwork.ts:56](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L56)

The detected effective speed type.

##### isOnline

> **isOnline**: `Readonly`\<`ShallowRef`\<`boolean`\>\>

Defined in: [src/plugins/utils/useNetwork.ts:36](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L36)

If the user is currently connected.

##### isSupported

> **isSupported**: `ComputedRef`\<`boolean`\>

Defined in: [src/plugins/utils/useNetwork.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L32)

##### offlineAt

> **offlineAt**: `Readonly`\<`ShallowRef`\<`number` \| `undefined`\>\>

Defined in: [src/plugins/utils/useNetwork.ts:40](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L40)

The time since the user was last connected.

##### onlineAt

> **onlineAt**: `Readonly`\<`ShallowRef`\<`number` \| `undefined`\>\>

Defined in: [src/plugins/utils/useNetwork.ts:44](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L44)

At this time, if the user is offline and reconnects

##### rtt

> **rtt**: `Readonly`\<`ShallowRef`\<`number` \| `undefined`\>\>

Defined in: [src/plugins/utils/useNetwork.ts:60](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L60)

The estimated effective round-trip time of the current connection.

##### saveData

> **saveData**: `Readonly`\<`ShallowRef`\<`boolean` \| `undefined`\>\>

Defined in: [src/plugins/utils/useNetwork.ts:64](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L64)

If the user activated data saver mode.

##### type

> **type**: `Readonly`\<`ShallowRef`\<[`NetworkType`](#networktype)\>\>

Defined in: [src/plugins/utils/useNetwork.ts:68](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L68)

The detected connection/network type.

## Type Aliases

### NetworkEffectiveType

> **NetworkEffectiveType** = `"slow-2g"` \| `"2g"` \| `"3g"` \| `"4g"` \| `undefined`

Defined in: [src/plugins/utils/useNetwork.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L29)

***

### NetworkType

> **NetworkType** = `"bluetooth"` \| `"cellular"` \| `"ethernet"` \| `"none"` \| `"wifi"` \| `"wimax"` \| `"other"` \| `"unknown"`

Defined in: [src/plugins/utils/useNetwork.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L27)

***

### UseNetworkReturn

> **UseNetworkReturn** = `ReturnType`\<*typeof* [`useNetwork`](#usenetwork)\>

Defined in: [src/plugins/utils/useNetwork.ts:145](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L145)

## Functions

### useNetwork()

> **useNetwork**(`options`): `Readonly`\<[`NetworkState`](#networkstate)\>

Defined in: [src/plugins/utils/useNetwork.ts:77](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L77)

Reactive Network status.

#### Parameters

##### options

[`ConfigurableWindow`](#configurablewindow) = `{}`

#### Returns

`Readonly`\<[`NetworkState`](#networkstate)\>

#### See

https://vueuse.org/useNetwork

***

### useSupported()

> **useSupported**(`callback`): `ComputedRef`\<`boolean`\>

Defined in: [src/plugins/utils/useNetwork.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useNetwork.ts#L16)

#### Parameters

##### callback

() => `unknown`

#### Returns

`ComputedRef`\<`boolean`\>
