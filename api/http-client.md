[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/http-client

# api/http-client

## Classes

### HttpClient

Defined in: [src/api/http-client.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/http-client.ts#L11)

#### Constructors

##### Constructor

> **new HttpClient**(`args`): [`HttpClient`](#httpclient)

Defined in: [src/api/http-client.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/http-client.ts#L16)

###### Parameters

###### args

###### baseUrl

`string` \| `URL`

###### timeout?

`number`

###### Returns

[`HttpClient`](#httpclient)

#### Properties

##### baseUrl

> `readonly` **baseUrl**: `URL`

Defined in: [src/api/http-client.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/http-client.ts#L13)

#### Methods

##### fetch()

> **fetch**(`args`): `Promise`\<`Response`\>

Defined in: [src/api/http-client.ts:68](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/http-client.ts#L68)

###### Parameters

###### args

###### body?

`string`

###### headers?

`Record`\<`string`, `string`\>

###### method?

`string`

###### url

`string`

###### validateStatus?

(`status`) => `boolean`

###### Returns

`Promise`\<`Response`\>

##### getTyped()

> **getTyped**\<`SchemaType`\>(`args`): `Promise`\<`TypeOf`\<`SchemaType`\>\>

Defined in: [src/api/http-client.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/http-client.ts#L24)

###### Type Parameters

###### SchemaType

`SchemaType` *extends* `ZodType`\<`any`, `ZodTypeDef`, `any`\>

###### Parameters

###### args

###### headers?

`Record`\<`string`, `string`\>

###### params?

`Record`\<`string`, `string`\>

###### schema

`SchemaType`

###### url?

`string`

###### Returns

`Promise`\<`TypeOf`\<`SchemaType`\>\>

##### postTyped()

> **postTyped**\<`SchemaType`\>(`args`): `Promise`\<`TypeOf`\<`SchemaType`\>\>

Defined in: [src/api/http-client.ts:44](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/http-client.ts#L44)

###### Type Parameters

###### SchemaType

`SchemaType` *extends* `ZodType`\<`any`, `ZodTypeDef`, `any`\>

###### Parameters

###### args

###### body

`any`

###### headers?

`Record`\<`string`, `string`\>

###### params?

`Record`\<`string`, `string`\>

###### schema

`SchemaType`

###### url?

`string`

###### Returns

`Promise`\<`TypeOf`\<`SchemaType`\>\>

##### parseTypedResponse()

> `static` **parseTypedResponse**\<`SchemaType`\>(`args`): `Promise`\<`TypeOf`\<`SchemaType`\>\>

Defined in: [src/api/http-client.ts:117](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/http-client.ts#L117)

###### Type Parameters

###### SchemaType

`SchemaType` *extends* `ZodType`\<`any`, `ZodTypeDef`, `any`\>

###### Parameters

###### args

###### response

`Response`

###### schema

`SchemaType`

###### Returns

`Promise`\<`TypeOf`\<`SchemaType`\>\>
