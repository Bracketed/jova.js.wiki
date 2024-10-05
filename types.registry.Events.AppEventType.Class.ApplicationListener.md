[Jova.js by Bracketed Softworks v1.5.5](../wiki/modules) / [types/registry/Events/AppEventType](../wiki/types.registry.Events.AppEventType) / ApplicationListener

# Class: ApplicationListener

An Application Event Listener.

 ApplicationListener

## Constructors

### new ApplicationListener()

> **new ApplicationListener**(): [`ApplicationListener`](../wiki/types.registry.Events.AppEventType.Class.ApplicationListener)

#### Returns

[`ApplicationListener`](../wiki/types.registry.Events.AppEventType.Class.ApplicationListener)

## Methods

### getApplicationEvent()

> **getApplicationEvent**(): `object`

Gets the Event Listener's Details.

#### Returns

`object`

##### event

> **event**: [`ApplicationEvent`](../wiki/types.jova.Events.Enumeration.ApplicationEvent)

##### handler

> **handler**: [`EventHandler`](../wiki/types.registry.Events.EventHandlerType.TypeAlias.EventHandler)

#### Defined in

[types/registry/Events/AppEventType.ts:43](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Events/AppEventType.ts#L43)

***

### setEventType()

> **setEventType**(`type`): `this`

Set the event type for the event listener.

#### Parameters

• **type**: [`ApplicationEvent`](../wiki/types.jova.Events.Enumeration.ApplicationEvent)

#### Returns

`this`

#### Example

```ts
this.setEventType(ApplicationEvent.ALL)
```

#### Default

```ts
ApplicationEvent.ALL
```

#### Defined in

[types/registry/Events/AppEventType.ts:21](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Events/AppEventType.ts#L21)

***

### setHandler()

> **setHandler**(`handler`): `this`

Set the handler callback for the event listener.

#### Parameters

• **handler**: [`EventHandler`](../wiki/types.registry.Events.EventHandlerType.TypeAlias.EventHandler)

#### Returns

`this`

#### Example

```ts
this.setHandler(this.run)
```

#### Defined in

[types/registry/Events/AppEventType.ts:33](https://github.com/Bracketed/jova.js/blob/e717b3441abcb73a8b9967866c142ddf54382394/src/types/registry/Events/AppEventType.ts#L33)
