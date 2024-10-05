[Jova.js by Bracketed Softworks v1.5.5](../wiki/modules) / [types/registry/Events/BaseEventType](../wiki/types.registry.Events.BaseEventType) / EventController

# Class: EventController

The Event Controller, The base class for `Event` which is used in event files.

 EventController

## Constructors

### new EventController()

> **new EventController**(`application`, `container`, `logger`, `utilities`): [`EventController`](../wiki/types.registry.Events.BaseEventType.Class.EventController)

#### Parameters

• **application**: `Express`

• **container**: [`Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)\<`string`, `any`\> & `Locals`

• **logger**: `Logger`

• **utilities**: [`UtilitiesType`](../wiki/utilities.Interface.UtilitiesType)

#### Returns

[`EventController`](../wiki/types.registry.Events.BaseEventType.Class.EventController)

#### Defined in

[types/registry/Events/BaseEventType.ts:29](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Events/BaseEventType.ts#L29)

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

[types/registry/Events/BaseEventType.ts:55](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Events/BaseEventType.ts#L55)

***

### setApplicationEventOptions()

> **setApplicationEventOptions**(): [`EventListenerOptions`](../wiki/types.registry.Events.EventListenerOptions.Interface.EventListenerOptions)

Set the details for this event.

#### Returns

[`EventListenerOptions`](../wiki/types.registry.Events.EventListenerOptions.Interface.EventListenerOptions)

#### Example

```ts
// Default Event Config
return {
		type: ApplicationEvent.ALL,
};

@public
```

#### Defined in

[types/registry/Events/BaseEventType.ts:70](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Events/BaseEventType.ts#L70)
