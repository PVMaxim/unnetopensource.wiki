[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/venom/abi/TokenRoot

# api/venom/abi/TokenRoot

## Variables

### TokenRootABI

> `const` **TokenRootABI**: `object`

Defined in: [src/api/venom/abi/TokenRoot.ts:1](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/abi/TokenRoot.ts#L1)

#### Type Declaration

##### ABI version

> `readonly` **ABI version**: `2` = `2`

##### data

> `readonly` **data**: readonly \[\{ `key`: `1`; `name`: `"name_"`; `type`: `"string"`; \}, \{ `key`: `2`; `name`: `"symbol_"`; `type`: `"string"`; \}, \{ `key`: `3`; `name`: `"decimals_"`; `type`: `"uint8"`; \}, \{ `key`: `4`; `name`: `"rootOwner_"`; `type`: `"address"`; \}, \{ `key`: `5`; `name`: `"walletCode_"`; `type`: `"cell"`; \}, \{ `key`: `6`; `name`: `"randomNonce_"`; `type`: `"uint256"`; \}, \{ `key`: `7`; `name`: `"deployer_"`; `type`: `"address"`; \}\]

##### events

> `readonly` **events**: readonly \[\] = `[]`

##### fields

> `readonly` **fields**: readonly \[\{ `name`: `"_pubkey"`; `type`: `"uint256"`; \}, \{ `name`: `"_timestamp"`; `type`: `"uint64"`; \}, \{ `name`: `"_constructorFlag"`; `type`: `"bool"`; \}, \{ `name`: `"name_"`; `type`: `"string"`; \}, \{ `name`: `"symbol_"`; `type`: `"string"`; \}, \{ `name`: `"decimals_"`; `type`: `"uint8"`; \}, \{ `name`: `"rootOwner_"`; `type`: `"address"`; \}, \{ `name`: `"walletCode_"`; `type`: `"cell"`; \}, \{ `name`: `"totalSupply_"`; `type`: `"uint128"`; \}, \{ `name`: `"burnPaused_"`; `type`: `"bool"`; \}, \{ `name`: `"burnByRootDisabled_"`; `type`: `"bool"`; \}, \{ `name`: `"mintDisabled_"`; `type`: `"bool"`; \}, \{ `name`: `"randomNonce_"`; `type`: `"uint256"`; \}, \{ `name`: `"deployer_"`; `type`: `"address"`; \}\]

##### functions

> `readonly` **functions**: readonly \[\{ `inputs`: readonly \[\{ `name`: `"initialSupplyTo"`; `type`: `"address"`; \}, \{ `name`: `"initialSupply"`; `type`: `"uint128"`; \}, \{ `name`: `"deployWalletValue"`; `type`: `"uint128"`; \}, \{ `name`: `"mintDisabled"`; `type`: `"bool"`; \}, \{ `name`: `"burnByRootDisabled"`; `type`: `"bool"`; \}, \{ `name`: `"burnPaused"`; `type`: `"bool"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}\]; `name`: `"constructor"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}, \{ `name`: `"interfaceID"`; `type`: `"uint32"`; \}\]; `name`: `"supportsInterface"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"bool"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"disableMint"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"bool"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"mintDisabled"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"bool"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"walletOwner"`; `type`: `"address"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"callbackTo"`; `type`: `"address"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"burnTokens"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"disableBurnByRoot"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"bool"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"burnByRootDisabled"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"bool"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"burnPaused"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"bool"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}, \{ `name`: `"paused"`; `type`: `"bool"`; \}\]; `name`: `"setBurnPaused"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"bool"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"newOwner"`; `type`: `"address"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `components`: readonly \[\{ `name`: `"value"`; `type`: `"uint128"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"callbacks"`; `type`: `"map(address,tuple)"`; \}\]; `name`: `"transferOwnership"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"name"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"string"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"symbol"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"string"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"decimals"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"uint8"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"totalSupply"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"uint128"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"walletCode"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"cell"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}\]; `name`: `"rootOwner"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"address"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}, \{ `name`: `"walletOwner"`; `type`: `"address"`; \}\]; `name`: `"walletOf"`; `outputs`: readonly \[\{ `name`: `"value0"`; `type`: `"address"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"answerId"`; `type`: `"uint32"`; \}, \{ `name`: `"walletOwner"`; `type`: `"address"`; \}, \{ `name`: `"deployWalletValue"`; `type`: `"uint128"`; \}\]; `name`: `"deployWallet"`; `outputs`: readonly \[\{ `name`: `"tokenWallet"`; `type`: `"address"`; \}\]; \}, \{ `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"recipient"`; `type`: `"address"`; \}, \{ `name`: `"deployWalletValue"`; `type`: `"uint128"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"notify"`; `type`: `"bool"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"mint"`; `outputs`: readonly \[\]; \}, \{ `id`: `"0x192B51B1"`; `inputs`: readonly \[\{ `name`: `"amount"`; `type`: `"uint128"`; \}, \{ `name`: `"walletOwner"`; `type`: `"address"`; \}, \{ `name`: `"remainingGasTo"`; `type`: `"address"`; \}, \{ `name`: `"callbackTo"`; `type`: `"address"`; \}, \{ `name`: `"payload"`; `type`: `"cell"`; \}\]; `name`: `"acceptBurn"`; `outputs`: readonly \[\]; \}, \{ `inputs`: readonly \[\{ `name`: `"to"`; `type`: `"address"`; \}\]; `name`: `"sendSurplusGas"`; `outputs`: readonly \[\]; \}\]

##### header

> `readonly` **header**: readonly \[`"pubkey"`, `"time"`, `"expire"`\]

##### version

> `readonly` **version**: `"2.2"` = `"2.2"`
