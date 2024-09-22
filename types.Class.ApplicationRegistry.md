[Jova.js by Bracketed Softworks v1.0.2](../wiki/modules) / [types](../wiki/types) / ApplicationRegistry

# Class: ApplicationRegistry

The Registry class, this allows the Jova Server to register, use and manage its content.

 Registry

## Constructors

### new ApplicationRegistry()

> **new ApplicationRegistry**(`options`): [`ApplicationRegistry`](../wiki/types.Class.ApplicationRegistry)

Creates Registry a instance.

#### Parameters

• **options**: `RegistryOptions`

#### Returns

[`ApplicationRegistry`](../wiki/types.Class.ApplicationRegistry)

#### Defined in

[registry/Registry.ts:33](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/Registry.ts#L33)

## Methods

### flush()

> **flush**(): `void`

Clear all registries.

#### Returns

`void`

#### Defined in

[registry/Registry.ts:166](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/Registry.ts#L166)

***

### getEvents()

> **getEvents**(): `object`[]

Gets all the routes currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[registry/Registry.ts:126](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/Registry.ts#L126)

***

### getMiddlewares()

> **getMiddlewares**(): `object`[]

Gets all the middlewares currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[registry/Registry.ts:145](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/Registry.ts#L145)

***

### getRoutes()

> **getRoutes**(): `object`[]

Gets all the routes currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[registry/Registry.ts:102](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/Registry.ts#L102)

***

### registerApplicationEvent()

> **registerApplicationEvent**(`configureEvent`): [`ApplicationListener`](../wiki/types.Class.ApplicationListener)

Register an app event to the registry, does not work if the Jova App has already been initialised, but will work if the app has not.

#### Parameters

• **configureEvent**

#### Returns

[`ApplicationListener`](../wiki/types.Class.ApplicationListener)

#### Example

```ts
return registry.registerApplicationEvent((event) =>
		event //
			.setEventType(ApplicationEvent.READY)
			.setHandler(this.run)
	);
```

#### Defined in

[registry/Registry.ts:68](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/Registry.ts#L68)

***

### registerApplicationMiddleware()

> **registerApplicationMiddleware**(`configureMiddleware`): [`ApplicationMiddleware`](../wiki/types.Class.ApplicationMiddleware)

Register an app middleware to the registry, does not work if the Jova App has already been initialised, but will work if the app has not.

#### Parameters

• **configureMiddleware**

#### Returns

[`ApplicationMiddleware`](../wiki/types.Class.ApplicationMiddleware)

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

[registry/Registry.ts:89](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/Registry.ts#L89)

***

### registerApplicationRoutes()

> **registerApplicationRoutes**(`configureRoute`): [`ApplicationRoute`](../wiki/types.Class.ApplicationRoute)

Register an app route to the registry, does not work if the Jova App has already been initialised, but will work if the app has not.

#### Parameters

• **configureRoute**

#### Returns

[`ApplicationRoute`](../wiki/types.Class.ApplicationRoute)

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

[registry/Registry.ts:50](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/Registry.ts#L50)
