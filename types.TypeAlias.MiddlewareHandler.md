[Jova.js by Bracketed Softworks v1.5.0](../wiki/modules) / [types](../wiki/types) / MiddlewareHandler

# Type Alias: MiddlewareHandler()

> **MiddlewareHandler**: (`req`, `res`, `next`) => `ApplicationResponse` \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ApplicationResponse` \| `void`\> \| `void`

## Parameters

• **req**: `ApplicationRequest`

• **res**: `ApplicationResponse`

• **next**: `ApplicationNextFunction`

## Returns

`ApplicationResponse` \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ApplicationResponse` \| `void`\> \| `void`

## Defined in

[registry/types/Middlewares/MiddlewareHandlerType.ts:3](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Middlewares/MiddlewareHandlerType.ts#L3)
