[Jova.js by Bracketed Softworks v1.5.5](../wiki/modules) / [types/registry/Middlewares/MiddlewareHandlerType](../wiki/types.registry.Middlewares.MiddlewareHandlerType) / MiddlewareHandler

# Type Alias: MiddlewareHandler()

> **MiddlewareHandler**: (`req`, `res`, `next`) => `ApplicationResponse` \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ApplicationResponse` \| `void`\> \| `void`

## Parameters

• **req**: `ApplicationRequest`

• **res**: `ApplicationResponse`

• **next**: `ApplicationNextFunction`

## Returns

`ApplicationResponse` \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ApplicationResponse` \| `void`\> \| `void`

## Defined in

[types/registry/Middlewares/MiddlewareHandlerType.ts:3](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Middlewares/MiddlewareHandlerType.ts#L3)
