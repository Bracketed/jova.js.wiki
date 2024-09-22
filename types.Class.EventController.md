[Jova.js by Bracketed Softworks v1.0.2](../wiki/modules) / [types](../wiki/types) / EventController

# Class: EventController

## Constructors

### new EventController()

> **new EventController**(`application`, `logger`, `utilities`): [`EventController`](../wiki/types.Class.EventController)

#### Parameters

• **application**: `Express`

• **logger**: `Logger`

• **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Returns

[`EventController`](../wiki/types.Class.EventController)

#### Defined in

[registry/types/Events/BaseEventType.ts:11](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Events/BaseEventType.ts#L11)

## Properties

### application

> `readonly` **application**: `Express`

#### Defined in

[registry/types/Events/BaseEventType.ts:7](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Events/BaseEventType.ts#L7)

***

### logger

> `readonly` **logger**: `Logger`

#### Defined in

[registry/types/Events/BaseEventType.ts:8](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Events/BaseEventType.ts#L8)

***

### utilities

> `readonly` **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Defined in

[registry/types/Events/BaseEventType.ts:9](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Events/BaseEventType.ts#L9)

## Methods

### registerApplicationEvent()

> **registerApplicationEvent**(`_registry`): [`ApplicationListener`](../wiki/types.Class.ApplicationListener)

#### Parameters

• **\_registry**: [`ApplicationRegistry`](../wiki/types.Class.ApplicationRegistry)

#### Returns

[`ApplicationListener`](../wiki/types.Class.ApplicationListener)

#### Defined in

[registry/types/Events/BaseEventType.ts:21](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Events/BaseEventType.ts#L21)

***

### run()

> **run**(...`_args`): `any`

#### Parameters

• ...**\_args**: `any`[]

#### Returns

`any`

#### Defined in

[registry/types/Events/BaseEventType.ts:17](https://github.com/Bracketed/jova.js/blob/fd479a9b96e793e18f10239f20ab3b7945582fb7/src/registry/types/Events/BaseEventType.ts#L17)
