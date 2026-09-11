# Class: SerialPhysicalLayer

Defined in: [src/plugins/serial/serial-physical-layer.ts:258](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/plugins/serial/serial-physical-layer.ts#L258)

Serial physical layer that opens a `node-serialport` port and emits a
single [SerialPipelineLayer](Class.SerialPipelineLayer) on `connect`.

## Extends

*   [`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer)

## Constructors

### Constructor

> **new SerialPhysicalLayer**(`options`): `SerialPhysicalLayer`

Defined in: [src/plugins/serial/serial-physical-layer.ts:294](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/plugins/serial/serial-physical-layer.ts#L294)

#### Parameters

##### options

[`SerialPhysicalLayerOptions`](Interface.SerialPhysicalLayerOptions)

Serial port open options.

#### Returns

`SerialPhysicalLayer`

#### Overrides

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`constructor`](Class.AbstractPhysicalLayer#constructor)

## Properties

### captureRejections

> `static` **captureRejections**: `boolean`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:391

Sets or gets the default captureRejection value for all emitters.

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`captureRejections`](Class.AbstractPhysicalLayer#capturerejections)

***

### captureRejectionSymbol

> `readonly` `static` **captureRejectionSymbol**: *typeof* [`captureRejectionSymbol`](Class.AbstractPipelineLayer#capturerejectionsymbol)

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:386

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`captureRejectionSymbol`](Class.AbstractPhysicalLayer#capturerejectionsymbol)

***

### defaultMaxListeners

> `static` **defaultMaxListeners**: `number`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:392

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`defaultMaxListeners`](Class.AbstractPhysicalLayer#defaultmaxlisteners)

***

### errorMonitor

> `readonly` `static` **errorMonitor**: *typeof* [`errorMonitor`](Class.AbstractPipelineLayer#errormonitor)

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:385

This symbol shall be used to install a listener for only monitoring `'error'`
events. Listeners installed using this symbol are called before the regular
`'error'` listeners are called.

Installing a listener using this symbol does not change the behavior once an
`'error'` event is emitted, therefore the process will still crash if no
regular `'error'` listener is installed.

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`errorMonitor`](Class.AbstractPhysicalLayer#errormonitor)

## Accessors

### baudRate

#### Get Signature

> **get** **baudRate**(): `number`

Defined in: [src/plugins/serial/serial-physical-layer.ts:287](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/plugins/serial/serial-physical-layer.ts#L287)

Configured baud rate.

##### Returns

`number`

***

### path

#### Get Signature

> **get** **path**(): `string`

Defined in: [src/plugins/serial/serial-physical-layer.ts:282](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/plugins/serial/serial-physical-layer.ts#L282)

System path of the serial port (e.g., `/dev/ttyUSB0`).

##### Returns

`string`

***

### serialport

#### Get Signature

> **get** **serialport**(): `SerialPort`<`any`> | `null`

Defined in: [src/plugins/serial/serial-physical-layer.ts:277](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/plugins/serial/serial-physical-layer.ts#L277)

Underlying `SerialPort` instance when open, otherwise `null`.

##### Returns

`SerialPort`<`any`> | `null`

***

### state

#### Get Signature

> **get** **state**(): [`PhysicalLayerState`](Enumeration.PhysicalLayerState)

Defined in: [src/plugins/serial/serial-physical-layer.ts:272](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/plugins/serial/serial-physical-layer.ts#L272)

Current lifecycle state of this physical layer.

##### Returns

[`PhysicalLayerState`](Enumeration.PhysicalLayerState)

Current lifecycle state of the physical layer.

#### Overrides

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`state`](Class.AbstractPhysicalLayer#state)

## Methods

### \[captureRejectionSymbol]\()?

> `optional` **\[captureRejectionSymbol]**<`K`>(`error`, `event`, ...`args`): `void`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:96

#### Type Parameters

##### K

`K`

#### Parameters

##### error

`Error`

##### event

keyof AbstractPhysicalLayerEvents | `K`

##### args

...`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] : `never`

#### Returns

`void`

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`[captureRejectionSymbol]`](Class.AbstractPhysicalLayer#capturerejectionsymbol-1)

***

### addListener()

> **addListener**<`K`>(`eventName`, `listener`): `this`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:535

Alias for `emitter.on(eventName, listener)`.

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

##### listener

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

#### Returns

`this`

#### Since

v0.1.26

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`addListener`](Class.AbstractPhysicalLayer#addlistener)

***

### close()

> **close**(`cb?`): `void`

Defined in: [src/plugins/serial/serial-physical-layer.ts:385](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/plugins/serial/serial-physical-layer.ts#L385)

Close the serial port and destroy any associated pipelines.

#### Parameters

##### cb?

(`err`) => `void`

Optional callback invoked once the port is closed.

#### Returns

`void`

`void`.

#### Overrides

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`close`](Class.AbstractPhysicalLayer#close)

***

### emit()

> **emit**<`K`>(`eventName`, ...`args`): `boolean`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:791

Synchronously calls each of the listeners registered for the event named`eventName`, in the order they were registered, passing the supplied arguments
to each.

Returns `true` if the event had listeners, `false` otherwise.

```js
import EventEmitter from 'node:events';
const myEmitter = new EventEmitter();

// First listener
myEmitter.on('event', function firstListener() {
  console.log('Helloooo! first listener');
});
// Second listener
myEmitter.on('event', function secondListener(arg1, arg2) {
  console.log(`event with parameters ${arg1}, ${arg2} in second listener`);
});
// Third listener
myEmitter.on('event', function thirdListener(...args) {
  const parameters = args.join(', ');
  console.log(`event with parameters ${parameters} in third listener`);
});

console.log(myEmitter.listeners('event'));

myEmitter.emit('event', 1, 2, 3, 4, 5);

// Prints:
// [
//   [Function: firstListener],
//   [Function: secondListener],
//   [Function: thirdListener]
// ]
// Helloooo! first listener
// event with parameters 1, 2 in second listener
// event with parameters 1, 2, 3, 4, 5 in third listener
```

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

##### args

...`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] : `never`

#### Returns

`boolean`

#### Since

v0.1.26

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`emit`](Class.AbstractPhysicalLayer#emit)

***

### eventNames()

> **eventNames**(): (`"error"` | `"open"` | `"close"` | `"connect"` | `"connectionRejected"`)\[]

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:854

Returns an array listing the events for which the emitter has registered
listeners. The values in the array are strings or `Symbol`s.

```js
import EventEmitter from 'node:events';
const myEE = new EventEmitter();
myEE.on('foo', () => {});
myEE.on('bar', () => {});

const sym = Symbol('symbol');
myEE.on(sym, () => {});

console.log(myEE.eventNames());
// Prints: [ 'foo', 'bar', Symbol(symbol) ]
```

#### Returns

(`"error"` | `"open"` | `"close"` | `"connect"` | `"connectionRejected"`)\[]

#### Since

v6.0.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`eventNames`](Class.AbstractPhysicalLayer#eventnames)

***

### getMaxListeners()

> **getMaxListeners**(): `number`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:707

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [EventEmitter.defaultMaxListeners](Class.AbstractPipelineLayer#defaultmaxlisteners).

#### Returns

`number`

#### Since

v1.0.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`getMaxListeners`](Class.AbstractPhysicalLayer#getmaxlisteners)

***

### listenerCount()

> **listenerCount**<`K`>(`eventName`, `listener?`): `number`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:801

Returns the number of listeners listening to the event named `eventName`.

If `listener` is provided, it will return how many times the listener
is found in the list of the listeners of the event.

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

The name of the event being listened for

##### listener?

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

The event handler function

#### Returns

`number`

#### Since

v3.2.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`listenerCount`](Class.AbstractPhysicalLayer#listenercount)

***

### listeners()

> **listeners**<`K`>(`eventName`): `K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`\[]

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:720

Returns a copy of the array of listeners for the event named `eventName`.

```js
server.on('connection', (stream) => {
  console.log('someone connected!');
});
console.log(util.inspect(server.listeners('connection')));
// Prints: [ [Function] ]
```

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

#### Returns

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`\[]

#### Since

v0.1.26

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`listeners`](Class.AbstractPhysicalLayer#listeners)

***

### off()

> **off**<`K`>(`eventName`, `listener`): `this`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:680

Alias for `emitter.removeListener()`.

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

##### listener

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

#### Returns

`this`

#### Since

v10.0.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`off`](Class.AbstractPhysicalLayer#off)

***

### on()

> **on**<`K`>(`eventName`, `listener`): `this`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:566

Adds the `listener` function to the end of the listeners array for the
event named `eventName`. No checks are made to see if the `listener` has
already been added. Multiple calls passing the same combination of `eventName` and `listener` will result in the `listener` being added, and called, multiple
times.

```js
server.on('connection', (stream) => {
  console.log('someone connected!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

By default, event listeners are invoked in the order they are added. The`emitter.prependListener()` method can be used as an alternative to add the
event listener to the beginning of the listeners array.

```js
const myEE = new EventEmitter();
myEE.on('foo', () => console.log('a'));
myEE.prependListener('foo', () => console.log('b'));
myEE.emit('foo');
// Prints:
//   b
//   a
```

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

The name of the event.

##### listener

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

The callback function

#### Returns

`this`

#### Since

v0.1.101

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`on`](Class.AbstractPhysicalLayer#on)

***

### once()

> **once**<`K`>(`eventName`, `listener`): `this`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:595

Adds a **one-time**`listener` function for the event named `eventName`. The
next time `eventName` is triggered, this listener is removed and then invoked.

```js
server.once('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

By default, event listeners are invoked in the order they are added. The`emitter.prependOnceListener()` method can be used as an alternative to add the
event listener to the beginning of the listeners array.

```js
const myEE = new EventEmitter();
myEE.once('foo', () => console.log('a'));
myEE.prependOnceListener('foo', () => console.log('b'));
myEE.emit('foo');
// Prints:
//   b
//   a
```

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

The name of the event.

##### listener

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

The callback function

#### Returns

`this`

#### Since

v0.3.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`once`](Class.AbstractPhysicalLayer#once)

***

### open()

> **open**(`cb?`): `void`

Defined in: [src/plugins/serial/serial-physical-layer.ts:308](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/plugins/serial/serial-physical-layer.ts#L308)

Open the serial port.

#### Parameters

##### cb?

(`err`) => `void`

Optional callback invoked once the port is open.

#### Returns

`void`

`void`.

#### Overrides

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`open`](Class.AbstractPhysicalLayer#open)

***

### prependListener()

> **prependListener**<`K`>(`eventName`, `listener`): `this`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:819

Adds the `listener` function to the *beginning* of the listeners array for the
event named `eventName`. No checks are made to see if the `listener` has
already been added. Multiple calls passing the same combination of `eventName` and `listener` will result in the `listener` being added, and called, multiple
times.

```js
server.prependListener('connection', (stream) => {
  console.log('someone connected!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

The name of the event.

##### listener

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

The callback function

#### Returns

`this`

#### Since

v6.0.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`prependListener`](Class.AbstractPhysicalLayer#prependlistener)

***

### prependOnceListener()

> **prependOnceListener**<`K`>(`eventName`, `listener`): `this`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:835

Adds a **one-time**`listener` function for the event named `eventName` to the *beginning* of the listeners array. The next time `eventName` is triggered, this
listener is removed, and then invoked.

```js
server.prependOnceListener('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

The name of the event.

##### listener

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

The callback function

#### Returns

`this`

#### Since

v6.0.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`prependOnceListener`](Class.AbstractPhysicalLayer#prependoncelistener)

***

### rawListeners()

> **rawListeners**<`K`>(`eventName`): `K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`\[]

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:750

Returns a copy of the array of listeners for the event named `eventName`,
including any wrappers (such as those created by `.once()`).

```js
const emitter = new EventEmitter();
emitter.once('log', () => console.log('log once'));

// Returns a new Array with a function `onceWrapper` which has a property
// `listener` which contains the original listener bound above
const listeners = emitter.rawListeners('log');
const logFnWrapper = listeners[0];

// Logs "log once" to the console and does not unbind the `once` event
logFnWrapper.listener();

// Logs "log once" to the console and removes the listener
logFnWrapper();

emitter.on('log', () => console.log('log persistently'));
// Will return a new Array with a single function bound by `.on()` above
const newListeners = emitter.rawListeners('log');

// Logs "log persistently" twice
newListeners[0]();
emitter.emit('log');
```

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

#### Returns

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`\[]

#### Since

v9.4.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`rawListeners`](Class.AbstractPhysicalLayer#rawlisteners)

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:691

Removes all listeners, or those of the specified `eventName`.

It is bad practice to remove listeners added elsewhere in the code,
particularly when the `EventEmitter` instance was created by some other
component or module (e.g. sockets or file streams).

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Parameters

##### event?

`unknown`

#### Returns

`this`

#### Since

v0.1.26

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`removeAllListeners`](Class.AbstractPhysicalLayer#removealllisteners)

***

### removeListener()

> **removeListener**<`K`>(`eventName`, `listener`): `this`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:675

Removes the specified `listener` from the listener array for the event named`eventName`.

```js
const callback = (stream) => {
  console.log('someone connected!');
};
server.on('connection', callback);
// ...
server.removeListener('connection', callback);
```

`removeListener()` will remove, at most, one instance of a listener from the
listener array. If any single listener has been added multiple times to the
listener array for the specified `eventName`, then `removeListener()` must be
called multiple times to remove each instance.

Once an event is emitted, all listeners attached to it at the
time of emitting are called in order. This implies that any`removeListener()` or `removeAllListeners()` calls *after* emitting and *before* the last listener finishes execution
will not remove them from`emit()` in progress. Subsequent events behave as expected.

```js
const myEmitter = new MyEmitter();

const callbackA = () => {
  console.log('A');
  myEmitter.removeListener('event', callbackB);
};

const callbackB = () => {
  console.log('B');
};

myEmitter.on('event', callbackA);

myEmitter.on('event', callbackB);

// callbackA removes listener callbackB but it will still be called.
// Internal listener array at time of emit [callbackA, callbackB]
myEmitter.emit('event');
// Prints:
//   A
//   B

// callbackB is now removed.
// Internal listener array [callbackA]
myEmitter.emit('event');
// Prints:
//   A
```

Because listeners are managed using an internal array, calling this will
change the position indices of any listener registered *after* the listener
being removed. This will not impact the order in which listeners are called,
but it means that any copies of the listener array as returned by
the `emitter.listeners()` method will need to be recreated.

When a single function has been added as a handler multiple times for a single
event (as in the example below), `removeListener()` will remove the most
recently added instance. In the example the `once('ping')`listener is removed:

```js
const ee = new EventEmitter();

function pong() {
  console.log('pong');
}

ee.on('ping', pong);
ee.once('ping', pong);
ee.removeListener('ping', pong);

ee.emit('ping');
ee.emit('ping');
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Type Parameters

##### K

`K`

#### Parameters

##### eventName

keyof AbstractPhysicalLayerEvents | `K`

##### listener

`K` *extends* keyof `AbstractPhysicalLayerEvents` ? `AbstractPhysicalLayerEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

#### Returns

`this`

#### Since

v0.1.26

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`removeListener`](Class.AbstractPhysicalLayer#removelistener)

***

### setMaxListeners()

> **setMaxListeners**(`n`): `this`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:701

By default `EventEmitter`s will print a warning if more than `10` listeners are
added for a particular event. This is a useful default that helps finding
memory leaks. The `emitter.setMaxListeners()` method allows the limit to be
modified for this specific `EventEmitter` instance. The value can be set to`Infinity` (or `0`) to indicate an unlimited number of listeners.

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Parameters

##### n

`number`

#### Returns

`this`

#### Since

v0.3.5

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`setMaxListeners`](Class.AbstractPhysicalLayer#setmaxlisteners)

***

### addAbortListener()

> `static` **addAbortListener**(`signal`, `resource`): `Disposable`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:375

**`Experimental`**

Listens once to the `abort` event on the provided `signal`.

Listening to the `abort` event on abort signals is unsafe and may
lead to resource leaks since another third party with the signal can
call `e.stopImmediatePropagation()`. Unfortunately Node.js cannot change
this since it would violate the web standard. Additionally, the original
API makes it easy to forget to remove listeners.

This API allows safely using `AbortSignal`s in Node.js APIs by solving these
two issues by listening to the event such that `stopImmediatePropagation` does
not prevent the listener from running.

Returns a disposable so that it may be unsubscribed from more easily.

```js
import { addAbortListener } from 'node:events';

function example(signal) {
  let disposable;
  try {
    signal.addEventListener('abort', (e) => e.stopImmediatePropagation());
    disposable = addAbortListener(signal, (e) => {
      // Do something when signal is aborted.
    });
  } finally {
    disposable?.[Symbol.dispose]();
  }
}
```

#### Parameters

##### signal

`AbortSignal`

##### resource

(`event`) => `void`

#### Returns

`Disposable`

Disposable that removes the `abort` listener.

#### Since

v18.18.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`addAbortListener`](Class.AbstractPhysicalLayer#addabortlistener)

***

### getEventListeners()

> `static` **getEventListeners**(`emitter`, `name`): `Function`\[]

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:293

Returns a copy of the array of listeners for the event named `eventName`.

For `EventEmitter`s this behaves exactly the same as calling `.listeners` on
the emitter.

For `EventTarget`s this is the only way to get the event listeners for the
event target. This is useful for debugging and diagnostic purposes.

```js
import { getEventListeners, EventEmitter } from 'node:events';

{
  const ee = new EventEmitter();
  const listener = () => console.log('Events are fun');
  ee.on('foo', listener);
  getEventListeners(ee, 'foo'); // [listener]
}
{
  const et = new EventTarget();
  const listener = () => console.log('Events are fun');
  et.addEventListener('foo', listener);
  getEventListeners(et, 'foo'); // [listener]
}
```

#### Parameters

##### emitter

`EventEmitter`<`DefaultEventMap`> | `_DOMEventTarget`

##### name

`string` | `symbol`

#### Returns

`Function`\[]

#### Since

v15.2.0, v14.17.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`getEventListeners`](Class.AbstractPhysicalLayer#geteventlisteners)

***

### getMaxListeners()

> `static` **getMaxListeners**(`emitter`): `number`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:322

Returns the currently set max amount of listeners.

For `EventEmitter`s this behaves exactly the same as calling `.getMaxListeners` on
the emitter.

For `EventTarget`s this is the only way to get the max event listeners for the
event target. If the number of event handlers on a single EventTarget exceeds
the max set, the EventTarget will print a warning.

```js
import { getMaxListeners, setMaxListeners, EventEmitter } from 'node:events';

{
  const ee = new EventEmitter();
  console.log(getMaxListeners(ee)); // 10
  setMaxListeners(11, ee);
  console.log(getMaxListeners(ee)); // 11
}
{
  const et = new EventTarget();
  console.log(getMaxListeners(et)); // 10
  setMaxListeners(11, et);
  console.log(getMaxListeners(et)); // 11
}
```

#### Parameters

##### emitter

`EventEmitter`<`DefaultEventMap`> | `_DOMEventTarget`

#### Returns

`number`

#### Since

v18.17.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`getMaxListeners`](Class.AbstractPhysicalLayer#getmaxlisteners-1)

***

### ~~listenerCount()~~

> `static` **listenerCount**(`emitter`, `eventName`): `number`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:265

A class method that returns the number of listeners for the given `eventName`registered on the given `emitter`.

```js
import { EventEmitter, listenerCount } from 'node:events';
const myEmitter = new EventEmitter();
myEmitter.on('event', () => {});
myEmitter.on('event', () => {});
console.log(listenerCount(myEmitter, 'event'));
// Prints: 2
```

#### Parameters

##### emitter

`EventEmitter`

The emitter to query

##### eventName

`string` | `symbol`

The event name

#### Returns

`number`

#### Since

v0.9.12

#### Deprecated

Since v3.2.0 - Use `listenerCount` instead.

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`listenerCount`](Class.AbstractPhysicalLayer#listenercount-1)

***

### on()

> `static` **on**(`emitter`, `eventName`, `options?`): `AsyncIterator`<`any`>

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:244

```js
import { on, EventEmitter } from 'node:events';

(async () => {
  const ee = new EventEmitter();

  // Emit later on
  process.nextTick(() => {
    ee.emit('foo', 'bar');
    ee.emit('foo', 42);
  });

  for await (const event of on(ee, 'foo')) {
    // The execution of this inner block is synchronous and it
    // processes one event at a time (even with await). Do not use
    // if concurrent execution is required.
    console.log(event); // prints ['bar'] [42]
  }
  // Unreachable here
})();
```

Returns an `AsyncIterator` that iterates `eventName` events. It will throw
if the `EventEmitter` emits `'error'`. It removes all listeners when
exiting the loop. The `value` returned by each iteration is an array
composed of the emitted event arguments.

An `AbortSignal` can be used to cancel waiting on events:

```js
import { on, EventEmitter } from 'node:events';
const ac = new AbortController();

(async () => {
  const ee = new EventEmitter();

  // Emit later on
  process.nextTick(() => {
    ee.emit('foo', 'bar');
    ee.emit('foo', 42);
  });

  for await (const event of on(ee, 'foo', { signal: ac.signal })) {
    // The execution of this inner block is synchronous and it
    // processes one event at a time (even with await). Do not use
    // if concurrent execution is required.
    console.log(event); // prints ['bar'] [42]
  }
  // Unreachable here
})();

process.nextTick(() => ac.abort());
```

#### Parameters

##### emitter

`EventEmitter`

##### eventName

`string`

The name of the event being listened for

##### options?

`StaticEventEmitterOptions`

#### Returns

`AsyncIterator`<`any`>

that iterates `eventName` events emitted by the `emitter`

#### Since

v13.6.0, v12.16.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`on`](Class.AbstractPhysicalLayer#on-1)

***

### once()

#### Call Signature

> `static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`\[]>

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:180

Creates a `Promise` that is fulfilled when the `EventEmitter` emits the given
event or that is rejected if the `EventEmitter` emits `'error'` while waiting.
The `Promise` will resolve with an array of all the arguments emitted to the
given event.

This method is intentionally generic and works with the web platform [EventTarget](https://dom.spec.whatwg.org/#interface-eventtarget) interface, which has no special`'error'` event
semantics and does not listen to the `'error'` event.

```js
import { once, EventEmitter } from 'node:events';

async function run() {
  const ee = new EventEmitter();

  process.nextTick(() => {
    ee.emit('myevent', 42);
  });

  const [value] = await once(ee, 'myevent');
  console.log(value);

  const err = new Error('kaboom');
  process.nextTick(() => {
    ee.emit('error', err);
  });

  try {
    await once(ee, 'myevent');
  } catch (err) {
    console.log('error happened', err);
  }
}

run();
```

The special handling of the `'error'` event is only used when `events.once()`is used to wait for another event. If `events.once()` is used to wait for the
'`error'` event itself, then it is treated as any other kind of event without
special handling:

```js
import { EventEmitter, once } from 'node:events';

const ee = new EventEmitter();

once(ee, 'error')
  .then(([err]) => console.log('ok', err.message))
  .catch((err) => console.log('error', err.message));

ee.emit('error', new Error('boom'));

// Prints: ok boom
```

An `AbortSignal` can be used to cancel waiting for the event:

```js
import { EventEmitter, once } from 'node:events';

const ee = new EventEmitter();
const ac = new AbortController();

async function foo(emitter, event, signal) {
  try {
    await once(emitter, event, { signal });
    console.log('event emitted!');
  } catch (error) {
    if (error.name === 'AbortError') {
      console.error('Waiting for the event was canceled!');
    } else {
      console.error('There was an error', error.message);
    }
  }
}

foo(ee, 'foo', ac.signal);
ac.abort(); // Abort waiting for the event
ee.emit('foo'); // Prints: Waiting for the event was canceled!
```

##### Parameters

###### emitter

`_NodeEventTarget`

###### eventName

`string` | `symbol`

###### options?

`StaticEventEmitterOptions`

##### Returns

`Promise`<`any`\[]>

##### Since

v11.13.0, v10.16.0

##### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`once`](Class.AbstractPhysicalLayer#once-1)

#### Call Signature

> `static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`\[]>

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:185

Creates a `Promise` that is fulfilled when the `EventEmitter` emits the given
event or that is rejected if the `EventEmitter` emits `'error'` while waiting.
The `Promise` will resolve with an array of all the arguments emitted to the
given event.

This method is intentionally generic and works with the web platform [EventTarget](https://dom.spec.whatwg.org/#interface-eventtarget) interface, which has no special`'error'` event
semantics and does not listen to the `'error'` event.

```js
import { once, EventEmitter } from 'node:events';

async function run() {
  const ee = new EventEmitter();

  process.nextTick(() => {
    ee.emit('myevent', 42);
  });

  const [value] = await once(ee, 'myevent');
  console.log(value);

  const err = new Error('kaboom');
  process.nextTick(() => {
    ee.emit('error', err);
  });

  try {
    await once(ee, 'myevent');
  } catch (err) {
    console.log('error happened', err);
  }
}

run();
```

The special handling of the `'error'` event is only used when `events.once()`is used to wait for another event. If `events.once()` is used to wait for the
'`error'` event itself, then it is treated as any other kind of event without
special handling:

```js
import { EventEmitter, once } from 'node:events';

const ee = new EventEmitter();

once(ee, 'error')
  .then(([err]) => console.log('ok', err.message))
  .catch((err) => console.log('error', err.message));

ee.emit('error', new Error('boom'));

// Prints: ok boom
```

An `AbortSignal` can be used to cancel waiting for the event:

```js
import { EventEmitter, once } from 'node:events';

const ee = new EventEmitter();
const ac = new AbortController();

async function foo(emitter, event, signal) {
  try {
    await once(emitter, event, { signal });
    console.log('event emitted!');
  } catch (error) {
    if (error.name === 'AbortError') {
      console.error('Waiting for the event was canceled!');
    } else {
      console.error('There was an error', error.message);
    }
  }
}

foo(ee, 'foo', ac.signal);
ac.abort(); // Abort waiting for the event
ee.emit('foo'); // Prints: Waiting for the event was canceled!
```

##### Parameters

###### emitter

`_DOMEventTarget`

###### eventName

`string`

###### options?

`StaticEventEmitterOptions`

##### Returns

`Promise`<`any`\[]>

##### Since

v11.13.0, v10.16.0

##### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`once`](Class.AbstractPhysicalLayer#once-1)

***

### setMaxListeners()

> `static` **setMaxListeners**(`n?`, ...`eventTargets`): `void`

Defined in: node\_modules/.pnpm/@types+node@18.19.130/node\_modules/@types/node/events.d.ts:340

```js
import {
  setMaxListeners,
  EventEmitter
} from 'node:events';

const target = new EventTarget();
const emitter = new EventEmitter();

setMaxListeners(5, target, emitter);
```

#### Parameters

##### n?

`number`

A non-negative number. The maximum number of listeners per `EventTarget` event.

##### eventTargets

...(`EventEmitter`<`DefaultEventMap`> | `_DOMEventTarget`)\[]

Zero or more {EventTarget} or {EventEmitter} instances. If none are specified, `n` is set as the default max for all newly created {EventTarget} and {EventEmitter}
objects.

#### Returns

`void`

#### Since

v15.4.0

#### Inherited from

[`AbstractPhysicalLayer`](Class.AbstractPhysicalLayer).[`setMaxListeners`](Class.AbstractPhysicalLayer#setmaxlisteners-1)
