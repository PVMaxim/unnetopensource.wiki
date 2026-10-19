[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/pkg/venom\_card\_extra\_wasm

# api/pkg/venom\_card\_extra\_wasm

## Interfaces

### InitOutput

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L24)

#### Properties

##### \_\_wbindgen\_add\_to\_stack\_pointer()

> `readonly` **\_\_wbindgen\_add\_to\_stack\_pointer**: (`a`) => `number`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:31](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L31)

###### Parameters

###### a

`number`

###### Returns

`number`

##### \_\_wbindgen\_exn\_store()

> `readonly` **\_\_wbindgen\_exn\_store**: (`a`) => `void`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:33](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L33)

###### Parameters

###### a

`number`

###### Returns

`void`

##### \_\_wbindgen\_free()

> `readonly` **\_\_wbindgen\_free**: (`a`, `b`, `c`) => `void`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L32)

###### Parameters

###### a

`number`

###### b

`number`

###### c

`number`

###### Returns

`void`

##### \_\_wbindgen\_malloc()

> `readonly` **\_\_wbindgen\_malloc**: (`a`, `b`) => `number`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L29)

###### Parameters

###### a

`number`

###### b

`number`

###### Returns

`number`

##### \_\_wbindgen\_realloc()

> `readonly` **\_\_wbindgen\_realloc**: (`a`, `b`, `c`, `d`) => `number`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L30)

###### Parameters

###### a

`number`

###### b

`number`

###### c

`number`

###### d

`number`

###### Returns

`number`

##### deriveFromLabsMnemonic()

> `readonly` **deriveFromLabsMnemonic**: (`a`, `b`, `c`, `d`) => `void`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:28](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L28)

###### Parameters

###### a

`number`

###### b

`number`

###### c

`number`

###### d

`number`

###### Returns

`void`

##### generateLabsMnemonic()

> `readonly` **generateLabsMnemonic**: () => `number`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L27)

###### Returns

`number`

##### getBip39Hints()

> `readonly` **getBip39Hints**: (`a`, `b`) => `number`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L26)

###### Parameters

###### a

`number`

###### b

`number`

###### Returns

`number`

##### memory

> `readonly` **memory**: `Memory`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L25)

## Type Aliases

### InitInput

> **InitInput** = `RequestInfo` \| `URL` \| `Response` \| `BufferSource` \| `WebAssembly.Module`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L22)

***

### SyncInitInput

> **SyncInitInput** = `BufferSource` \| `WebAssembly.Module`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:36](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L36)

## Functions

### default()

> **default**(`module_or_path?`): `Promise`\<[`InitOutput`](#initoutput)\>

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:55](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L55)

If `module_or_path` is {RequestInfo} or {URL}, makes a request and
for everything else, calls `WebAssembly.instantiate` directly.

#### Parameters

##### module\_or\_path?

Passing `InitInput` directly is deprecated.

\{ `module_or_path`: InitInput \| Promise\<InitInput\>; \} | [`InitInput`](#initinput) | `Promise`\<[`InitInput`](#initinput)\>

#### Returns

`Promise`\<[`InitOutput`](#initoutput)\>

***

### deriveFromLabsMnemonic()

> **deriveFromLabsMnemonic**(`phrase`, `id`): `string`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L20)

Generate derived key by given 12-word BIP39 mnemonic

#### Parameters

##### phrase

`string`

##### id

`number`

#### Returns

`string`

***

### generateLabsMnemonic()

> **generateLabsMnemonic**(): `string`[]

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L13)

Generate 12-word BIP39 mnemonic

#### Returns

`string`[]

***

### getBip39Hints()

> **getBip39Hints**(`prefix`): `string`[]

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L8)

Get BIP39 mnemonic words by given prefix

#### Parameters

##### prefix

`string`

#### Returns

`string`[]

***

### initSync()

> **initSync**(`module`): [`InitOutput`](#initoutput)

Defined in: [src/api/pkg/venom\_card\_extra\_wasm.d.ts:45](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm.d.ts#L45)

Instantiates the given `module`, which can either be bytes or
a precompiled `WebAssembly.Module`.

#### Parameters

##### module

Passing `SyncInitInput` directly is deprecated.

\{ `module`: [`SyncInitInput`](#syncinitinput); \} | [`SyncInitInput`](#syncinitinput)

#### Returns

[`InitOutput`](#initoutput)
