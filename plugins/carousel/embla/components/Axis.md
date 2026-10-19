[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/Axis

# plugins/carousel/embla/components/Axis

## Type Aliases

### AxisDirectionOptionType

> **AxisDirectionOptionType** = `"ltr"` \| `"rtl"`

Defined in: [src/plugins/carousel/embla/components/Axis.ts:4](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L4)

***

### AxisOptionType

> **AxisOptionType** = `"x"` \| `"y"`

Defined in: [src/plugins/carousel/embla/components/Axis.ts:3](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L3)

***

### AxisType

> **AxisType** = `object`

Defined in: [src/plugins/carousel/embla/components/Axis.ts:7](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L7)

#### Properties

##### cross

> **cross**: [`AxisOptionType`](#axisoptiontype)

Defined in: [src/plugins/carousel/embla/components/Axis.ts:9](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L9)

##### direction()

> **direction**: (`n`) => `number`

Defined in: [src/plugins/carousel/embla/components/Axis.ts:13](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L13)

###### Parameters

###### n

`number`

###### Returns

`number`

##### endEdge

> **endEdge**: `AxisEdgeType`

Defined in: [src/plugins/carousel/embla/components/Axis.ts:11](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L11)

##### measureSize()

> **measureSize**: (`nodeRect`) => `number`

Defined in: [src/plugins/carousel/embla/components/Axis.ts:12](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L12)

###### Parameters

###### nodeRect

[`NodeRectType`](NodeRects.md#noderecttype)

###### Returns

`number`

##### scroll

> **scroll**: [`AxisOptionType`](#axisoptiontype)

Defined in: [src/plugins/carousel/embla/components/Axis.ts:8](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L8)

##### startEdge

> **startEdge**: `AxisEdgeType`

Defined in: [src/plugins/carousel/embla/components/Axis.ts:10](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L10)

## Functions

### Axis()

> **Axis**(`axis`, `contentDirection`): [`AxisType`](#axistype)

Defined in: [src/plugins/carousel/embla/components/Axis.ts:16](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Axis.ts#L16)

#### Parameters

##### axis

[`AxisOptionType`](#axisoptiontype)

##### contentDirection

[`AxisDirectionOptionType`](#axisdirectionoptiontype)

#### Returns

[`AxisType`](#axistype)
