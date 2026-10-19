[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/venom/abi/WVEnomVault

# api/venom/abi/WVEnomVault

## Variables

### WVenomVaultABI

> `const` **WVenomVaultABI**: `object`

Defined in: [src/api/venom/abi/WVEnomVault.ts:1](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/abi/WVEnomVault.ts#L1)

#### Type Declaration

##### ABI version

> `readonly` **ABI version**: `2` = `2`

##### data

> `readonly` **data**: readonly \[\{ `key`: `1`; `name`: `"root_"`; `type`: `"address"`; \}, \{ `key`: `2`; `name`: `"owner_"`; `type`: `"address"`; \}\]

##### events

> `readonly` **events**: readonly \[\] = `[]`

##### fields

> `readonly` **fields**: readonly \[\{ `name`: `"_pubkey"`; `type`: `"uint256"`; \}, \{ `name`: `"_timestamp"`; `type`: `"uint64"`; \}, \{ `name`: `"_constructorFlag"`; `type`: `"bool"`; \}, \{ `name`: `"root_"`; `type`: `"address"`; \}, \{ `name`: `"owner_"`; `type`: `"address"`; \}, \{ `name`: `"balance_"`; `type`: `"uint128"`; \}, \{ `name`: `"version_"`; `type`: `"uint32"`; \}, \{ `name`: `"platformCode_"`; `type`: `"cell"`; \}\]

##### functions

> `readonly` **functions**: readonly \[\{ `inputs`: readonly \[\]; `name`: `"constructor"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}, \{ `name`: `"interfaceID"`; `type`: `"uint32"`; \}\]; `name`: `"supportsInterface"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"bool"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"specialWalletOwners"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"address[]"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"platformCode"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"cell"`; \}\]; \}, \{ `id`: `"0x15A038FB"`; `inputs`: readonly \[\{ `name`: `"value0"`; `type`: `"cell"`; \}, \{ `name`: `"value1"`; `type`: `"uint32"`; \}, \{ `name`: `"sender"`; `type`: `"address"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}\]; `name`: `"onDeployRetry"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"version"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"uint32"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}\]; `name`: `"upgrade"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"newCode"`; `type`: `"cell"`; \}, \{ `name`: `"newVersion"`; `type`: `"uint32"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}\]; `name`: `"acceptUpgrade"`; `outputs`: readonly \[\]; \}, \{ `id`: `"0x4384F298"`; `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"notify"`; `type`: `"bool"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"acceptMint"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"recipient"`; `type`: `"address"`; \}, \{ `name`: `"deployWalletValue"`; `type`: `"uint128"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"notify"`; `type`: `"bool"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"transfer"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"deployWalletValue"`; `type`: `"uint128"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"acceptNative"`; `outputs`: readonly \[\]; \}, \{ `id`: `"0x67A0B95F"`; `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"sender"`; `type`: `"address"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"notify"`; `type`: `"bool"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"acceptTransfer"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"callbackTo"`; `type`: `"address"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"burnByRoot"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}\]; `name`: `"destroy"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"callbackTo"`; `type`: `"address"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"burn"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"balance"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"uint128"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"owner"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"address"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"root"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"address"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"walletCode"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"cell"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"recipientTokenWallet"`; `type`: `"address"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"notify"`; `type`: `"bool"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"transferToWallet"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"to"`; `type`: `"address"`; \}\]; `name`: `"sendSurplusGas"`; `outputs`: readonly \[\]; \}\]

##### header

> `readonly` **header**: readonly \[`"pubkey"`, `"time"`, `"expire"`\]

##### version

> `readonly` **version**: `"2.2"` = `"2.2"`
