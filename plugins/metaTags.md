[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / plugins/metaTags

# plugins/metaTags

## Variables

### metaTagPlugin

> `const` **metaTagPlugin**: `object`

Defined in: [src/plugins/metaTags.ts:295](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L295)

#### Type Declaration

##### install()

> **install**: (`app`, `options`, `router`) => `void`

###### Parameters

###### app

`App`

###### options

`any`

###### router

`Router`

###### Returns

`void`

***

### RTL\_LOCALES

> `const` **RTL\_LOCALES**: `string`[]

Defined in: [src/plugins/metaTags.ts:4](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L4)

## Functions

### setCanonical()

> **setCanonical**(`to`): `void`

Defined in: [src/plugins/metaTags.ts:248](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L248)

#### Parameters

##### to

`null` = `...`

#### Returns

`void`

***

### setCurrentUrl()

> **setCurrentUrl**(`url`): `void`

Defined in: [src/plugins/metaTags.ts:160](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L160)

#### Parameters

##### url

`null` | `string`

#### Returns

`void`

***

### setDefaultSchema()

> **setDefaultSchema**(): `void`

Defined in: [src/plugins/metaTags.ts:196](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L196)

#### Returns

`void`

***

### setDescription()

> **setDescription**(`description`): `void`

Defined in: [src/plugins/metaTags.ts:154](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L154)

#### Parameters

##### description

`string`

#### Returns

`void`

***

### setFollow()

> **setFollow**(`follow`): `void`

Defined in: [src/plugins/metaTags.ts:146](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L146)

#### Parameters

##### follow

`boolean` = `true`

#### Returns

`void`

***

### setLocale()

> **setLocale**(`locale`): `void`

Defined in: [src/plugins/metaTags.ts:224](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L224)

#### Parameters

##### locale

`string`

#### Returns

`void`

***

### setLocaleAlternate()

> **setLocaleAlternate**(`locales`): `void`

Defined in: [src/plugins/metaTags.ts:230](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L230)

#### Parameters

##### locales

`string`[]

#### Returns

`void`

***

### setLocaleToUse()

> **setLocaleToUse**(`locale`): `void`

Defined in: [src/plugins/metaTags.ts:136](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L136)

#### Parameters

##### locale

`string`

#### Returns

`void`

***

### setMetaAttributes()

> **setMetaAttributes**(`to`, `from`): `void`

Defined in: [src/plugins/metaTags.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L29)

#### Parameters

##### to

`RouteLocationNormalizedGeneric`

##### from

`RouteLocationNormalizedGeneric`

#### Returns

`void`

***

### setPreconnect()

> **setPreconnect**(`urls`): `void`

Defined in: [src/plugins/metaTags.ts:265](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L265)

#### Parameters

##### urls

`string`[]

#### Returns

`void`

***

### setText()

> **setText**(`text`): `string`

Defined in: [src/plugins/metaTags.ts:279](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L279)

#### Parameters

##### text

`string`

#### Returns

`string`

***

### setTitle()

> **setTitle**(`title`): `void`

Defined in: [src/plugins/metaTags.ts:140](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L140)

#### Parameters

##### title

`string`

#### Returns

`void`

***

### setupMetaTagsHandler()

> **setupMetaTagsHandler**(`router`): `void`

Defined in: [src/plugins/metaTags.ts:287](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L287)

#### Parameters

##### router

`Router`

#### Returns

`void`

***

### updateOrCreateMetaTag()

> **updateOrCreateMetaTag**(`tagName`, `content`, `type`, `tagNameSelector`, `contentSelector`, `additionalAttributes`): `void`

Defined in: [src/plugins/metaTags.ts:169](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L169)

#### Parameters

##### tagName

`string`

##### content

`string`

##### type

`string` = `"meta"`

##### tagNameSelector

`string` = `"name"`

##### contentSelector

`string` = `"content"`

##### additionalAttributes

`object`[] = `...`

#### Returns

`void`

***

### updateOrCreateSchema()

> **updateOrCreateSchema**(`json`): `void`

Defined in: [src/plugins/metaTags.ts:209](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/metaTags.ts#L209)

#### Parameters

##### json

`null` | `Object`

#### Returns

`void`
