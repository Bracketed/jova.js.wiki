[Jova.js by Bracketed Softworks v1.5.0](../wiki/modules) / [types](../wiki/types) / ApplicationRegistry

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

[registry/Registry.ts:32](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/Registry.ts#L32)

## Methods

### flush()

> **flush**(): `void`

Clear all registries.

#### Returns

`void`

#### Defined in

[registry/Registry.ts:163](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/Registry.ts#L163)

***

### getEvents()

> **getEvents**(): `object`[]

Gets all the routes currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[registry/Registry.ts:123](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/Registry.ts#L123)

***

### getMiddlewares()

> **getMiddlewares**(): `object`[]

Gets all the middlewares currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[registry/Registry.ts:142](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/Registry.ts#L142)

***

### getRoutes()

> **getRoutes**(): `object`[]

Gets all the routes currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[registry/Registry.ts:101](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/Registry.ts#L101)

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

[registry/Registry.ts:67](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/Registry.ts#L67)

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

[registry/Registry.ts:88](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/Registry.ts#L88)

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

[registry/Registry.ts:49](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/Registry.ts#L49)
