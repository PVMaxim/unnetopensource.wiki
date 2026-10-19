[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/watchImmediate

# plugins/utils/watchImmediate

## Type Aliases

### MapOldSources

> **MapOldSources**\<`T`, `Immediate`\> = \{ \[K in keyof T\]: T\[K\] extends WatchSource\<infer V\> ? Immediate extends true ? V \| undefined : V : never \}

Defined in: [src/plugins/utils/watchImmediate.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/watchImmediate.ts#L9)

#### Type Parameters

##### T

`T`

##### Immediate

`Immediate`

***

### MapSources

> **MapSources**\<`T`\> = `{ [K in keyof T]: T[K] extends WatchSource<infer V> ? V : never }`

Defined in: [src/plugins/utils/watchImmediate.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/watchImmediate.ts#L5)

#### Type Parameters

##### T

`T`

## Functions

### watchImmediate()

Shorthand for watching value with {immediate: true}

#### Call Signature

> **watchImmediate**\<`T`\>(`source`, `cb`, `options?`): `WatchStopHandle`

Defined in: [src/plugins/utils/watchImmediate.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/watchImmediate.ts#L14)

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

Defined in: [src/plugins/utils/watchImmediate.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/watchImmediate.ts#L20)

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

Defined in: [src/plugins/utils/watchImmediate.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/watchImmediate.ts#L26)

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
