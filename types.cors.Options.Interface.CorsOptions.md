[Jova.js by Bracketed Softworks v1.5.5](../wiki/modules) / [types/cors/Options](../wiki/types.cors.Options) / CorsOptions

# Interface: CorsOptions

## Properties

### allowedHeaders?

> `optional` **allowedHeaders**: `string` \| `string`[]

#### Defined in

[types/cors/Options.ts:13](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/cors/Options.ts#L13)

***

### credentials?

> `optional` **credentials**: `boolean`

#### Defined in

[types/cors/Options.ts:15](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/cors/Options.ts#L15)

***

### exposedHeaders?

> `optional` **exposedHeaders**: `string` \| `string`[]

#### Defined in

[types/cors/Options.ts:14](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/cors/Options.ts#L14)

***

### maxAge?

> `optional` **maxAge**: `number`

#### Defined in

[types/cors/Options.ts:16](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/cors/Options.ts#L16)

***

### methods?

> `optional` **methods**: `string` \| `string`[]

#### Default

```ts
'GET,HEAD,PUT,PATCH,POST,DELETE'
```

#### Defined in

[types/cors/Options.ts:12](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/cors/Options.ts#L12)

***

### optionsSuccessStatus?

> `optional` **optionsSuccessStatus**: `number`

#### Default

```ts
204
```

#### Defined in

[types/cors/Options.ts:24](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/cors/Options.ts#L24)

***

### origin?

> `optional` **origin**: [`StaticOrigin`](../wiki/types.cors.StaticOrigin.TypeAlias.StaticOrigin) \| [`CustomOrigin`](../wiki/types.cors.CustomOrigin.TypeAlias.CustomOrigin)

#### Default

```ts
'*''
```

#### Defined in

[types/cors/Options.ts:8](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/cors/Options.ts#L8)

***

### preflightContinue?

> `optional` **preflightContinue**: `boolean`

#### Default

```ts
false
```

#### Defined in

[types/cors/Options.ts:20](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/cors/Options.ts#L20)
