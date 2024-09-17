[Jova.js by Bracketed Softworks v1.0.1](../wiki/modules) / [types](../wiki/types) / ApplicationListener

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

[registry/types/Events/AppEventType.ts:47](https://github.com/Bracketed/jova.js/blob/2f92fdba02fb19f5694e65f757c95f41b8415e1b/src/registry/types/Events/AppEventType.ts#L47)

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

[registry/types/Events/AppEventType.ts:23](https://github.com/Bracketed/jova.js/blob/2f92fdba02fb19f5694e65f757c95f41b8415e1b/src/registry/types/Events/AppEventType.ts#L23)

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

[registry/types/Events/AppEventType.ts:36](https://github.com/Bracketed/jova.js/blob/2f92fdba02fb19f5694e65f757c95f41b8415e1b/src/registry/types/Events/AppEventType.ts#L36)
