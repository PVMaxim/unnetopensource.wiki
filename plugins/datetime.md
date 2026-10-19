[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / plugins/datetime

# plugins/datetime

## Functions

### format()

> **format**(`date`, `exp`): `string`

Defined in: [src/plugins/datetime/index.ts:11](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/datetime/index.ts#L11)

Use this API for simple, most common formatting.

#### Parameters

##### date

`Date`

Date object, which should be used.

##### exp

`string`

String, which you want to format, for example: `{yyyy}-{MM}-{dd}` or Current time: `{hh}:{mm}:{ss}`.

#### Returns

`string`

String with formatted date.

#### Example

```ts
format(new Date(2014, 1, 11), '{yyyy}-{MM}-{dd}') //=> '2014-01-11'
```

## References

### localeFormat

Renames and re-exports [default](datetime/locale.md#default)
