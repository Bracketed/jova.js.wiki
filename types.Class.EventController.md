[Jova.js by Bracketed Softworks v1.5.0](../wiki/modules) / [types](../wiki/types) / EventController

# Class: EventController

The Event Controller, The base class for `Event` which is used in event files.

 EventController

## Constructors

### new EventController()

> **new EventController**(`application`, `container`, `logger`, `utilities`): [`EventController`](../wiki/types.Class.EventController)

#### Parameters

• **application**: `Express`

• **container**: [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\> & `Locals`

• **logger**: `Logger`

• **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Returns

[`EventController`](../wiki/types.Class.EventController)

#### Defined in

[registry/types/Events/BaseEventType.ts:29](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Events/BaseEventType.ts#L29)

## Methods

### run()

> **run**(...`_args`): `any`

The run function for this event, this function cannot be redefined to use another name, but only the content within the function.

For listeners listening on `ApplicationEvent.ALL`, the first parameter is the event that was emitted, followed by any argument for that event.

Placeholder run function if nothing is defined:

#### Parameters

• ...**\_args**: `any`[]

#### Returns

`any`

#### Example

```ts
return;

@public
```

#### Defined in

[registry/types/Events/BaseEventType.ts:55](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Events/BaseEventType.ts#L55)

***

### setApplicationEventOptions()

> **setApplicationEventOptions**(): [`EventListenerOptions`](../wiki/types.registry.EventListenerOptions.Interface.EventListenerOptions)

Set the details for this event.

#### Returns

[`EventListenerOptions`](../wiki/types.registry.EventListenerOptions.Interface.EventListenerOptions)

#### Example

```ts
// Default Event Config
return {
		type: ApplicationEvent.ALL,
};

@public
```

#### Defined in

[registry/types/Events/BaseEventType.ts:70](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Events/BaseEventType.ts#L70)
