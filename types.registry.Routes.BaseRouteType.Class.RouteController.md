[Jova.js by Bracketed Softworks v1.5.5](../wiki/modules) / [types/registry/Routes/BaseRouteType](../wiki/types.registry.Routes.BaseRouteType) / RouteController

# Class: RouteController

The Route Controller, The base class for `Route` which is used in routing files.

 RouteController

## Constructors

### new RouteController()

> **new RouteController**(`application`, `container`, `logger`, `utilities`): [`RouteController`](../wiki/types.registry.Routes.BaseRouteType.Class.RouteController)

#### Parameters

• **application**: `Express`

• **container**: [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\> & `Locals`

• **logger**: `Logger`

• **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Returns

[`RouteController`](../wiki/types.registry.Routes.BaseRouteType.Class.RouteController)

#### Defined in

[types/registry/Routes/BaseRouteType.ts:35](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Routes/BaseRouteType.ts#L35)

## Methods

### registerApplicationRoutes()

> **registerApplicationRoutes**(`_registry`): [`ApplicationRoute`](../wiki/types.registry.Routes.AppRouteType.Class.ApplicationRoute)

The register function for this route, configure your route in this.

There are __NO DEFAULTS__ for this function, if nothing is set, the register function when the Jova server is started will fail.

#### Parameters

• **\_registry**: [`ApplicationRegistry`](../wiki/types.Class.ApplicationRegistry)

#### Returns

[`ApplicationRoute`](../wiki/types.registry.Routes.AppRouteType.Class.ApplicationRoute)

#### Defined in

[types/registry/Routes/BaseRouteType.ts:80](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Routes/BaseRouteType.ts#L80)

***

### run()

> **run**(`_request`, `response`): `void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>\>

The run function for this route, this function cannot be redefined to use another name, but only the content within the function.

Placeholder run function if nothing is defined:

#### Parameters

• **\_request**: `Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>

• **response**: `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>

#### Returns

`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void` \| `Response`\<`any`, [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\>\>\>

#### Example

```ts
return response
		.status(HttpStatus.NotImplemented)
		.json({ message: 'Route handler not implemented, server is unable to handle request.' });

@public
```

#### Defined in

[types/registry/Routes/BaseRouteType.ts:63](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Routes/BaseRouteType.ts#L63)
