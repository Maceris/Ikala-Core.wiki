# Events
Events are used for transmitting data between the [[plugins|Plugins]] and for handling in-game events. Classes can register/unregister with the system to be informed of certain events. The events are dispatched from a queue using a thread devoted to the events.

## Custom events
Events should be in a class that extends `Event`. These have a name equal to the classes simple name, unless the name is overridden.
e.g.
`class MyEvent extends Event`

## Listening for events
Classes that wish to listen for events should implement `Listener` 
e.g. 
`class MyListener implements Listener`
Methods that listen for an event should be public and passed a single argument, which is assignable (extends) `Event`. This should have an annotation `@EventHandler` before the method. This is executed in the default time, but you can specify the order of execution of the listener relative to others if you wish by specifying `@EventHandler(order = Order.LATEST)` or whatever level you want.
e.g.

    @EventHandler
    public void onEvent(MyEvent e) {}

or

    @EventHandler(order = Order.EARLY)
    public void onEvent2(MyEvent e) {}

## Event Order
Event listeners with the same `Order` are executed in an arbitrary order, but all listeners in a level will be executed before any listener in a later level. The reason for having different levels for `Order` is that listeners that execute later have a chance to override any changes to the events, or cancellations/un-cancelations (not yet implemented), made by listeners which executed earlier. Earlier listeners also have a chance to change or cancel an event before others are informed of it. Listeners with order of `EARLIEST` through `LATEST` are allowed to modify or cancel (not yet implemented) events when applicable, but those with `MONITOR` should not change events at all as this level is reserved strictly for observing the event after any other listeners have processed it, like for logging or debugging purposes. The different priorities, in order from first to last executed:
* EARLIEST
* EARLY
* DEFAULT
* LATE
* LATEST
* MONITOR

# Event Manager
The Event Manager handles listeners and dispatching events. It has a single static instance that can be accessed by calling `EventManager.getInstance()` so that any part of the program can access the same event manager without having to pass around an instance everywhere. If none exists, or it has been destroyed with `EventManager.destoryInstance()`, one will be created.

## Registering Listeners
In order for the listener to actually receive any events, it must first register with the Event Manager. 
To do this, call the EventManager's `registerEventListeners(Listener listener)` method. To unregister listeners for a class, you can call  the `unregisterEventListeners(Listener listener)` method. For example,

    public class MyListener implements Listener {
      public MyListener() {
        EventManager.getInstance().registerEventListeners(this);
      }
      @EventListener
      public void onEvent(MyEvent e) {}
    }
 
## Firing events
Events can be fired by calling the EventManager's `fireEvent(Event event)` method with the event to dispatch to listeners. For example, `EventManager.getInstance().fireEvent(new MyEvent())`.

They can also be fired using the events `fire()` method, like `new MyEvent().fire()`.