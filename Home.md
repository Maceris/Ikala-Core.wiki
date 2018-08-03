Welcome to the Ikala-Core wiki! Please feel free to browse around the subsystems below or the page list to the side.

# What is it?
These is a library of utilities that are intended to provide functionality that are commonly needed in various applications to make development much easier and more efficient. This includes:

* An event management system which allows for an event system that is very simple and easy to use. 
* A plugin system that allows you to dynamically load/unload, and enable/disable plugins at run time. This allows you to split up functionality into bundles to easily handle the lifecycle of each part. It also integrates with the event system which allows better decoupling of different APIs.
* A logging system which integrates with the event system and all core library functionality. It is fairly simple but provides logging levels and has a simple API.
* Some simple utilities to make tasks easier such as loading resources, getting system properties, keeping a registry of names, and handling files.

A permission system and scripting system are in progress.

## Subsystems
* [Packages](Packages)
* [Event System](Event-System)
* [Logging](Logging)
* [GUI](GUI)
* [Utilities](Utilities)