[Jova.js by Bracketed Softworks v1.0.2](../wiki/modules) / [types](../wiki/types) / MiddlewareHandler

# Type Alias: MiddlewareHandler()

> **MiddlewareHandler**: (`req`, `res`, `next`) => `ApplicationResponse` \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ApplicationResponse` \| `void`\> \| `void`

## Parameters

• **req**: `ApplicationRequest`

• **res**: `ApplicationResponse`

• **next**: `ApplicationNextFunction`

## Returns

`ApplicationResponse` \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ApplicationResponse` \| `void`\> \| `void`

## Defined in

[registry/types/Middlewares/MiddlewareHandlerType.ts:3](https://github.com/Bracketed/jova.js/blob/eb02d8d647d84b11316f73b925b7156c0e5191f0/src/registry/types/Middlewares/MiddlewareHandlerType.ts#L3)
