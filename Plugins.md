# Plugins
Plugins are discrete subsystems that interact with each other to make up the server. They can be loaded, unloaded, enabled and disabled all while the program is running. This is similar to how plugin management works on some Linux systems. This can be thought of as a cross between OSGI bundles and plugins in the Bukkit server for the popular game Minecraft. They each have a name (such as "console" or "event-manager"), which follow these naming rules:

* Named something simple that describes what the plugin is and does
* Using 'a'-'z', 'A'-'Z', '0'-'9', '_', and '-'. In regex form that's "^[a-zA-Z0-9_-]+$"
* '-' is used for separating words instead of space

Two plugins may not have the same name. Each plugin has a version, and if there is a name collision trying to load a plugin, and the new plugin has a higher version, the old plugin will be unloaded and the new one loaded in its place. Otherwise the new plugin is not loaded at all.

## Plugin state
Plugins have several states as defined below:

* Loading (`LOADING`) - The plugin is currently in the process of loading into memory.
* Unloading (`UNLOADING`) - The plugin is currently being unloaded from memory, but still partially loaded.
* Enabling (`ENABLING`) - The plugin is loaded but still in the process of enabling.
* Disabling (`DISABLING`) - The plugin is loaded but in the process of disabling.
* Enabled (`ENABLED`) - The plugin is fully enable and running. It can be used and interacted with at this point.
* Disabled (`DISABLED`) - The plugin is fully disabled and inactive, but still loaded in memory.
* Pending removal (`PENDING_REMOVAL`) - Has unloaded itself as much as possible, further unloading will be done outside the plugin.
* Corrupted (`CORRUPTED`) - There was some problem and it is in an unstable or invalid state. If the system cannot fix the problem, it will be removed.
* Not loaded (`NOT_LOADED`) - The plugin is non-existent as far as the manager is aware.
* Discovered (`DISCOVERED`) - The plugin has been discovered, which means the system found it in a file, has loaded data about it, but has yet to check dependencies or start loading it up.
* Dependencies Checking (`DEPS_CHECKING`) - The system is checking dependencies for the plugin, but has not determined whether or not dependencies are satisfied.
* Dependencies Satisfied (`DEPS_SATISFIED`) - The system has checked for dependencies, and confirmed that all dependencies are satisfied. A plugin with no dependencies has all dependencies satisfied. A plugin with all dependencies either being loaded simultaneously or having been loaded previously also has its dependencies satisfied.
* Dependencies Missing (`DEPS_MISSING`) - The plugin has dependencies which no currently loaded plugin, or plugin loaded simultaneously, satisfies. This will be reported and unloaded.

## Plugin class
All plugins need to extend the Plugin abstract class, which provides common methods for allowing code to be run at the appropriate place in the lifecycle by the Plugin Manager. These default methods do nothing but can be overridden in the subclass if you need to do something at any step of the lifecycle. These methods are as follows:

* `Set<Listener> getListeners()`
    * Returns a list of listeners this plugin wants registered.
    * This should return the same set every call.
    * These are registered automatically when the plugin loads.
    * These are unregistered automatically when the plugin unloads.
    * Default method returns an empty list, unless overridden.
* `boolean onDisable()`
    * Called when the plugin is being disabled.
    * Returns `true` on successful disable.
    * Returns `false` if the plugin failed to disable.
    * Default method returns does nothing and returns `true`, unless overridden.
* `boolean onEnable()`
    * Called when the plugin is being enabled.
    * Returns `true` on successful enable.
    * Returns `false` if the plugin failed to enable.
    * Default method returns does nothing and returns `true`, unless overridden.
* `boolean onLoad()`
    * Called when the plugin is being loaded into memory.
    * Returns `true` on successful load.
    * Returns `false` if the plugin failed to load.
    * Default method returns does nothing and returns `true`, unless overridden.
* `boolean onUnload()`
    * Called when the plugin is being unloaded from memory.
    * Returns `true` on successful unload.
    * Returns `false` if the plugin failed to unload.
    * Default method returns does nothing and returns `true`, unless overridden.

## Plugin info (W.I.P.)
Plugins that are imported from .jar files must have a `plugin.yaml` file included in the root of the jar file. 
This file contains several pieces of information necessary to properly load and use the plugin. The tags are below

| Tag               | Type         | Required? | Description                                                                    | Example                                 |
|-------------------|--------------|-----------|--------------------------------------------------------------------------------|-----------------------------------------|
| main-class        | String       | Yes       | The fully qualified name of the class that extends Plugin                      | com.ikalagaming.graphics.GraphicsPlugin |
| name              | String       | Yes       | The unique name of the plugin                                                  | Ikala-Console                           |
| version           | String       | Yes       | The version of the plugin in Semantic Versioning Specification (SemVer) format | 0.1.0                                   |
| authors           | List<String> | No        | A list of authors of the plugin, used to give credit to developers             | [Maceris, Boddypen]                     |
| dependencies      | List<String> | No        | A list of plugins this plugin requires in order to run                         | [example, Second-Example]               |
| description       | String       | No        | The short human-friendly description of what the plugin does                   | A console for viewing logs              |
| soft-dependencies | List<String> | No        | A list of dependencies that are desired but not required to run                | [Ikala-Permissions]                     |

# Plugin Manager
The plugin manager has a single static instance that can be accessed by the static `PluginManager.getInstance()` method. If one has not been created, or was destroyed by the `PluginManager.destroyInstance()` method, one will be created to be returned. Methods exist for checking plugin states and getting plugins by name among other things.

## Plugin loading and unloading (deprecated)
Plugins can be loaded by calling `loadPlugin(Plugin toLoad)` in the manager and passing an instance of an existing plugin. Support for adding plugins (plugins as a jar file) from memory and filename is intended to be added.
To unload a plugin, `unloadPlugin(Plugin toUnload)` is called and passed a plugin instance, or `unloadPlugin(String toUnload)` is called and passed the name of a plugin. These tend to return booleans representing the success or failure of the load/unload.

### Plugin Loading (W.I.P.)

Plugins are able to be loaded from files either individually or by loading all plugins in a folder at the same time. Since plugins can have dependencies, these must be resolved. If a plugin is missing its dependencies, it cannot load. The design decision was made to allow circular dependencies, as long as they are loaded together. The solution does require that the plugins play well together some, but if done correctly loops in dependency graphs should be handled. The general process is as follows:

1. Find all the plugins you want to load (from the plugin folder, etc.)
2. Load all the plugin info for the jars, mark them as `DISCOVERED`.
3. Find leaf plugins, those with no dependencies. Mark all these `DEPS_SATISFIED`. Mark any plugins with dependencies `DEPS_CHECKING`.
4. Resolve simple dependencies. Loop through all plugins once, if all dependencies are satisfied (`DISCOVERED`, loaded/enabled, `DEPS_SATISFIED`, generally existing in the system), mark it as `DEPS_SATISFIED` as well. If a plugin has unsatisfied dependencies, such as something `NOT_LOADED`, mark the plugin as `DEPS_MISSING`. If a plugin does not have missing dependencies, but it has dependencies that are either satisfied (see above) or also `DEPS_CHECKING`, just keep going.
5. Handle loops/clusters. Go through all nodes still `DEPS_CHECKING` and build trees with no back edges to check their dependencies to use in determining if any plugins dependencies are satisfied or not, no matter how messy the dependency graph is.
6. At this point, all plugins should either be `DEPS_SATISFIED` or `DEPS_MISSING`. Report all plugins that are missing dependencies and unload them.
7. All plugins should now be `DEPS_SATISFIED`, so load them all. During the `onLoad()` method, plugins should deal with connecting to plugins that may be in a dependency loop.
8. After all plugins have been loaded, now they can be enabled. At this point problems with loops should have been resolved enough that the plugins can start in any order.

## Plugin enabling and disabling
Once loaded, plugins can be enabled with the `enable` method or disabled with the `disable` method. These are passed either a plugin instance or String representing the plugin name to enable or disable. They return booleans based on whether or not the operation was successful.

## Commands
Plugin commands can be registered to plugins with the `registerCommand(String command, Plugin owner)` method, and unregistered by command or by plugin. These commands are Strings that have some behavior associated with them. For example, the Plugin Manager might (does, in EN_US) register commands like `enable`, `reload`, or `help`. These commands may or may not have arguments, and each command can only be registered to one plugin (regardless of arguments). When a command is sent from one plugin to another, the intended recipient is the owning plugin, and the plugin sending that event is listed in the event, to be checked against permissions (W.I.P.).

## Events
The plugin system has several events that are fired for use by plugins that find them relevant. These are: 
* `PluginCommandSent` - A Plugin Command was sent. This contains the names of sender, recipient, and the command and associated arguments (if any). There is no guarantee that only the intended plugin will receive the message.
* `PluginDisabled` - A plugin was disabled. Contains a pointer to the now-disabled plugin.
* `PluginEnabled` - A plugin was enabled. Contains a pointer to the now-enabled plugin.
* `PluginEvent` - Data sent from one plugin to another in String form. This contains the names of sender, recipient, and the message to transmit. There is no guarantee that only the intended plugin will receive the message.
* `PluginLoaded` - A plugin was loaded (probably currently disabled). Contains a pointer to the now-loaded plugin.
* `PluginUnloaded` - A plugin was loaded. Contains a pointer to the now-unloaded plugin, which might be the only remaining reference to the plugin.

Notes:
- It is entirely possible for some listener to, say, listen for `PluginUnloaded` and then load that plugin back into the system. These are to notify plugins of changes to the plugin ecosystem, but just as plugins can respond internally, they can also preform actions that undo whatever caused the event to be fired in the first place (such as enabling a plugin).
- Plugin Commands and Events can also currently be fired by some plugin besides the Plugin Manager, and as such the sender should not strictly be trusted.