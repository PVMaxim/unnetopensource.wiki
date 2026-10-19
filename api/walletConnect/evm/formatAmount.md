[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/formatAmount

# api/walletConnect/evm/formatAmount

## Functions

### formatAmount()

> **formatAmount**(`locale`, `amountStr`): `string`

Defined in: [src/api/walletConnect/evm/formatAmount.ts:66](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/formatAmount.ts#L66)

Formats the a token amount with variable precision and significant
digits.

If |amount| < 1, we display a maximum number of significant
digits.

If |amount| >= 1, we display all digits left of the decimal point.
We also display some decimal places for smaller amounts, and
gradually reduce the decimal precision as the amount
gets bigger until we only show whole numbers.

Examples:

| Amount               | Formatted          |
|----------------------|--------------------|
| 0                    | 0                  |
| 0.0000009            | <0.000001          |
| 0.0000456            | 0.000046           |
| 0.0004567            | 0.000457           |
| 0.003456             | 0.00346            |
| 0.023456             | 0.0235             |
| 0.125456             | 0.125              |
| 1.0034               | 1.003              |
| 1.034                | 1.034              |
| 1.3034               | 1.303              |
| 12.0345              | 12.03              |
| 121.456              | 121.5              |
| 1,034.123            | 1,034              |
| 47,361,034.006       | 47,361,034         |
| 12,130,982,923,409.5 | 12,130,982,923,410 |

#### Parameters

##### locale

`string`

##### amountStr

`string`

#### Returns

`string`
