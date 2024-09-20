[Jova.js by Bracketed Softworks v1.0.2](../wiki/modules) / [types](../wiki/types) / ApplicationListener

# Class: ApplicationListener

An Application Event Listener.

 ApplicationListener

## Constructors

### new ApplicationListener()

> **new ApplicationListener**(): [`ApplicationListener`](../wiki/types.Class.ApplicationListener)

#### Returns

[`ApplicationListener`](../wiki/types.Class.ApplicationListener)

## Methods

### getApplicationEvent()

> **getApplicationEvent**(): `object`

Gets the Event Listener's Details.

#### Returns

`object`

##### event

> **event**: [`ApplicationEvent`](../wiki/types.JovaEvents.Enumeration.ApplicationEvent)

##### handler

> **handler**: [`EventHandler`](../wiki/types.TypeAlias.EventHandler)

#### Defined in

[registry/types/Events/AppEventType.ts:43](https://github.com/Bracketed/jova.js/blob/eb02d8d647d84b11316f73b925b7156c0e5191f0/src/registry/types/Events/AppEventType.ts#L43)

***

### setEventType()

> **setEventType**(`type`): `this`

Set the event type for the event listener.

#### Parameters

• **type**: [`ApplicationEvent`](../wiki/types.JovaEvents.Enumeration.ApplicationEvent)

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

[registry/types/Events/AppEventType.ts:21](https://github.com/Bracketed/jova.js/blob/eb02d8d647d84b11316f73b925b7156c0e5191f0/src/registry/types/Events/AppEventType.ts#L21)

***

### setHandler()

> **setHandler**(`handler`): `this`

Set the handler callback for the event listener.

#### Parameters

• **handler**: [`EventHandler`](../wiki/types.TypeAlias.EventHandler)

#### Returns

`this`

#### Example

```ts
this.setHandler(this.run)
```

#### Defined in

[registry/types/Events/AppEventType.ts:33](https://github.com/Bracketed/jova.js/blob/eb02d8d647d84b11316f73b925b7156c0e5191f0/src/registry/types/Events/AppEventType.ts#L33)
