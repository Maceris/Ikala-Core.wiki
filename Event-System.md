##Events
Events are used for transmitting data between the packages and for handling in-game events. Classes can register/unregister with the system to be informed of certain events. The events are dispatched from a queue using a thread devoted to the events.

##Custom events
Events should be in a class that extends `Event`. These have a name equal to the classes simple name, unless the name is overridden.
e.g.
`class MyEvent extends Event`

##Listening for events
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


##Registering Listeners
In order for the listener to actually receive any events, it must first register with the Event Manager. 
To do this, call the EventManager's `registerEventListeners(Listener listener)` method. For example,

    public class MyListener implements Listener {
      public MyListener() {
        EventManager.getInstance().registerEventListeners(this);
      }
      @EventListener
      public void onEvent(MyEvent e) {}
    }
 
##Firing events
Events can be fired by calling the EventManager's `fireEvent(Event event)` method with the event to dispatch to listeners. For example, `EventManager.getInstance().fireEvent(new MyEvent())`