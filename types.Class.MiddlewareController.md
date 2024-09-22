[Jova.js by Bracketed Softworks v1.0.2](../wiki/modules) / [types](../wiki/types) / MiddlewareController

# Class: MiddlewareController

## Constructors

### new MiddlewareController()

> **new MiddlewareController**(`application`, `logger`, `utilities`): [`MiddlewareController`](../wiki/types.Class.MiddlewareController)

#### Parameters

• **application**: `Express`

• **logger**: `Logger`

• **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Returns

[`MiddlewareController`](../wiki/types.Class.MiddlewareController)

#### Defined in

[registry/types/Middlewares/BaseMiddlewareType.ts:17](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Middlewares/BaseMiddlewareType.ts#L17)

## Properties

### application

> `readonly` **application**: `Express`

#### Defined in

[registry/types/Middlewares/BaseMiddlewareType.ts:13](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Middlewares/BaseMiddlewareType.ts#L13)

***

### logger

> `readonly` **logger**: `Logger`

#### Defined in

[registry/types/Middlewares/BaseMiddlewareType.ts:14](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Middlewares/BaseMiddlewareType.ts#L14)

***

### utilities

> `readonly` **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Defined in

[registry/types/Middlewares/BaseMiddlewareType.ts:15](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Middlewares/BaseMiddlewareType.ts#L15)

## Methods

### registerApplicationMiddleware()

> **registerApplicationMiddleware**(`_registry`): [`ApplicationMiddleware`](../wiki/types.Class.ApplicationMiddleware)

#### Parameters

• **\_registry**: [`ApplicationRegistry`](../wiki/types.Class.ApplicationRegistry)

#### Returns

[`ApplicationMiddleware`](../wiki/types.Class.ApplicationMiddleware)

#### Defined in

[registry/types/Middlewares/BaseMiddlewareType.ts:31](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Middlewares/BaseMiddlewareType.ts#L31)

***

### run()

> **run**(`_request`, `_response`, `next`): `void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>\>

#### Parameters

• **\_request**: `Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>

• **\_response**: `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>

• **next**: `NextFunction`

#### Returns

`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>\>

#### Defined in

[registry/types/Middlewares/BaseMiddlewareType.ts:23](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Middlewares/BaseMiddlewareType.ts#L23)
