[Jova.js by Bracketed Softworks v1.5.5](../wiki/modules) / [types/registry/Middlewares/BaseMiddlewareType](../wiki/types.registry.Middlewares.BaseMiddlewareType) / MiddlewareController

# Class: MiddlewareController

The Middleware Controller, The base class for `Middleware` which is used in middleware files.

 MiddlewareController

## Constructors

### new MiddlewareController()

> **new MiddlewareController**(`application`, `container`, `logger`, `utilities`): [`MiddlewareController`](../wiki/types.registry.Middlewares.BaseMiddlewareType.Class.MiddlewareController)

#### Parameters

• **application**: `Express`

• **container**: [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\> & `Locals`

• **logger**: `Logger`

• **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Returns

[`MiddlewareController`](../wiki/types.registry.Middlewares.BaseMiddlewareType.Class.MiddlewareController)

#### Defined in

[types/registry/Middlewares/BaseMiddlewareType.ts:29](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Middlewares/BaseMiddlewareType.ts#L29)

## Methods

### run()

> **run**(`_request`, `_response`, `next`): `void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>\>

The run function for this middleware, this function cannot be redefined to use another name, but only the content within the function.

Placeholder run function if nothing is defined:

#### Parameters

• **\_request**: `Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>

• **\_response**: `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>

• **next**: `NextFunction`

#### Returns

`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>\>

#### Example

```ts
return next();

@public
```

#### Defined in

[types/registry/Middlewares/BaseMiddlewareType.ts:56](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Middlewares/BaseMiddlewareType.ts#L56)

***

### setApplicationMiddlewareOptions()

> **setApplicationMiddlewareOptions**(): [`MiddlewareOptions`](../wiki/types.registry.Middlewares.MiddlewareOptions.Interface.MiddlewareOptions)

Set the details for this middleware.

#### Returns

[`MiddlewareOptions`](../wiki/types.registry.Middlewares.MiddlewareOptions.Interface.MiddlewareOptions)

#### Defined in

[types/registry/Middlewares/BaseMiddlewareType.ts:69](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Middlewares/BaseMiddlewareType.ts#L69)
