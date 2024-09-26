[Jova.js by Bracketed Softworks v1.5.0](../wiki/modules) / [types](../wiki/types) / ApplicationListener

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

> **event**: [`ApplicationEvent`](../wiki/types.jova.Events.Enumeration.ApplicationEvent)

##### handler

> **handler**: [`EventHandler`](../wiki/types.TypeAlias.EventHandler)

#### Defined in

[registry/types/Events/AppEventType.ts:43](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Events/AppEventType.ts#L43)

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

[registry/types/Events/AppEventType.ts:21](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Events/AppEventType.ts#L21)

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

[registry/types/Events/AppEventType.ts:33](https://github.com/Bracketed/jova.js/blob/e32f537f18adb464e8b2f8c1d7b028e0b4691e48/src/registry/types/Events/AppEventType.ts#L33)
