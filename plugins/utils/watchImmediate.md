[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/watchImmediate

# plugins/utils/watchImmediate

## Type Aliases

### MapOldSources

> **MapOldSources**\<`T`, `Immediate`\> = \{ \[K in keyof T\]: T\[K\] extends WatchSource\<infer V\> ? Immediate extends true ? V \| undefined : V : never \}

Defined in: [src/plugins/utils/watchImmediate.ts:9](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/watchImmediate.ts#L9)

#### Type Parameters

##### T

`T`

##### Immediate

`Immediate`

***

### MapSources

> **MapSources**\<`T`\> = `{ [K in keyof T]: T[K] extends WatchSource<infer V> ? V : never }`

Defined in: [src/plugins/utils/watchImmediate.ts:5](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/watchImmediate.ts#L5)

#### Type Parameters

##### T

`T`

## Functions

### watchImmediate()

Shorthand for watching value with {immediate: true}

#### Call Signature

> **watchImmediate**\<`T`\>(`source`, `cb`, `options?`): `WatchStopHandle`

Defined in: [src/plugins/utils/watchImmediate.ts:14](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/watchImmediate.ts#L14)

##### Type Parameters

###### T

`T` *extends* readonly `WatchSource`\<`unknown`\>[]

##### Parameters

###### source

\[`...T[]`\]

###### cb

`WatchCallback`\<[`MapSources`](#mapsources)\<`T`\>, [`MapOldSources`](#mapoldsources)\<`T`, `true`\>\>

###### options?

`Omit`\<`WatchOptions`\<`true`\>, `"immediate"`\>

##### Returns

`WatchStopHandle`

#### Call Signature

> **watchImmediate**\<`T`\>(`source`, `cb`, `options?`): `WatchStopHandle`

Defined in: [src/plugins/utils/watchImmediate.ts:20](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/watchImmediate.ts#L20)

##### Type Parameters

###### T

`T`

##### Parameters

###### source

`WatchSource`\<`T`\>

###### cb

`WatchCallback`\<`T`, `undefined` \| `T`\>

###### options?

`Omit`\<`WatchOptions`\<`true`\>, `"immediate"`\>

##### Returns

`WatchStopHandle`

#### Call Signature

> **watchImmediate**\<`T`\>(`source`, `cb`, `options?`): `WatchStopHandle`

Defined in: [src/plugins/utils/watchImmediate.ts:26](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/watchImmediate.ts#L26)

##### Type Parameters

###### T

`T` *extends* `object`

##### Parameters

###### source

`T`

###### cb

`WatchCallback`\<`T`, `undefined` \| `T`\>

###### options?

`Omit`\<`WatchOptions`\<`true`\>, `"immediate"`\>

##### Returns

`WatchStopHandle`
