[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/datetime/locale

# plugins/datetime/locale

## Variables

### default()

> **default**: (`date`, `exp`, `locale?`) => `string`

Defined in: [src/plugins/datetime/locale.ts:12](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/datetime/locale.ts#L12)

Use this API for locale-based formatting.

#### Parameters

##### date

`Date`

Date object, which should be used.

##### exp

`string`

String, which you want to format, for example: `{MMMM}` or `Day of week: {EEE}`.

##### locale?

Locale(s), which will be used for formatting.

`string` | `string`[]

#### Returns

`string`

String with formatted date.

#### Example

```ts
localeFormat(new Date(2014, 1, 11), '{MMM}') //=> 'Jan'
```
