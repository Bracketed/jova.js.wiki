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

[registry/types/Middlewares/MiddlewareHandlerType.ts:3](https://github.com/Bracketed/jova.js/blob/31baaa9181d18ae3c661bcdecdf58764afecd051/src/registry/types/Middlewares/MiddlewareHandlerType.ts#L3)
