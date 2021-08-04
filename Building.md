**Please note this is a work in progress**

Okay so the system is cool, but how do you actually use it?

# Setting up a plugin
A plugin will need the Ikala-Core library to compile. The standard directory structure is laid out below:

- **src/** (source goes here)
- **test/** (test code goes here)
- **bin/** (used during building)
- **lib/** (libraries used)
  - **plugins/** (needed for compilation, not included in distribution jars)
  - **bundled/** (needed for compilation, included in distribution jar)
  - **info/** (source and javadoc jars, for use in an IDE)
  - **testing/** (needed for compiling/running test code)
- **javadoc/** (javadoc is built here)
- **dist/** (jars generated for distribution go here)
- **build.xml** (or similar, for building)
- **plugin.yml** (contains plugin information)

# Setting up the build process

## Using Ant

There is an example plugin set up as the latest golden standard for how plugins are set up and built.
