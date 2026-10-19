[**united-noncustodial-front**](../../../../../index.md)

***

[united-noncustodial-front](../../../../../index.md) / api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api

# api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api

## Type Aliases

### SimulationRequest

> **SimulationRequest** = `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:35](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L35)

Request to the simulation API to simulate transactions.

#### Properties

##### blockOverrides?

> `optional` **blockOverrides**: `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:42](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L42)

###### time?

> `optional` **time**: `Hex`

##### overrides?

> `optional` **overrides**: `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:49](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L49)

Overrides to the state of the blockchain, keyed by smart contract address.

###### Index Signature

\[`address`: `` `0x${string}` ``\]: `object`

##### transactions

> **transactions**: [`SimulationRequestTransaction`](#simulationrequesttransaction)[]

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:40](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L40)

Transactions to be sequentially simulated.
State changes impact subsequent transactions in the list.

##### withCallTrace?

> `optional` **withCallTrace**: `boolean`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:62](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L62)

Whether to include call traces in the response.
Defaults to false.

##### withLogs?

> `optional` **withLogs**: `boolean`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:68](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L68)

Whether to include event logs in the response.
Defaults to false.

***

### SimulationRequestTransaction

> **SimulationRequestTransaction** = `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L11)

Single transaction to simulate in a simulation API request.

#### Properties

##### data?

> `optional` **data**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L13)

Data to send with the transaction.

##### from

> **from**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L16)

Sender of the transaction.

##### gas?

> `optional` **gas**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L19)

Gas limit for the transaction.

##### maxFeePerGas?

> `optional` **maxFeePerGas**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L22)

Maximum fee per gas for the transaction.

##### maxPriorityFeePerGas?

> `optional` **maxPriorityFeePerGas**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L25)

Maximum priority fee per gas for the transaction.

##### to?

> `optional` **to**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:28](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L28)

Recipient of the transaction.

##### value?

> `optional` **value**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:31](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L31)

Value to send with the transaction.

***

### SimulationResponse

> **SimulationResponse** = `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:133](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L133)

Response from the simulation API.

#### Properties

##### transactions

> **transactions**: [`SimulationResponseTransaction`](#simulationresponsetransaction)[]

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:135](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L135)

Simulation data for each transaction in the request.

***

### SimulationResponseCallTrace

> **SimulationResponseCallTrace** = `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:84](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L84)

Call trace of a single simulated transaction.

#### Properties

##### calls

> **calls**: [`SimulationResponseCallTrace`](#simulationresponsecalltrace)[]

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:86](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L86)

Nested calls.

##### logs

> **logs**: [`SimulationResponseLog`](#simulationresponselog)[]

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:89](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L89)

Raw event logs created by the call.

***

### SimulationResponseLog

> **SimulationResponseLog** = `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:72](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L72)

Raw event log emitted by a simulated transaction.

#### Properties

##### address

> **address**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:74](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L74)

Address of the account that created the event.

##### data

> **data**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:77](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L77)

Raw data in the event that is not indexed.

##### topics

> **topics**: `Hex`[]

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:80](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L80)

Raw indexed data from the event.

***

### SimulationResponseStateDiff

> **SimulationResponseStateDiff** = `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:96](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L96)

Changes to the blockchain state.
Keyed by account address.

#### Index Signature

\[`address`: `` `0x${string}` ``\]: `object`

***

### SimulationResponseTransaction

> **SimulationResponseTransaction** = `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:112](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L112)

Response from the simulation API for a single transaction.

#### Properties

##### callTrace?

> `optional` **callTrace**: [`SimulationResponseCallTrace`](#simulationresponsecalltrace)

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:120](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L120)

Hierarchy of call data including nested calls and logs.

##### error?

> `optional` **error**: `string`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:114](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L114)

An error message indicating the transaction could not be simulated.

##### return

> **return**: `Hex`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:117](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L117)

Return value of the transaction, such as the balance if calling balanceOf.

##### stateDiff?

> `optional` **stateDiff**: `object`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:123](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L123)

Changes to the blockchain state.

###### post?

> `optional` **post**: [`SimulationResponseStateDiff`](#simulationresponsestatediff)

Updated blockchain state after the transaction.

###### pre?

> `optional` **pre**: [`SimulationResponseStateDiff`](#simulationresponsestatediff)

Initial blockchain state before the transaction.

## Functions

### simulateTransactions()

> **simulateTransactions**(`chainId`, `request`): `Promise`\<[`SimulationResponse`](#simulationresponse)\>

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts:159](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/utils/simulation-api.ts#L159)

Simulate transactions using the transaction simulation API.

#### Parameters

##### chainId

`` `0x${string}` ``

The chain ID to simulate transactions on.

##### request

[`SimulationRequest`](#simulationrequest)

The request to simulate transactions.

#### Returns

`Promise`\<[`SimulationResponse`](#simulationresponse)\>
