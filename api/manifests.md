[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/manifests

# api/manifests

## Variables

### BlockchainManifestSchema

> `const` **BlockchainManifestSchema**: `ZodIntersection`\<`ZodObject`\<\{ `blockExplorer`: `ZodObject`\<\{ `transaction`: `ZodString`; \}, `"strip"`, `ZodTypeAny`, \{ `transaction`: `string`; \}, \{ `transaction`: `string`; \}\>; `name`: `ZodString`; `nativeToken`: `ZodObject`\<\{ `icon`: `ZodOptional`\<`ZodString`\>; `name`: `ZodString`; `symbol`: `ZodString`; `ticker`: `ZodOptional`\<`ZodString`\>; \}, `"strip"`, `ZodTypeAny`, \{ `icon?`: `string`; `name`: `string`; `symbol`: `string`; `ticker?`: `string`; \}, \{ `icon?`: `string`; `name`: `string`; `symbol`: `string`; `ticker?`: `string`; \}\>; `priceProvider`: `ZodObject`\<\{ `blockchain`: `ZodString`; `type`: `ZodString`; `url`: `ZodString`; \}, `"strip"`, `ZodTypeAny`, \{ `blockchain`: `string`; `type`: `string`; `url`: `string`; \}, \{ `blockchain`: `string`; `type`: `string`; `url`: `string`; \}\>; `tokens`: `ZodOptional`\<`ZodObject`\<\{ `all`: `ZodOptional`\<`ZodUnion`\<\[`ZodString`, `ZodArray`\<`ZodObject`\<..., ..., ..., ..., ...\>, `"many"`\>\]\>\>; `mandatory`: `ZodOptional`\<`ZodUnion`\<\[`ZodArray`\<`ZodString`, `"many"`\>, `ZodArray`\<`ZodObject`\<..., ..., ..., ..., ...\>, `"many"`\>\]\>\>; \}, `"strip"`, `ZodTypeAny`, \{ `all?`: `string` \| `object`[]; `mandatory?`: `string`[] \| `object`[]; \}, \{ `all?`: `string` \| `object`[]; `mandatory?`: `string`[] \| `object`[]; \}\>\>; `version`: `ZodNumber`; \}, `"strip"`, `ZodTypeAny`, \{ `blockExplorer`: \{ `transaction`: `string`; \}; `name`: `string`; `nativeToken`: \{ `icon?`: `string`; `name`: `string`; `symbol`: `string`; `ticker?`: `string`; \}; `priceProvider`: \{ `blockchain`: `string`; `type`: `string`; `url`: `string`; \}; `tokens?`: \{ `all?`: `string` \| `object`[]; `mandatory?`: `string`[] \| `object`[]; \}; `version`: `number`; \}, \{ `blockExplorer`: \{ `transaction`: `string`; \}; `name`: `string`; `nativeToken`: \{ `icon?`: `string`; `name`: `string`; `symbol`: `string`; `ticker?`: `string`; \}; `priceProvider`: \{ `blockchain`: `string`; `type`: `string`; `url`: `string`; \}; `tokens?`: \{ `all?`: `string` \| `object`[]; `mandatory?`: `string`[] \| `object`[]; \}; `version`: `number`; \}\>, `ZodDiscriminatedUnion`\<`"type"`, \[`ZodObject`\<\{ `apiBaseUrl`: `ZodString`; `network`: `ZodString`; `type`: `ZodLiteral`\<`"bitcoin"`\>; \}, `"strip"`, `ZodTypeAny`, \{ `apiBaseUrl`: `string`; `network`: `string`; `type`: `"bitcoin"`; \}, \{ `apiBaseUrl`: `string`; `network`: `string`; `type`: `"bitcoin"`; \}\>, `ZodObject`\<\{ `chainId`: `ZodNumber`; `multicallAddress`: `ZodOptional`\<`ZodString`\>; `rpcUrl`: `ZodString`; `scannerApiUrl`: `ZodUnion`\<\[`ZodString`, `ZodObject`\<\{ `baseUrl`: `ZodString`; `chain`: `ZodString`; `type`: `ZodLiteral`\<`"tatum"`\>; \}, `"strip"`, `ZodTypeAny`, \{ `baseUrl`: `string`; `chain`: `string`; `type`: `"tatum"`; \}, \{ `baseUrl`: `string`; `chain`: `string`; `type`: `"tatum"`; \}\>\]\>; `type`: `ZodLiteral`\<`"evm"`\>; \}, `"strip"`, `ZodTypeAny`, \{ `chainId`: `number`; `multicallAddress?`: `string`; `rpcUrl`: `string`; `scannerApiUrl`: `string` \| \{ `baseUrl`: `string`; `chain`: `string`; `type`: `"tatum"`; \}; `type`: `"evm"`; \}, \{ `chainId`: `number`; `multicallAddress?`: `string`; `rpcUrl`: `string`; `scannerApiUrl`: `string` \| \{ `baseUrl`: `string`; `chain`: `string`; `type`: `"tatum"`; \}; `type`: `"evm"`; \}\>, `ZodObject`\<\{ `rpcUrl`: `ZodString`; `rpcWsUrl`: `ZodOptional`\<`ZodString`\>; `scannerApiUrl`: `ZodOptional`\<`ZodString`\>; `type`: `ZodLiteral`\<`"solana"`\>; \}, `"strip"`, `ZodTypeAny`, \{ `rpcUrl`: `string`; `rpcWsUrl?`: `string`; `scannerApiUrl?`: `string`; `type`: `"solana"`; \}, \{ `rpcUrl`: `string`; `rpcWsUrl?`: `string`; `scannerApiUrl?`: `string`; `type`: `"solana"`; \}\>\]\>\>

Defined in: [src/api/manifests.ts:101](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manifests.ts#L101)

***

### TokenManifestSchema

> `const` **TokenManifestSchema**: `ZodObject`\<\{ `tokens`: `ZodArray`\<`ZodObject`\<\{ `address`: `ZodString`; `decimals`: `ZodOptional`\<`ZodNumber`\>; `icon`: `ZodOptional`\<`ZodString`\>; `name`: `ZodOptional`\<`ZodString`\>; `symbol`: `ZodOptional`\<`ZodString`\>; `ticker`: `ZodOptional`\<`ZodString`\>; \}, `"strip"`, `ZodTypeAny`, \{ `address`: `string`; `decimals?`: `number`; `icon?`: `string`; `name?`: `string`; `symbol?`: `string`; `ticker?`: `string`; \}, \{ `address`: `string`; `decimals?`: `number`; `icon?`: `string`; `name?`: `string`; `symbol?`: `string`; `ticker?`: `string`; \}\>, `"many"`\>; `version`: `ZodNumber`; \}, `"strip"`, `ZodTypeAny`, \{ `tokens`: `object`[]; `version`: `number`; \}, \{ `tokens`: `object`[]; `version`: `number`; \}\>

Defined in: [src/api/manifests.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manifests.ts#L14)

***

### TokenSchema

> `const` **TokenSchema**: `ZodObject`\<\{ `address`: `ZodString`; `decimals`: `ZodOptional`\<`ZodNumber`\>; `icon`: `ZodOptional`\<`ZodString`\>; `name`: `ZodOptional`\<`ZodString`\>; `symbol`: `ZodOptional`\<`ZodString`\>; `ticker`: `ZodOptional`\<`ZodString`\>; \}, `"strip"`, `ZodTypeAny`, \{ `address`: `string`; `decimals?`: `number`; `icon?`: `string`; `name?`: `string`; `symbol?`: `string`; `ticker?`: `string`; \}, \{ `address`: `string`; `decimals?`: `number`; `icon?`: `string`; `name?`: `string`; `symbol?`: `string`; `ticker?`: `string`; \}\>

Defined in: [src/api/manifests.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manifests.ts#L5)
