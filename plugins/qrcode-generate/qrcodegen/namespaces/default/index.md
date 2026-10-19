[**united-noncustodial-front**](../../../../../index.md)

***

[united-noncustodial-front](../../../../../index.md) / [plugins/qrcode-generate/qrcodegen](../../index.md) / default

# default

## Namespaces

- [QrCode](namespaces/QrCode.md)
- [QrSegment](namespaces/QrSegment.md)

## Classes

### QrCode

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:52](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L52)

#### Constructors

##### Constructor

> **new QrCode**(`version`, `errorCorrectionLevel`, `dataCodewords`, `msk`): [`QrCode`](#qrcode)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:174](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L174)

###### Parameters

###### version

`number`

###### errorCorrectionLevel

[`Ecc`](namespaces/QrCode.md#ecc)

###### dataCodewords

readonly `number`[]

###### msk

`number`

###### Returns

[`QrCode`](#qrcode)

#### Properties

##### errorCorrectionLevel

> `readonly` **errorCorrectionLevel**: [`Ecc`](namespaces/QrCode.md#ecc)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:180](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L180)

##### mask

> `readonly` **mask**: `number`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:158](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L158)

##### size

> `readonly` **size**: `number`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:153](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L153)

##### version

> `readonly` **version**: `number`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:177](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L177)

##### MAX\_VERSION

> `readonly` `static` **MAX\_VERSION**: `number` = `40`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:679](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L679)

##### MIN\_VERSION

> `readonly` `static` **MIN\_VERSION**: `number` = `1`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:677](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L677)

#### Methods

##### getModule()

> **getModule**(`x`, `y`): `boolean`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:235](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L235)

###### Parameters

###### x

`number`

###### y

`number`

###### Returns

`boolean`

##### getModules()

> **getModules**(): `boolean`[][]

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:239](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L239)

###### Returns

`boolean`[][]

##### encodeBinary()

> `static` **encodeBinary**(`data`, `ecl`): [`QrCode`](#qrcode)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:71](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L71)

###### Parameters

###### data

readonly `number`[]

###### ecl

[`Ecc`](namespaces/QrCode.md#ecc)

###### Returns

[`QrCode`](#qrcode)

##### encodeSegments()

> `static` **encodeSegments**(`segs`, `ecl`, `minVersion`, `maxVersion`, `mask`, `boostEcl`): [`QrCode`](#qrcode)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:88](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L88)

###### Parameters

###### segs

readonly [`QrSegment`](#qrsegment)[]

###### ecl

[`Ecc`](namespaces/QrCode.md#ecc)

###### minVersion

`number` = `1`

###### maxVersion

`number` = `40`

###### mask

`number` = `-1`

###### boostEcl

`boolean` = `true`

###### Returns

[`QrCode`](#qrcode)

##### encodeText()

> `static` **encodeText**(`text`, `ecl`): [`QrCode`](#qrcode)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:61](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L61)

###### Parameters

###### text

`string`

###### ecl

[`Ecc`](namespaces/QrCode.md#ecc)

###### Returns

[`QrCode`](#qrcode)

***

### QrSegment

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:745](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L745)

#### Constructors

##### Constructor

> **new QrSegment**(`mode`, `numChars`, `bitData`): [`QrSegment`](#qrsegment)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:848](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L848)

###### Parameters

###### mode

[`Mode`](namespaces/QrSegment.md#mode)

###### numChars

`number`

###### bitData

`number`[]

###### Returns

[`QrSegment`](#qrsegment)

#### Properties

##### mode

> `readonly` **mode**: [`Mode`](namespaces/QrSegment.md#mode)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:850](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L850)

##### numChars

> `readonly` **numChars**: `number`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:855](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L855)

#### Methods

##### getData()

> **getData**(): `number`[]

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:869](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L869)

###### Returns

`number`[]

##### getTotalBits()

> `static` **getTotalBits**(`segs`, `version`): `number`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:876](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L876)

###### Parameters

###### segs

readonly [`QrSegment`](#qrsegment)[]

###### version

`number`

###### Returns

`number`

##### isAlphanumeric()

> `static` **isAlphanumeric**(`text`): `boolean`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:838](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L838)

###### Parameters

###### text

`string`

###### Returns

`boolean`

##### isNumeric()

> `static` **isNumeric**(`text`): `boolean`

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:830](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L830)

###### Parameters

###### text

`string`

###### Returns

`boolean`

##### makeAlphanumeric()

> `static` **makeAlphanumeric**(`text`): [`QrSegment`](#qrsegment)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:777](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L777)

###### Parameters

###### text

`string`

###### Returns

[`QrSegment`](#qrsegment)

##### makeBytes()

> `static` **makeBytes**(`data`): [`QrSegment`](#qrsegment)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:752](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L752)

###### Parameters

###### data

readonly `number`[]

###### Returns

[`QrSegment`](#qrsegment)

##### makeEci()

> `static` **makeEci**(`assignVal`): [`QrSegment`](#qrsegment)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:810](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L810)

###### Parameters

###### assignVal

`number`

###### Returns

[`QrSegment`](#qrsegment)

##### makeNumeric()

> `static` **makeNumeric**(`digits`): [`QrSegment`](#qrsegment)

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:761](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L761)

###### Parameters

###### digits

`string`

###### Returns

[`QrSegment`](#qrsegment)

##### makeSegments()

> `static` **makeSegments**(`text`): [`QrSegment`](#qrsegment)[]

Defined in: [src/plugins/qrcode-generate/qrcodegen.ts:795](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-generate/qrcodegen.ts#L795)

###### Parameters

###### text

`string`

###### Returns

[`QrSegment`](#qrsegment)[]
