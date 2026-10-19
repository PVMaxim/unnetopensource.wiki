[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/evm/providers/etherscan

# api/evm/providers/etherscan

## Classes

### EtherScanHistory

Defined in: [src/api/evm/providers/etherscan.ts:37](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/evm/providers/etherscan.ts#L37)

#### Implements

- [`HistoryProvider`](../../common.md#historyprovider)

#### Constructors

##### Constructor

> **new EtherScanHistory**(`args`): [`EtherScanHistory`](#etherscanhistory)

Defined in: [src/api/evm/providers/etherscan.ts:44](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/evm/providers/etherscan.ts#L44)

###### Parameters

###### args

###### baseUrl

`string`

###### txUrlFormatter

(`id`) => `string`

###### Returns

[`EtherScanHistory`](#etherscanhistory)

#### Methods

##### getNativeTransactions()

> **getNativeTransactions**(`owner`): `Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

Defined in: [src/api/evm/providers/etherscan.ts:52](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/evm/providers/etherscan.ts#L52)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

###### Implementation of

[`HistoryProvider`](../../common.md#historyprovider).[`getNativeTransactions`](../../common.md#getnativetransactions)

##### getTokenTransactions()

> **getTokenTransactions**(`args`): `Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

Defined in: [src/api/evm/providers/etherscan.ts:84](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/evm/providers/etherscan.ts#L84)

###### Parameters

###### args

###### owner

`string`

###### token

`string`

###### Returns

`Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

###### Implementation of

[`HistoryProvider`](../../common.md#historyprovider).[`getTokenTransactions`](../../common.md#gettokentransactions)
