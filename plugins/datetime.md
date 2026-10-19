[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / plugins/datetime

# plugins/datetime

## Functions

### format()

> **format**(`date`, `exp`): `string`

Defined in: [src/plugins/datetime/index.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/datetime/index.ts#L11)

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
