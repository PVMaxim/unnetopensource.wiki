[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/venom/deployer

# api/venom/deployer

## Classes

### Deployer

Defined in: [src/api/venom/deployer.ts:45](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L45)

#### Constructors

##### Constructor

> **new Deployer**(`args`): [`Deployer`](#deployer)

Defined in: [src/api/venom/deployer.ts:54](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L54)

###### Parameters

###### args

###### accountsStorage

`SimpleAccountsStorage`

###### logger?

[`Logger`](../common.md#logger)

###### rpc

`ProviderRpcClient`

###### Returns

[`Deployer`](#deployer)

#### Properties

##### MIN\_BALANCE

> `readonly` `static` **MIN\_BALANCE**: `0.01` = `constants.DEPLOYER_MIN_BALANCE`

Defined in: [src/api/venom/deployer.ts:47](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L47)

#### Methods

##### buildDeploymentMessage()

> **buildDeploymentMessage**(`publicKey`, `postMsgData?`): `Promise`\<`UnsignedMessage`\>

Defined in: [src/api/venom/deployer.ts:83](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L83)

###### Parameters

###### publicKey

`string`

###### postMsgData?

`string`

###### Returns

`Promise`\<`UnsignedMessage`\>

##### deployWallet()

> **deployWallet**(`args`): `Promise`\<`Transaction`\>

Defined in: [src/api/venom/deployer.ts:107](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L107)

###### Parameters

###### args

###### message

`UnsignedMessage`

###### publicKey

`string`

###### signature

`string`

###### Returns

`Promise`\<`Transaction`\>

##### getWalletAddress()

> **getWalletAddress**(`publicKey`): `Promise`\<`string`\>

Defined in: [src/api/venom/deployer.ts:65](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L65)

###### Parameters

###### publicKey

`string`

###### Returns

`Promise`\<`string`\>

##### getWalletBalance()

> **getWalletBalance**(`address`): `Promise`\<`string`\>

Defined in: [src/api/venom/deployer.ts:77](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L77)

###### Parameters

###### address

`string`

###### Returns

`Promise`\<`string`\>

##### isWalletDeployed()

> **isWalletDeployed**(`address`): `Promise`\<`boolean`\>

Defined in: [src/api/venom/deployer.ts:71](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L71)

###### Parameters

###### address

`string`

###### Returns

`Promise`\<`boolean`\>

***

### DeploymentRequest

Defined in: [src/api/venom/deployer.ts:157](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L157)

#### Implements

- [`Request`](../common.md#request)

#### Properties

##### chunks

> `readonly` **chunks**: [`Ed25519RequestChunk`](../request-chunks.md#ed25519requestchunk)[]

Defined in: [src/api/venom/deployer.ts:158](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L158)

###### Implementation of

[`Request`](../common.md#request).[`chunks`](../common.md#chunks)

#### Methods

##### estimateFee()

> **estimateFee**(): `Promise`\<`string`\>

Defined in: [src/api/venom/deployer.ts:237](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L237)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`estimateFee`](../common.md#estimatefee)

##### send()

> **send**(): `Promise`\<`string`\>

Defined in: [src/api/venom/deployer.ts:241](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L241)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`send`](../common.md#send)

##### create()

> `static` **create**(`args`): `Promise`\<[`DeploymentRequest`](#deploymentrequest)\>

Defined in: [src/api/venom/deployer.ts:185](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/deployer.ts#L185)

###### Parameters

###### args

###### checkTransactions?

(`transactions`) => `Promise`\<`void`\>

###### chunkFactory

[`VenomRequestChunkFactory`](request.md#venomrequestchunkfactory)

###### deployer

[`Deployer`](#deployer)

###### fee?

`string`

###### publicKey

`string`

###### rpc

`ProviderRpcClient`

###### sendAfterDeployment?

\{ `bounce`: `boolean`; `dest`: `Address`; `flags`: `number`; `payload`: `string`; `value`: `string`; \}

###### sendAfterDeployment.bounce

`boolean`

###### sendAfterDeployment.dest

`Address`

###### sendAfterDeployment.flags

`number`

###### sendAfterDeployment.payload

`string`

###### sendAfterDeployment.value

`string`

###### Returns

`Promise`\<[`DeploymentRequest`](#deploymentrequest)\>
