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

[registry/types/Middlewares/MiddlewareHandlerType.ts:3](https://github.com/Bracketed/jova.js/blob/0c2666a6f1f448bbd70816de9ef29b9c5bc32b5e/src/registry/types/Middlewares/MiddlewareHandlerType.ts#L3)
