[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/evmAmount

# api/walletConnect/evm/evmAmount

## Classes

### EvmAmount

Defined in: [src/api/walletConnect/evm/evmAmount.ts:7](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmAmount.ts#L7)

#### Constructors

##### Constructor

> **new EvmAmount**(`units`, `decimals`): [`EvmAmount`](#evmamount)

Defined in: [src/api/walletConnect/evm/evmAmount.ts:10](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmAmount.ts#L10)

###### Parameters

###### units

`BigNumberish`

###### decimals

`number`

###### Returns

[`EvmAmount`](#evmamount)

#### Methods

##### asDecimal()

> **asDecimal**(): `string`

Defined in: [src/api/walletConnect/evm/evmAmount.ts:44](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmAmount.ts#L44)

###### Returns

`string`

##### asDecimalUnits()

> **asDecimalUnits**(): `string`

Defined in: [src/api/walletConnect/evm/evmAmount.ts:40](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmAmount.ts#L40)

###### Returns

`string`

##### getDecimals()

> **getDecimals**(): `number`

Defined in: [src/api/walletConnect/evm/evmAmount.ts:48](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmAmount.ts#L48)

###### Returns

`number`

##### isZero()

> **isZero**(): `boolean`

Defined in: [src/api/walletConnect/evm/evmAmount.ts:36](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmAmount.ts#L36)

###### Returns

`boolean`

##### forTokenActorRef()

> `static` **forTokenActorRef**(`units`, `tokenActorRef`): [`EvmAmountRef`](#evmamountref)

Defined in: [src/api/walletConnect/evm/evmAmount.ts:17](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmAmount.ts#L17)

###### Parameters

###### units

`BigNumberish`

###### tokenActorRef

`Ref`

###### Returns

[`EvmAmountRef`](#evmamountref)

## Type Aliases

### EvmAmountRef

> **EvmAmountRef** = `Ref`\<[`EvmAmount`](#evmamount) \| `undefined`\>

Defined in: [src/api/walletConnect/evm/evmAmount.ts:5](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmAmount.ts#L5)
