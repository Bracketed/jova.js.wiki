[Jova.js by Bracketed Softworks v1.5.5](../wiki/modules) / [types/registry/Middlewares/AppMiddlewareType](../wiki/types.registry.Middlewares.AppMiddlewareType) / ApplicationMiddleware

# Class: ApplicationMiddleware

An Application Middleware.

 AppMiddleware

## Constructors

### new ApplicationMiddleware()

> **new ApplicationMiddleware**(): [`ApplicationMiddleware`](../wiki/types.registry.Middlewares.AppMiddlewareType.Class.ApplicationMiddleware)

#### Returns

[`ApplicationMiddleware`](../wiki/types.registry.Middlewares.AppMiddlewareType.Class.ApplicationMiddleware)

## Methods

### getApplicationMiddleware()

> **getApplicationMiddleware**(): `object`

Gets the Middleware's Details.

#### Returns

`object`

##### handler

> **handler**: [`MiddlewareHandler`](../wiki/types.registry.Middlewares.MiddlewareHandlerType.TypeAlias.MiddlewareHandler)

##### middleware

> **middleware**: `undefined` \| `string`

##### runsOnAllRoutes

> **runsOnAllRoutes**: `boolean`

#### Defined in

[types/registry/Middlewares/AppMiddlewareType.ts:62](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Middlewares/AppMiddlewareType.ts#L62)

***

### runOnAllRoutes()

> **runOnAllRoutes**(`active`): `this`

Determine if this middleware is a globally running middleware across your application, or local to any route that specifically uses it.

#### Parameters

• **active**: `boolean`

#### Returns

`this`

#### Default

```ts
false // Updates to true if setMiddlewareName is unset.
```

#### Example

```ts
this.runOnAllRoutes(false)
```

#### Defined in

[types/registry/Middlewares/AppMiddlewareType.ts:52](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Middlewares/AppMiddlewareType.ts#L52)

***

### setHandler()

> **setHandler**(`handler`): `this`

Set the callback function for your middleware.

#### Parameters

• **handler**: [`MiddlewareHandler`](../wiki/types.registry.Middlewares.MiddlewareHandlerType.TypeAlias.MiddlewareHandler)

#### Returns

`this`

#### Default

```ts
// Blank Handler
```

#### Example

```ts
this.setHandler(this.run)
```

#### Defined in

[types/registry/Middlewares/AppMiddlewareType.ts:39](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Middlewares/AppMiddlewareType.ts#L39)

***

### setMiddlewareName()

> **setMiddlewareName**(`name`): `this`

Set the name of your middleware, this is used to enable the middleware in certain routes.

#### Parameters

• **name**: `undefined` \| `string`

#### Returns

`this`

#### Default

```ts
undefined // If no name is set or is set to "", runsOnAllRoutes will default to true and make it a global middleware.
```

#### Example

```ts
this.setMiddlewareName('authorisationMiddleware')
```

#### Defined in

[types/registry/Middlewares/AppMiddlewareType.ts:25](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Middlewares/AppMiddlewareType.ts#L25)
