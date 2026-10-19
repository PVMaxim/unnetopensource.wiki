[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/utils/components/utils

# plugins/carousel/utils/components/utils

## Functions

### areOptionsEqual()

> **areOptionsEqual**(`optionsA`, `optionsB`): `boolean`

Defined in: [src/plugins/carousel/utils/components/utils.ts:21](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/utils/components/utils.ts#L21)

#### Parameters

##### optionsA

`Record`\<`string`, `unknown`\>

##### optionsB

`Record`\<`string`, `unknown`\>

#### Returns

`boolean`

***

### arePluginsEqual()

> **arePluginsEqual**(`pluginsA`, `pluginsB`): `boolean`

Defined in: [src/plugins/carousel/utils/components/utils.ts:53](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/utils/components/utils.ts#L53)

#### Parameters

##### pluginsA

[`CreatePluginType`](../../embla/components/Plugins.md#createplugintype)\<[`LoosePluginType`](../../embla/components/Plugins.md#looseplugintype), \{ \}\>[]

##### pluginsB

[`CreatePluginType`](../../embla/components/Plugins.md#createplugintype)\<[`LoosePluginType`](../../embla/components/Plugins.md#looseplugintype), \{ \}\>[]

#### Returns

`boolean`

***

### canUseDOM()

> **canUseDOM**(): `boolean`

Defined in: [src/plugins/carousel/utils/components/utils.ts:13](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/utils/components/utils.ts#L13)

#### Returns

`boolean`

***

### isObject()

> **isObject**(`subject`): `subject is Record<string, unknown>`

Defined in: [src/plugins/carousel/utils/components/utils.ts:3](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/utils/components/utils.ts#L3)

#### Parameters

##### subject

`unknown`

#### Returns

`subject is Record<string, unknown>`

***

### isRecord()

> **isRecord**(`subject`): subject is Record\<string \| number, unknown\>

Defined in: [src/plugins/carousel/utils/components/utils.ts:7](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/utils/components/utils.ts#L7)

#### Parameters

##### subject

`unknown`

#### Returns

subject is Record\<string \| number, unknown\>

***

### sortAndMapPluginToOptions()

> **sortAndMapPluginToOptions**(`plugins`): `Partial`\<\{ `active`: `boolean`; `breakpoints`: \{\[`key`: `string`\]: `Omit`\<Partial\<\{ active: boolean; breakpoints: \{ \[key: string\]: Omit\<Partial\<...\>, "breakpoints"\>; \}; \}\>, `"breakpoints"`\>; \}; \}\>[]

Defined in: [src/plugins/carousel/utils/components/utils.ts:44](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/utils/components/utils.ts#L44)

#### Parameters

##### plugins

[`CreatePluginType`](../../embla/components/Plugins.md#createplugintype)\<[`LoosePluginType`](../../embla/components/Plugins.md#looseplugintype), \{ \}\>[]

#### Returns

`Partial`\<\{ `active`: `boolean`; `breakpoints`: \{\[`key`: `string`\]: `Omit`\<Partial\<\{ active: boolean; breakpoints: \{ \[key: string\]: Omit\<Partial\<...\>, "breakpoints"\>; \}; \}\>, `"breakpoints"`\>; \}; \}\>[]
