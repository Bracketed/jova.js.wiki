[Jova.js by Bracketed Softworks v1.5.0](../wiki/modules) / [types](../wiki/types) / MiddlewareController

# Class: MiddlewareController

The Middleware Controller, The base class for `Middleware` which is used in middleware files.

 MiddlewareController

## Constructors

### new MiddlewareController()

> **new MiddlewareController**(`application`, `container`, `logger`, `utilities`): [`MiddlewareController`](../wiki/types.Class.MiddlewareController)

#### Parameters

• **application**: `Express`

• **container**: [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\> & `Locals`

• **logger**: `Logger`

• **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Returns

[`MiddlewareController`](../wiki/types.Class.MiddlewareController)

#### Defined in

[registry/types/Middlewares/BaseMiddlewareType.ts:34](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Middlewares/BaseMiddlewareType.ts#L34)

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

[registry/types/Middlewares/BaseMiddlewareType.ts:61](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Middlewares/BaseMiddlewareType.ts#L61)

***

### setApplicationMiddlewareOptions()

> **setApplicationMiddlewareOptions**(): [`MiddlewareOptions`](../wiki/types.registry.MiddlewareOptions.Interface.MiddlewareOptions)

Set the details for this middleware.

#### Returns

[`MiddlewareOptions`](../wiki/types.registry.MiddlewareOptions.Interface.MiddlewareOptions)

#### Defined in

[registry/types/Middlewares/BaseMiddlewareType.ts:74](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Middlewares/BaseMiddlewareType.ts#L74)
