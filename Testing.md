# Testing

The framework contains some tools to help test that plugins are working.

## EventAssert

This class in the event package allows for temporary listeners to be set up Ad-Hoc to determine if events of a given type have been fired, how many were received, and even getting a list of the recorded events themselves to check their values.

For example, you can use `EventAssert.listenFor(Class)` to start listening for an event, perform an action and then check `EventAssert.wasFired(Class)` to see if your event was fired, and then use `EventAssert.stopListeningFor(Class)` to stop listening.