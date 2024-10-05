[Jova.js by Bracketed Softworks v1.5.5](../wiki/modules) / [types](../wiki/types) / ApplicationRegistry

# Class: ApplicationRegistry

The Registry class, this allows the Jova Server to register, use and manage its content.

 Registry

## Constructors

### new ApplicationRegistry()

> **new ApplicationRegistry**(`options`): [`ApplicationRegistry`](../wiki/types.Class.ApplicationRegistry)

Creates Registry a instance.

#### Parameters

• **options**

• **options.basePath?**: `string`

#### Returns

[`ApplicationRegistry`](../wiki/types.Class.ApplicationRegistry)

#### Defined in

[Registry.ts:27](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/Registry.ts#L27)

## Methods

### flush()

> **flush**(): `void`

Clear all registries.

#### Returns

`void`

#### Defined in

[Registry.ts:158](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/Registry.ts#L158)

***

### getEvents()

> **getEvents**(): `object`[]

Gets all the routes currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[Registry.ts:118](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/Registry.ts#L118)

***

### getMiddlewares()

> **getMiddlewares**(): `object`[]

Gets all the middlewares currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[Registry.ts:137](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/Registry.ts#L137)

***

### getRoutes()

> **getRoutes**(): `object`[]

Gets all the routes currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[Registry.ts:96](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/Registry.ts#L96)

***

### registerApplicationEvent()

> **registerApplicationEvent**(`configureEvent`): [`ApplicationListener`](../wiki/types.registry.Events.AppEventType.Class.ApplicationListener)

Register an app event to the registry, does not work if the Jova App has already been initialised, but will work if the app has not.

#### Parameters

• **configureEvent**

#### Returns

[`ApplicationListener`](../wiki/types.registry.Events.AppEventType.Class.ApplicationListener)

#### Example

```ts
return registry.registerApplicationEvent((event) =>
		event //
			.setEventType(ApplicationEvent.READY)
			.setHandler(this.run)
	);
```

#### Defined in

[Registry.ts:62](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/Registry.ts#L62)

***

### registerApplicationMiddleware()

> **registerApplicationMiddleware**(`configureMiddleware`): [`ApplicationMiddleware`](../wiki/types.registry.Middlewares.AppMiddlewareType.Class.ApplicationMiddleware)

Register an app middleware to the registry, does not work if the Jova App has already been initialised, but will work if the app has not.

#### Parameters

• **configureMiddleware**

#### Returns

[`ApplicationMiddleware`](../wiki/types.registry.Middlewares.AppMiddlewareType.Class.ApplicationMiddleware)

#### Example

```ts
return registry.registerApplicationMiddleware((middleware) =>
		middleware //
			.setMiddlewareName('middleware')
			.setHandler(this.run)
			.runOnAllRoutes(false)
	);
```

#### Defined in

[Registry.ts:83](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/Registry.ts#L83)

***

### registerApplicationRoutes()

> **registerApplicationRoutes**(`configureRoute`): [`ApplicationRoute`](../wiki/types.registry.Routes.AppRouteType.Class.ApplicationRoute)

Register an app route to the registry, does not work if the Jova App has already been initialised, but will work if the app has not.

#### Parameters

• **configureRoute**

#### Returns

[`ApplicationRoute`](../wiki/types.registry.Routes.AppRouteType.Class.ApplicationRoute)

#### Example

```ts
return registry.registerApplicationRoutes((route) =>
		route //
			.setRouteName('')
			.setMethod(Methods.GET)
			.setHandler(this.run)
	);
```

#### Defined in

[Registry.ts:44](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/Registry.ts#L44)
