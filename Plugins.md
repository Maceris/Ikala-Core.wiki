# Plugins
Plugins are discrete subsystems that interact with each other to make up a program. They can be loaded, unloaded, enabled and disabled all while the program is running. This can expose API's to other plugins like a DLL, manipulate the way the program runs using the event or scripting systems, etc. They each have a name (such as "console" or "Jims-Inventory2"), which follow these naming rules:

* Named something simple that describes what the plugin is and does
* Using 'a'-'z', 'A'-'Z', '0'-'9', '_', and '-'. In regex form that's "^[a-zA-Z0-9_-]+$"
* '-' is used for separating words instead of space

Two plugins may not have the same name. Each plugin has a version, and if there is a name collision trying to load a plugin:

* If the new plugin has a higher version, the old plugin is unloaded and the new one loaded in its place. Any plugins that depend on it are unloaded along with it, and then loaded again from their jars. The ones that were enabled are enabled again.
* Otherwise the new plugin is not loaded at all.
* If the same plugin shows up more than once in a set of jars being loaded together, such as two versions in the plugin folder, only the newest version is loaded.

## Plugin state

Plugins have many possible states as defined below, and can be retrieved by the Plugin Manager's `getPluginState(String name)` method, but most state queries can be answered by the more general `isLoaded(String name)` and `isEnabled(String name)` methods.

* Loading (`LOADING`) - The plugin is currently in the process of loading into memory.
* Unloading (`UNLOADING`) - The plugin is currently being unloaded from memory, but still partially loaded.
* Enabling (`ENABLING`) - The plugin is loaded but still in the process of enabling.
* Disabling (`DISABLING`) - The plugin is loaded but in the process of disabling.
* Enabled (`ENABLED`) - The plugin is fully enable and running. It can be used and interacted with at this point.
* Disabled (`DISABLED`) - The plugin is fully disabled and inactive, but still loaded in memory.
* Pending removal (`PENDING_REMOVAL`) - Has unloaded itself as much as possible, further unloading will be done outside the plugin.
* Corrupted (`CORRUPTED`) - One of the plugin's lifecycle methods failed or threw an exception, so it may be partially enabled/disabled or loaded/unloaded. A corrupted plugin can't be used as a dependency, but you can try to enable or unload it again. If it still fails to unload when the Plugin Manager shuts down, it is removed anyway.
* Not loaded (`NOT_LOADED`) - The plugin is non-existent as far as the manager is aware.
* Discovered (`DISCOVERED`) - The plugin has been discovered, which means the system found it in a file, has loaded data about it, but has yet to check dependencies or start loading it up.
* Dependencies Checking (`DEPS_CHECKING`) - The system is checking dependencies for the plugin, but has not determined whether or not dependencies are satisfied.
* Dependencies Satisfied (`DEPS_SATISFIED`) - The system has checked for dependencies, and confirmed that all dependencies are satisfied. A plugin with no dependencies has all dependencies satisfied. A plugin with all dependencies either being loaded simultaneously or having been loaded previously also has its dependencies satisfied.
* Dependencies Missing (`DEPS_MISSING`) - The plugin has dependencies which no currently loaded plugin, or plugin loaded simultaneously, satisfies. This will be reported and unloaded. This includes plugins whose dependencies are themselves missing dependencies.

## Plugin class
All plugins need to extend the Plugin abstract class, which provides common methods for allowing code to be run at the appropriate place in the lifecycle by the Plugin Manager. These default methods do nothing but can be overridden in the subclass if you need to do something at any step of the lifecycle.

If any of these methods throw an exception, it is logged and treated the same as that step failing, so one broken plugin can't take down the rest of the system. The lifecycle methods are called while the Plugin Manager holds a lock, so they must not wait on another thread that uses the Plugin Manager, or they will deadlock. Calling the Plugin Manager from the same thread is fine.

These methods are as follows:

* `Set<Listener> getListeners()`
    * Returns a set of listeners this plugin wants registered.
    * These are registered automatically after the plugin enables, and unregistered before it disables, so the plugin only receives events while it is enabled.
    * The listeners that were registered are remembered and unregistered later, even if this returns different ones by then.
    * Default method returns an empty set, unless overridden.
* `String getName()`
    * Returns the name of the plugin, which is the name from its `plugin.yml`.
    * This is set by the Plugin Manager right after the plugin is created, so it is `null` inside the constructor.
    * Plugins don't need to override this. If they do, for example to return a constant, it must match the name in the `plugin.yml` or the plugin will fail to load.
* `boolean onDisable()`
    * Called when the plugin is being disabled, after its listeners are unregistered.
    * Returns `true` on successful disable.
    * Returns `false` if the plugin failed to disable.
    * Default method returns does nothing and returns `true`, unless overridden.
* `boolean onEnable()`
    * Called when the plugin is being enabled.
    * All of the plugin's dependencies are enabled before this is called, unless they are part of a dependency cycle with this plugin.
    * Returns `true` on successful enable.
    * Returns `false` if the plugin failed to enable.
    * Default method returns does nothing and returns `true`, unless overridden.
* `boolean onLoad()`
    * Called when the plugin is being loaded into memory.
    * The plugin's dependencies are loaded before this is called, unless they are part of a dependency cycle with this plugin.
    * Returns `true` on successful load.
    * Returns `false` if the plugin failed to load, in which case it is removed, along with any plugins that depend on it.
    * Default method returns does nothing and returns `true`, unless overridden.
* `boolean onUnload()`
    * Called when the plugin is being unloaded from memory. If the plugin was enabled, it is disabled first.
    * Not called if `onLoad()` never was, for example because a dependency failed to load.
    * Returns `true` on successful unload.
    * Returns `false` if the plugin failed to unload.
    * Default method returns does nothing and returns `true`, unless overridden.
* `void onUpgrade(String lastVersion)`
    * Called when a plugin loads with a version newer than previously used, just before `onLoad()`.
    * Passed the last version used, or if never loaded before, 0.0.0 is assumed as the last used.
    * The new version is only recorded once the plugin loads successfully. If this throws an exception the plugin fails to load, and the upgrade is attempted again next time.
    * Versions are only tracked when the program is started from the launcher.
* `void saveDefaultConfig()`
    * Called by the launcher after plugins are enabled.
    * Writes default configurations to disk.
    * Should be overridden if you need to create additional configurations.

## Plugin info
Plugins that are imported from .jar files must have a `plugin.yml` file included in the root of the jar file.
This file contains several pieces of information necessary to properly load and use the plugin. The tags are below

| Tag               | Type         | Required? | Description                                                                    | Example                                 |
|-------------------|--------------|-----------|--------------------------------------------------------------------------------|-----------------------------------------|
| main-class        | String       | Yes       | The fully qualified name of the class that extends Plugin                      | com.ikalagaming.graphics.GraphicsPlugin |
| name              | String       | Yes       | The unique name of the plugin                                                  | Ikala-Console                           |
| version           | String       | Yes       | The version of the plugin in Semantic Versioning Specification (SemVer) format | 0.1.0                                   |
| authors           | List<String> | No        | A list of authors of the plugin, used to give credit to developers             | [Maceris, Boddypen]                     |
| dependencies      | List<String> | No        | A list of plugins this plugin requires in order to run                         | [example, Second-Example]               |
| description       | String       | No        | The short human-friendly description of what the plugin does                   | A console for viewing logs              |
| libraries         | List<String> | No        | A list of [shared libraries](#shared-libraries) this plugin requires, without versions | [lwjgl, lwjgl-glfw, joml]        |
| soft-dependencies | List<String> | No        | A list of dependencies that are desired but not required to run                | [Ikala-Permissions]                     |

The version is kept exactly, including any pre-release or build information such as `1.0.0-rc.1` or `1.0.0+build.5`. Pre-release versions count as older than the release, so upgrading from `1.0.0-rc.1` to `1.0.0` works as expected. The version must be read as a string, so a value that YAML would read as a number needs quotes.

The main class must have a public no-argument constructor.

# Plugin Manager
The plugin manager has a single static instance that can be accessed by the static `PluginManager.getInstance()` method. If one has not been created, or was destroyed by the `PluginManager.destroyInstance()` method, one will be created to be returned. `getInstance(EventManager)` can be used to choose the event manager it uses, but if the instance already exists, the event manager passed in is ignored with a warning. Methods exist for checking plugin states and getting plugins by name among other things.

When the plugin manager is destroyed, all plugins are unloaded. Any that fail to unload are removed anyway.

## Plugin loading and unloading
Plugins can be loaded by calling `loadAllPlugins(String folder)` in the manager, `loadPlugin(String path, String pluginName)`, or `loadPlugins(String path, List<String> pluginNames)`. `loadPlugin` returns `true` if it found a jar for the plugin. If a folder contains more than one version of a plugin, the newest is loaded.

To unload a plugin, `unloadPlugin(String toUnload)` is called and passed the name of a plugin, and returns whether it was unloaded successfully. When unloading a plugin, any plugins that depend on it are disabled and then unloaded first (recursively), so that each plugin is unloaded before anything it depends on. Unloading a plugin also removes the commands it registered, and its cached configurations, so any configuration changes it hasn't saved are lost.

To restart a plugin, `reload(String name)` unloads it and loads it again from the same jar file it was originally loaded from. Plugins that depend on it are reloaded too, and anything that was enabled before is enabled again afterward.

### Plugin Loading

Plugins are able to be loaded from files either individually or by loading all plugins in a folder at the same time. Since plugins can have dependencies, these must be resolved. If a plugin is missing any dependencies it cannot load, and neither can any plugins that depend on it, but missing soft dependencies won't prevent loading. The design decision was made to allow circular dependencies, as long as they are loaded together. The solution does require that the plugins play well together some, but if done correctly loops in dependency graphs should be handled.

If a plugin fails to load, any plugins that depend on it are removed too, without being loaded.

### Load order

Plugins load order is randomized. However, if a plugin specifies dependencies or soft dependencies, those will load before it does. Cyclic dependencies are loaded in an arbitrary order, although an attempt is made to follow the order specified by dependencies as much as possible.

Essentially from a technical point of view, any plugins (that have not been discarded yet) are shuffled and then loaded according to a topological sort based on what dependencies (hard or soft) they list, where cycles are turned into Directed Acyclic Graphs by arbitrarily ignoring back edges.

The seed used to shuffle plugins is logged at the debug level. If you find a problem that only happens with some load orders, you can reproduce it by setting the `ikala.plugins.loadOrderSeed` system property to that seed, for example `-Dikala.plugins.loadOrderSeed=12345`.

## Plugin enabling and disabling
Once loaded, plugins can be enabled with the `enable(String name)` method or disabled with the `disable(String name)` method. These are passed a String representing the plugin name to enable or disable. They return booleans based on whether or not the operation was successful.

A plugin can only run while its dependencies are running, so:

* When enabling a plugin, any of its dependencies that are disabled are enabled first (recursively). If a dependency can't be enabled, the plugin isn't either.
* When disabling a plugin, any plugins that depend on it are disabled first (recursively).

By default, plugins are enabled automatically after they are loaded, in load order. This can be turned off with `setEnableOnLoad(false)`, in which case plugins need to be enabled manually.

## Class loading
Each plugin has its own class loader, which looks for classes and resources in this order:

1. The Java platform, so plugins can't replace JDK classes.
2. The [shared libraries](#shared-libraries), so every plugin uses the same copy of them. If the plugin jar also contains a library's classes, they are ignored and a warning is logged.
3. The plugin's own jar, which takes precedence over everything below.
4. The engine and its libraries.
5. The jars of the plugins it lists as `dependencies` or `soft-dependencies`, including any libraries bundled in those jars. Soft dependencies are only visible while they are loaded.

A plugin can't see classes from plugins it doesn't list. This isn't transitive, so if your plugin uses classes from a dependency's dependency, list that plugin as a dependency too.

Plugins can still bundle their own libraries, as long as nothing else needs to share them. If two plugins bundle a class with the same name, each one gets its own copy. Libraries that are used by more than one plugin, or that load native code, should be [shared libraries](#shared-libraries) instead.

Engine code that needs to find any plugin's classes by name can use the thread context class loader, which can see the engine, the shared libraries, and every loaded plugin.

## Shared libraries
Third party libraries that plugins use, like LWJGL or JOML, can be put in the `libs` folder next to the `plugins` folder instead of inside plugin jars. The launcher loads every jar in that folder before loading plugins. They are all loaded by one class loader that sits between the engine and the plugins, so every plugin can see every shared library, and the libraries can see the engine.

Shared libraries are never unloaded, which is what allows plugins that use native code to be reloaded. The JVM only lets one class loader hold a native library, and only releases it once that class loader is garbage collected. If a plugin bundled a library like LWJGL, reloading the plugin would create a new class loader that tries to load the same native library again, and fails with an `UnsatisfiedLinkError` saying it is already loaded in another classloader. Since shared libraries live as long as the Plugin Manager, plugins that use them can be reloaded freely, and libraries are only ever initialized once. That also means any global state in a library, like GLFW being initialized, stays around while plugins are reloaded.

### Naming and versions
Libraries are identified by their jar file name without the version. For example, `lwjgl-glfw-3.4.2.jar` is the `lwjgl-glfw` library. Jars with native code, like `lwjgl-3.4.2-natives-windows.jar`, are tracked separately from the main jar so they don't conflict with it, but are still part of the `lwjgl` library.

Only one version of each library can be loaded, since everything shares it. If a second version shows up, it is skipped with a warning. Jars in a folder are added in file name order, so the same version is used every time. Changing which version of a library is used requires a restart.

### Requiring libraries
Plugins can list the libraries they need in the `libraries` tag of their `plugin.yml`, by name and without versions:

```yaml
libraries: [joml, lwjgl, lwjgl-glfw, lwjgl-opengl]
```

If any of them are missing, the plugin is not loaded and the missing libraries are logged, along with any plugins that depend on it. This is just a check, since plugins can see every shared library whether they list it or not, but it gives a clear error instead of a `NoClassDefFoundError` partway through enabling. Native jars are platform specific, so only list the main library name.

### Adding libraries at runtime
Libraries can be added while the program is running, but not removed.

* `loadAllLibraries(String folder)` adds every jar in a folder that hasn't been added yet. The folder is remembered, and if a plugin being loaded requires a library we don't have, the folders are checked again first. So you can drop a jar in the `libs` folder and then load the plugin that needs it.
* `loadLibrary(File jar)` adds a single jar, and returns `true` if it was added or the same version already was.
* `getLibraryClassLoader()` returns the class loader for shared libraries, which can list the library names that have been added.

The library jars are closed when the Plugin Manager is destroyed.

### Building plugins with shared libraries
Plugins should not include shared libraries in their jar. Plugin builds can collect their libraries, including natives, into a folder for the application to copy into its `libs` folder. For example, with Gradle:

```groovy
configurations {
	library
}

dependencies {
	implementation "org.lwjgl:lwjgl:${lwjglVersion}"
	library "org.lwjgl:lwjgl:${lwjglVersion}"
	library "org.lwjgl:lwjgl:${lwjglVersion}:natives-windows"
}

tasks.register('collectLibraries', Copy) {
	from configurations.library
	into layout.buildDirectory.dir('libraries')
}
```

The application build then copies the output of every plugin's `collectLibraries` task into `libs`.

## Commands
Plugin commands can be registered with the `registerCommand(String command, Consumer<List<String>> callback, String owner)` method, where the owner is the name of the plugin registering it, and unregistered by command with `unregisterCommand(String command)` or by plugin with `unregisterPluginCommands(String owner)`. These commands are Strings that have some behavior associated with them. For example, the Plugin Manager might (does, in EN_US) register commands like `enable`, `reload`, or `help`, as well as `libraries` to list the shared libraries and `loadlibraries` to add any new jars from the `libs` folder. These commands may or may not have arguments, which are passed to the callback.

Command names are case-insensitive, and each command can only be registered once (regardless of arguments or case). A plugin's commands are removed automatically when it is unloaded.

Commands are run by firing a `PluginCommandSent` event with the command and its arguments. If no plugin registered that command, the help text listing all commands is printed instead.

## Events
The plugin system has several events that are fired for use by plugins that find them relevant. The plugin lifecycle events are fired through the plugin manager's event manager. These are:
* `AllPluginsEnabled` - Fired by the launcher once all plugins have been loaded and enabled at startup, when the program should be running normally.
* `PluginCommandSent` - A Plugin Command was sent. This contains the command and associated arguments (if any).
* `PluginDisabled` - A plugin was disabled. Contains the name of the now-disabled plugin.
* `PluginEnabled` - A plugin was enabled. Contains the name of the now-enabled plugin.
* `PluginEvent` - Data sent from one plugin to another in String form. This contains the names of sender, recipient, and the message to transmit. There is no guarantee that only the intended plugin will receive the message.
* `PluginLoaded` - A plugin was loaded (probably currently disabled). Contains the name of the now-loaded plugin.
* `PluginUnloaded` - A plugin was unloaded. Contains the name of the now-unloaded plugin.

Notes:
- It is entirely possible for some listener to, say, listen for `PluginUnloaded` and then load that plugin back into the system. These are to notify plugins of changes to the plugin ecosystem, but just as plugins can respond internally, they can also preform actions that undo whatever caused the event to be fired in the first place (such as enabling a plugin).
- Plugin Commands and Events can also currently be fired by some plugin besides the Plugin Manager, and as such the sender should not strictly be trusted.
