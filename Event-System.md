# Events
Events are used for transmitting data between the [[packages|Packages]] and for handling in-game events. Classes can register/unregister with the system to be informed of certain events. The events are dispatched from a queue using a thread devoted to the events.

## Custom events
Events should be in a class that extends `Event`. These have a name equal to the classes simple name, unless the name is overridden.
e.g.
`class MyEvent extends Event`

## Listening for events
Classes that wish to listen for events should implement `Listener` 
e.g. 
`class MyListener implements Listener`
Methods that listen for an event should be public and passed a single argument, which is assignable (extends) `Event`. This should have an annotation `@EventHandler` before the method. This is a normal priority by default, but you can specify the listener priority if you wish by specifying `@EventHandler(priority = EventPriority.HIGHEST)` or whatever priority you want.
e.g.

    @EventHandler
    public void onEvent(MyEvent e) {}

or

    @EventHandler(priority = EventPriority.LOW)
    public void onEvent2(MyEvent e) {}

## Event Priorities
Event listeners can have different priorities that determine what listeners get events in what order. An important note about priority: Events with lower priority get events FIRST. The reason for this is that listeners with higher priority then have a chance to override any changes to the events, or cancellations/un-cancelations (not yet implemented),  made by lower priority listeners. Listeners with `LOWEST` through `HIGHEST` are allowed to modify or cancel (not yet implemented) events when applicable, but those with `MONITOR` should not change events at all. This priority is reserved strictly for observing the event after any other listeners have processed it, like for logging or debugging purposes. The different priorities, in order from low to high:
* LOWEST
* LOW
* NORMAL
* HIGH
* HIGHEST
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
Events can be fired by calling the EventManager's `fireEvent(Event event)` method with the event to dispatch to listeners. For example, `EventManager.getInstance().fireEvent(new MyEvent())`