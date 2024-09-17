[Jova.js by Bracketed Softworks v1.0.0](../wiki/modules) / [types](../wiki/types) / ApplicationRegistry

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

[registry/Registry.ts:34](https://github.com/Bracketed/jova.js/blob/26b517ea4e93cd0b576731a9907b32083001442b/src/registry/Registry.ts#L34)

## Methods

### flush()

> **flush**(): `void`

Clear all registries.

#### Returns

`void`

#### Defined in

[registry/Registry.ts:174](https://github.com/Bracketed/jova.js/blob/26b517ea4e93cd0b576731a9907b32083001442b/src/registry/Registry.ts#L174)

***

### getEvents()

> **getEvents**(): `object`[]

Gets all the routes currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[registry/Registry.ts:132](https://github.com/Bracketed/jova.js/blob/26b517ea4e93cd0b576731a9907b32083001442b/src/registry/Registry.ts#L132)

***

### getMiddlewares()

> **getMiddlewares**(): `object`[]

Gets all the middlewares currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[registry/Registry.ts:152](https://github.com/Bracketed/jova.js/blob/26b517ea4e93cd0b576731a9907b32083001442b/src/registry/Registry.ts#L152)

***

### getRoutes()

> **getRoutes**(): `object`[]

Gets all the routes currently attached to the registry.

#### Returns

`object`[]

#### Defined in

[registry/Registry.ts:107](https://github.com/Bracketed/jova.js/blob/26b517ea4e93cd0b576731a9907b32083001442b/src/registry/Registry.ts#L107)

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

[registry/Registry.ts:71](https://github.com/Bracketed/jova.js/blob/26b517ea4e93cd0b576731a9907b32083001442b/src/registry/Registry.ts#L71)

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

[registry/Registry.ts:93](https://github.com/Bracketed/jova.js/blob/26b517ea4e93cd0b576731a9907b32083001442b/src/registry/Registry.ts#L93)

***

### registerApplicationRoute()

> **registerApplicationRoute**(`configureRoute`): [`ApplicationRoute`](../wiki/types.Class.ApplicationRoute)

Register an app route to the registry, does not work if the Jova App has already been initialised, but will work if the app has not.

#### Parameters

• **configureRoute**

#### Returns

[`ApplicationRoute`](../wiki/types.Class.ApplicationRoute)

#### Example

```ts
return registry.registerApplicationRoute((route) =>
		route //
			.setRouteName('')
			.setMethod(Methods.GET)
			.setHandler(this.run)
	);
```

#### Defined in

[registry/Registry.ts:52](https://github.com/Bracketed/jova.js/blob/26b517ea4e93cd0b576731a9907b32083001442b/src/registry/Registry.ts#L52)
