Welcome to the Ikala-Core wiki! Please feel free to browse around the subsystems below or the page list to the side.

# What is it?
These is a library of utilities that are intended to provide functionality that are commonly needed in various applications to make development much easier and more efficient. This includes:

* An event management system which allows for an event system that is very simple and easy to use. 
* A plugin system that allows you to dynamically load/unload, and enable/disable plugins at run time. This allows you to split up functionality into bundles to easily handle the lifecycle of each part. It also integrates with the event system which allows better decoupling of different APIs.
* A logging system which integrates with the event system and all core library functionality. It is fairly simple but provides logging levels and has a simple API.
* Some simple utilities to make tasks easier such as loading resources, getting system properties, keeping a registry of names, and handling files.

## Subsystems
* [Event System](Event-System)
* [Logging](Logging)
* [Plugins](Plugins)
* [Utilities](Utilities)

# Using the framework

## Building
The framework uses Ant to build, the latest version is recommended. To build a usable jar, run `ant dist`. The main jar, as well as javadoc and source jars for development, will be generated in the `dist` folder. The main jar can be run from command line or used as a library for development. You can also run `ant test` to compile and run the unit tests.

## Running
The jar file (`Ikala-Core-1.0.0.jar` or similar) should be moved to a folder of your choosing, and can be run from command line as `java -jar Ikala-Core-1.0.0.jar`. There are some command line flags that can be provided for things like specifying localization, and full command line help text can be viewed by running `java -jar Ikala-Core-1.0.0.jar --help`.

When the program is run from command line, it will set up standard folders in the directory it is in like `plugins`. Within the plugin folder, there will also be resource folders created for any plugins that don't yet have them.