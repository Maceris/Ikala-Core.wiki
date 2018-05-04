# Packages
Packages are discrete subsystems that interact with each other to make up the server. They can be loaded, unloaded, enabled and disabled all while the program is running. This is similar to how package management works on some Linux systems. This can be thought of as a cross between OSGI bundles and plugins in the Bukkit server for the popular game Minecraft. They each have a name (such as "console" or "event-manager"), which follow these naming rules:

* Named something simple that describes what the package is and does
* All lower case, using 'a'-'z', '0'-'9', and '-'
* '-' is used for separating words instead of space

Two packages may not have the same name. Each package has a version, and if there is a name collision trying to load a package, and the new package has a higher version, the old package will be unloaded and the new one loaded in its place. Otherwise the new package is not loaded at all.

## Package state
Packages have several states as defined below:

* Loading (`LOADING`) - The package is currently in the process of loading into memory.
* Unloading (`UNLOADING`) - The package is currently being unloaded from memory, but still partially loaded.
* Enabling (`ENABLING`) - The package is loaded but still in the process of enabling.
* Disabling (`DISABLING`) - The package is loaded but in the process of disabling.
* Enabled (`ENABLED`) - The package is fully enable and running. It can be used and interacted with at this point.
* Disabled (`DISABLED`) - The package is fully disabled and inactive, but still loaded in memory.
* Pending removal (`PENDING_REMOVAL`) - Has unloaded itself as much as possible, further unloading will be done outside the package.
* Corrupted (`CORRUPTED`) - There was some problem and it is in an unstable or invalid state. If the system cannot fix the problem, it will be removed.
* Not loaded (`NOT_LOADED`) - The package is non-existent as far as the manager is aware.
* Discovered (`DISCOVERED`) - The package has been discovered, which means the system found it in a file, has loaded data about it, but has yet to check dependencies or start loading it up.
* Dependencies Checking (`DEPS_CHECKING`) - The system is checking dependencies for the package, but has not determined whether or not dependencies are satisfied.
* Dependencies Satisfied (`DEPS_SATISFIED`) - The system has checked for dependencies, and confirmed that all dependencies are satisfied. A package with no dependencies has all dependencies satisfied. A package with all dependencies either being loaded simultaneously or having been loaded previously also has its dependencies satisfied.
* Dependencies Missing (`DEPS_MISSING`) - The package has dependencies which no currently loaded package, or package loaded simultaneously, satisfies. This will be reported and unloaded.

## Package interface
All packages need to implement the Package interface, which provides common methods for allowing code to be run at the appropriate place in the lifecycle by the Package Manager. These are as follows:

* `Set<Listener> getListeners()`
    * Returns a list of listeners this package wants registered.
    * This should return the same set every call.
    * These are registered automatically when the package loads.
    * These are unregistered automatically when the package unloads.
* `String getName()`
    * Returns the name of the package, as defined above.
* `double getVersion()`
    * Returns the version number of the package.
* `boolean onDisable()`
    * Called when the package is being disabled.
    * Returns `true` on successful disable.
    * Returns `false` if the package failed to disable.
* `boolean onEnable()`
    * Called when the package is being enabled.
    * Returns `true` on successful enable.
    * Returns `false` if the package failed to enable.
* `boolean onLoad()`
    * Called when the package is being loaded into memory.
    * Returns `true` on successful load.
    * Returns `false` if the package failed to load.
* `boolean onUnload()`
    * Called when the package is being unloaded from memory.
    * Returns `true` on successful unload.
    * Returns `false` if the package failed to unload.

## Package info (W.I.P.)
Packages that are imported from .jar files must have a `plugin.yaml` file included in the root of the jar file. 
This file contains several pieces of information necessary to properly load and use the plugin. The tags that are needed are as follows:
* name
* version
* main
* commands
* depend
* soft-depend
* load-before
* description
* authors
* default-permission
* permissions
* prefix

# Package Manager
The package manager has a single static instance that can be accessed by the static  `PackageManager.getInstance()` method. If one has not been created, or was destroyed by the `PackageManager.destroyInstance()` method, one will be created to be returned. Methods exist for checking package states and getting packages by name among other things.

## Package loading and unloading
Packages can be loaded by calling `loadPackage(Package toLoad)` in the manager and passing an instance of an existing package. Support for adding plugins (packages as a jar file) from memory and filename is intended to be added.
To unload a package, `unloadPackage(Package toUnload)` is called and passed a package instance, or `unloadPackage(String toUnload)` is called and passed the name of a package. These tend to return booleans representing the success or failure of the load/unload.

### Plugin Loading (W.I.P.)

Packages are able to be loaded from files either individually or by loading all plugins in a folder at the same time. Since plugins can have dependencies, these must be resolved. If a plugin is missing its dependencies, it cannot load. The design decision was made to allow circular dependencies, as long as they are loaded together. The solution does require that the plugins play well together some, but if done correctly loops in dependency graphs should be handled. The general process is as follows:

1. Find all the plugins you want to load (from the plugin folder, etc.)
2. Load all the package info for the jars, mark them as `DISCOVERED`.
3. Find leaf plugins, those with no dependencies. Mark all these `DEPS_SATISFIED`. Mark any plugins with dependencies `DEPS_CHECKING`.
4. Resolve simple dependencies. Loop through all plugins once, if all dependencies are satisfied (`DISCOVERED`, loaded/enabled, `DEPS_SATISFIED`, generally existing in the system), mark it as `DEPS_SATISFIED` as well. If a plugin has unsatisfied dependencies, such as something `NOT_LOADED`, mark the plugin as `DEPS_MISSING`. If a plugin does not have missing dependencies, but it has dependencies that are either satisfied (see above) or also `DEPS_CHECKING`, just keep going.
5. Handle loops/clusters. Go through all nodes still `DEPS_CHECKING` and build trees to check their dependencies. So for a node A, grab the dependencies A_deps. For every dependency n in A_deps, if n is satisfied and isn't `DEPS_MISSING`, ignore it. If n is `DEPS_CHECKING` and does not already exist in the tree (we don't want back edges) add it as a child of A. If n does not exist, or is `DEPS_MISSING`, then mark A and all parents (nodes which depend on A, if A isn't a root node) as `DEPS_MISSING` and move on to a new root node. This checks trees recursively so continue on children if they exist. If all n in A_deps are satisfied by the time they are done, A must also be `DEPS_SATISFIED` and is marked as so, recursing upwards. Once a root node has finished processing, a new one is chosen until no nodes exist that are `DEPS_CHECKING`.
6. At this point, all plugins should either be `DEPS_SATISFIED` or `DEPS_MISSING`. Report all plugins that are missing dependencies and unload them.
7. All plugins should now be `DEPS_SATISFIED`, so load them all. During the `onLoad()` method, plugins should deal with connecting to plugins that may be in a dependency loop.
8. After all plugins have been loaded, now they can be enabled. At this point problems with loops should have been resolved enough that the plugins can start in any order.

## Package enabling and disabling
Once loaded, packages can be enabled with the `enable` method or disabled with the `disable` method. These are passed either a package instance or String representing the package name to enable or disable. They return booleans based on whether or not the operation was successful.

## Commands
Package commands can be registered to packages with the `registerCommand(String command, Package owner)` method, and unregistered by command or by package. These commands are Strings that have some behavior associated with them. For example, the Package Manager might (does, in EN_US) register commands like `enable`, `reload`, or `help`. These commands may or may not have arguments, and each command can only be registered to one package (regardless of arguments). When a command is sent from one package to another, the intended recipient is the owning package, and the package sending that event is listed in the event, to be checked against permissions (W.I.P.).

## Events
The package system has several events that are fired for use by packages that find them relevant. These are: 
* `PackageCommandSent` - A Package Command was sent. This contains the names of sender, recipient, and the command and associated arguments (if any). There is no guarantee that only the intended package will receive the message.
* `PackageDisabled` - A package was disabled. Contains a pointer to the now-disabled package.
* `PackageEnabled` - A package was enabled. Contains a pointer to the now-enabled package.
* `PackageEvent` - Data sent from one package to another in String form. This contains the names of sender, recipient, and the message to transmit. There is no guarantee that only the intended package will receive the message.
* `PackageLoaded` - A package was loaded (probably currently disabled). Contains a pointer to the now-loaded package.
* `PackageUnloaded` - A package was loaded. Contains a pointer to the now-unloaded package, which might be the only remaining reference to the package.

Notes:
- It is entirely possible for some listener to, say, listen for `PackageUnloaded` and then load that package back into the system. These are to notify packages of changes to the package ecosystem, but just as packages can respond internally, they can also preform actions that undo whatever caused the event to be fired in the first place (such as enabling a package).
- Package Commands and Events can also currently be fired by some package besides the Package Manager, and as such the sender should not strictly be trusted.