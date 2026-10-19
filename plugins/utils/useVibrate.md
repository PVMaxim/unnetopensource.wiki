[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/useVibrate

# plugins/utils/useVibrate

## Interfaces

### UseVibrateOptions

Defined in: [src/plugins/utils/useVibrate.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useVibrate.ts#L9)

#### Extends

- [`ConfigurableNavigator`](datas.md#configurablenavigator)

#### Properties

##### interval?

> `optional` **interval**: `number`

Defined in: [src/plugins/utils/useVibrate.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useVibrate.ts#L32)

Interval to run a persistent vibration, in ms

Pass `0` to disable

###### Default

```ts
0
```

##### navigator?

> `optional` **navigator**: `Navigator`

Defined in: [src/plugins/utils/datas.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L38)

###### Inherited from

[`ConfigurableNavigator`](datas.md#configurablenavigator).[`navigator`](datas.md#navigator)

##### pattern?

> `optional` **pattern**: `MaybeRefOrGetter`\<`number` \| `number`[]\>

Defined in: [src/plugins/utils/useVibrate.ts:23](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useVibrate.ts#L23)

Vibration Pattern

An array of values describes alternating periods in which the
device is vibrating and not vibrating. Each value in the array
is converted to an integer, then interpreted alternately as
the number of milliseconds the device should vibrate and the
number of milliseconds it should not be vibrating

###### Default

```ts
[]
```

## Type Aliases

### UseVibrateReturn

> **UseVibrateReturn** = `ReturnType`\<*typeof* [`useVibrate`](#usevibrate)\>

Defined in: [src/plugins/utils/useVibrate.ts:87](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useVibrate.ts#L87)

## Functions

### useVibrate()

> **useVibrate**(`options?`): `object`

Defined in: [src/plugins/utils/useVibrate.ts:42](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useVibrate.ts#L42)

Reactive vibrate

#### Parameters

##### options?

[`UseVibrateOptions`](#usevibrateoptions)

#### Returns

`object`

##### intervalControls

> **intervalControls**: `undefined` \| [`Pausable`](datas.md#pausable)

##### isSupported

> **isSupported**: `ComputedRef`\<`boolean`\>

##### pattern

> **pattern**: `MaybeRefOrGetter`\<`number` \| `number`[]\>

##### stop()

> **stop**: () => `void`

###### Returns

`void`

##### vibrate()

> **vibrate**: (`pattern`) => `void`

###### Parameters

###### pattern

`number` | `number`[]

###### Returns

`void`

#### See

 - https://vueuse.org/useVibrate
 - https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API
