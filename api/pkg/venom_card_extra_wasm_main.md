[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/pkg/venom\_card\_extra\_wasm\_main

# api/pkg/venom\_card\_extra\_wasm\_main

## Functions

### deriveFromLabsMnemonic()

> **deriveFromLabsMnemonic**(`phrase`, `id`): `string`

Defined in: [src/api/pkg/venom\_card\_extra\_wasm\_main.d.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm_main.d.ts#L20)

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

Defined in: [src/api/pkg/venom\_card\_extra\_wasm\_main.d.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm_main.d.ts#L13)

Generate 12-word BIP39 mnemonic

#### Returns

`string`[]

***

### getBip39Hints()

> **getBip39Hints**(`prefix`): `string`[]

Defined in: [src/api/pkg/venom\_card\_extra\_wasm\_main.d.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pkg/venom_card_extra_wasm_main.d.ts#L8)

Get BIP39 mnemonic words by given prefix

#### Parameters

##### prefix

`string`

#### Returns

`string`[]
