[**united-noncustodial-front**](../../../../../index.md)

***

[united-noncustodial-front](../../../../../index.md) / api/walletConnect/evm/metamask-transaction-controller/utils/simulation

# api/walletConnect/evm/metamask-transaction-controller/utils/simulation

## Enumerations

### SupportedToken

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L32)

#### Enumeration Members

##### ERC1155

> **ERC1155**: `"erc1155"`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:35](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L35)

##### ERC20

> **ERC20**: `"erc20"`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:33](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L33)

##### ERC20\_WRAPPED

> **ERC20\_WRAPPED**: `"erc20Wrapped"`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L38)

##### ERC721

> **ERC721**: `"erc721"`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L34)

##### ERC721\_LEGACY

> **ERC721\_LEGACY**: `"erc721Legacy"`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L41)

## Type Aliases

### GetSimulationDataRequest

> **GetSimulationDataRequest** = `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:46](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L46)

#### Properties

##### chainId

> **chainId**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:47](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L47)

##### data?

> `optional` **data**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:48](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L48)

##### from

> **from**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:49](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L49)

##### to?

> `optional` **to**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:50](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L50)

##### value?

> `optional` **value**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:51](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L51)

## Functions

### getEvents()

> **getEvents**(`response`): `ParsedEvent`[]

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:223](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L223)

Extract events from a simulation response.

#### Parameters

##### response

[`SimulationResponse`](simulation-api.md#simulationresponse)

The simulation response.

#### Returns

`ParsedEvent`[]

The parsed events.

***

### getSimulationData()

> **getSimulationData**(`request`, `options`): `Promise`\<[`SimulationData`](../types.md#simulationdata)\>

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts:113](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation.ts#L113)

Generate simulation data for a transaction.

#### Parameters

##### request

[`GetSimulationDataRequest`](#getsimulationdatarequest)

The transaction to simulate.

##### options

`GetSimulationDataOptions` = `{}`

Additional options.

#### Returns

`Promise`\<[`SimulationData`](../types.md#simulationdata)\>

The simulation data.
