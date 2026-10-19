[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / plugins/qrcode-reader/misc/callforth

# plugins/qrcode-reader/misc/callforth

## Functions

### eventOn()

> **eventOn**(`eventTarget`, `successEvent`, `errorEvent`): `Promise`\<`Event`\>

Defined in: [src/plugins/qrcode-reader/misc/callforth.ts:1](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/qrcode-reader/misc/callforth.ts#L1)

#### Parameters

##### eventTarget

`EventTarget`

##### successEvent

`string`

##### errorEvent

`string` = `'error'`

#### Returns

`Promise`\<`Event`\>

***

### polling()

> **polling**(`predicate`, `options`): `Promise`\<`undefined`\>

Defined in: [src/plugins/qrcode-reader/misc/callforth.ts:31](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/qrcode-reader/misc/callforth.ts#L31)

#### Parameters

##### predicate

`any`

##### options

###### interval

`number`

###### maxTries

`number`

#### Returns

`Promise`\<`undefined`\>

***

### timeout()

> **timeout**(`milliseconds`): `Promise`\<`unknown`\>

Defined in: [src/plugins/qrcode-reader/misc/callforth.ts:27](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/qrcode-reader/misc/callforth.ts#L27)

#### Parameters

##### milliseconds

`number`

#### Returns

`Promise`\<`unknown`\>
