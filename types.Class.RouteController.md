[Jova.js by Bracketed Softworks v1.0.2](../wiki/modules) / [types](../wiki/types) / RouteController

# Class: RouteController

## Constructors

### new RouteController()

> **new RouteController**(`application`, `logger`, `utilities`): [`RouteController`](../wiki/types.Class.RouteController)

#### Parameters

• **application**: `Express`

• **logger**: `Logger`

• **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Returns

[`RouteController`](../wiki/types.Class.RouteController)

#### Defined in

[registry/types/Routes/BaseRouteType.ts:17](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Routes/BaseRouteType.ts#L17)

## Properties

### application

> `readonly` **application**: `Express`

#### Defined in

[registry/types/Routes/BaseRouteType.ts:13](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Routes/BaseRouteType.ts#L13)

***

### logger

> `readonly` **logger**: `Logger`

#### Defined in

[registry/types/Routes/BaseRouteType.ts:14](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Routes/BaseRouteType.ts#L14)

***

### utilities

> `readonly` **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Defined in

[registry/types/Routes/BaseRouteType.ts:15](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Routes/BaseRouteType.ts#L15)

## Methods

### registerApplicationRoutes()

> **registerApplicationRoutes**(`_registry`): [`ApplicationRoute`](../wiki/types.Class.ApplicationRoute)

#### Parameters

• **\_registry**: [`ApplicationRegistry`](../wiki/types.Class.ApplicationRegistry)

#### Returns

[`ApplicationRoute`](../wiki/types.Class.ApplicationRoute)

#### Defined in

[registry/types/Routes/BaseRouteType.ts:34](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Routes/BaseRouteType.ts#L34)

***

### run()

> **run**(`_request`, `response`): `void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>\>

#### Parameters

• **\_request**: `Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>

• **response**: `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>

#### Returns

`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>\>

#### Defined in

[registry/types/Routes/BaseRouteType.ts:25](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Routes/BaseRouteType.ts#L25)
