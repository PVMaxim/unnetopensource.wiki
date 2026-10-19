[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / api/walletConnect/evm/metamask-transaction-controller/errors

# api/walletConnect/evm/metamask-transaction-controller/errors

## Classes

### FirstTimeInteractionError

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L15)

#### Extends

- `Error`

#### Constructors

##### Constructor

> **new FirstTimeInteractionError**(`message?`, `code?`): [`FirstTimeInteractionError`](#firsttimeinteractionerror)

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L18)

###### Parameters

###### message?

`string`

###### code?

`string` | `number`

###### Returns

[`FirstTimeInteractionError`](#firsttimeinteractionerror)

###### Overrides

`Error.constructor`

#### Properties

##### code?

> `optional` **code**: `string` \| `number`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L16)

***

### SimulationChainNotSupportedError

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L25)

#### Extends

- [`SimulationError`](#simulationerror)

#### Constructors

##### Constructor

> **new SimulationChainNotSupportedError**(`chainId`): [`SimulationChainNotSupportedError`](#simulationchainnotsupportederror)

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L26)

###### Parameters

###### chainId

`` `0x${string}` ``

###### Returns

[`SimulationChainNotSupportedError`](#simulationchainnotsupportederror)

###### Overrides

[`SimulationError`](#simulationerror).[`constructor`](#constructor-2)

#### Properties

##### code?

> `optional` **code**: `string` \| `number`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L6)

###### Inherited from

[`SimulationError`](#simulationerror).[`code`](#code-2)

***

### SimulationError

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L5)

#### Extends

- `Error`

#### Extended by

- [`SimulationChainNotSupportedError`](#simulationchainnotsupportederror)
- [`SimulationInvalidResponseError`](#simulationinvalidresponseerror)
- [`SimulationRevertedError`](#simulationrevertederror)

#### Constructors

##### Constructor

> **new SimulationError**(`message?`, `code?`): [`SimulationError`](#simulationerror)

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L8)

###### Parameters

###### message?

`string`

###### code?

`string` | `number`

###### Returns

[`SimulationError`](#simulationerror)

###### Overrides

`Error.constructor`

#### Properties

##### code?

> `optional` **code**: `string` \| `number`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L6)

***

### SimulationInvalidResponseError

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L34)

#### Extends

- [`SimulationError`](#simulationerror)

#### Constructors

##### Constructor

> **new SimulationInvalidResponseError**(): [`SimulationInvalidResponseError`](#simulationinvalidresponseerror)

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:35](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L35)

###### Returns

[`SimulationInvalidResponseError`](#simulationinvalidresponseerror)

###### Overrides

[`SimulationError`](#simulationerror).[`constructor`](#constructor-2)

#### Properties

##### code?

> `optional` **code**: `string` \| `number`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L6)

###### Inherited from

[`SimulationError`](#simulationerror).[`code`](#code-2)

***

### SimulationRevertedError

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:43](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L43)

#### Extends

- [`SimulationError`](#simulationerror)

#### Constructors

##### Constructor

> **new SimulationRevertedError**(): [`SimulationRevertedError`](#simulationrevertederror)

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:44](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L44)

###### Returns

[`SimulationRevertedError`](#simulationrevertederror)

###### Overrides

[`SimulationError`](#simulationerror).[`constructor`](#constructor-2)

#### Properties

##### code?

> `optional` **code**: `string` \| `number`

Defined in: [src/api/walletConnect/evm/metamask-transaction-controller/errors.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/metamask-transaction-controller/errors.ts#L6)

###### Inherited from

[`SimulationError`](#simulationerror).[`code`](#code-2)
