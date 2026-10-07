# About
Plugins can have configuration files, which are .yml files that contain settings relevant to the plugin which allow users to configure the way it works. These are stored in the `config` directory for each plugin (`plugins/<plugin name>/config/`), and the default configuration is named `config.yml`.

When plugins start up for the first time, or any time the configuration has been deleted, the system will look for `config.yml` in the root of the plugin's jar (from `src/main/resources` in the normal build setup) and copy it to the config directory. This happens after all the plugins are enabled at startup, or earlier if the plugin asks for its configuration before it is enabled, for example in `onLoad()`. An existing configuration is never overwritten. The default is always read from the plugin's own jar, so a `config.yml` belonging to the engine or another plugin can't be picked up by mistake.

A plugin may have multiple config files. If you want to automatically save additional configs to disk, you can override `Plugin::saveDefaultConfig()` and save configs there using `ConfigManager::saveDefaultConfig`. For example:

```java
@Override
public void saveDefaultConfig() {
    super.saveDefaultConfig();
    ConfigManager.saveDefaultConfig(this, "keybindings.yml");
}
```

# Reading

You can use the `ConfigManager` class to fetch a configuration object for your plugin, with `ConfigManager::loadConfig(pluginName)` for the default configuration, or `ConfigManager::loadConfig(pluginName, configName)` for another one, like `"keybindings.yml"`. If the configuration you requested does not exist, or the file is empty, a blank one will be provided. Otherwise, you will get a `PluginConfig` object that contains all the settings in the .yml file you asked for.

Configurations are cached after they are loaded, so loading the same one again returns the same object, including any changes made to it, even from different threads. `ConfigManager::reloadConfig` reads it from disk again, throwing away changes that haven't been saved. When a plugin is unloaded, its cached configurations are forgotten, so save any changes you want to keep in `onDisable()` or `onUnload()`.

## Keys

Keys are accessed by name, and nested keys are accessed by the full path to the key with dot separators. For example, given this configuration:

```yaml
log-string: 'Hello world!'
standard-settings:
  printMessage: true
  other-string: 'test string'
```

`"log-string"` and `"standard-settings.printMessage"` are valid keys. Since dots separate the parts of a path, keys that contain dots themselves can't be accessed.

## Getting values

Values can be queried using methods like `PluginConfig::getInt`. If a value is missing, set to nothing, or can't be converted to the type you asked for, the default for that type is returned instead, and a warning is logged if it was the wrong type.

| Method                                                                                          | Default      | Accepts                                                       |
|-------------------------------------------------------------------------------------------------|--------------|---------------------------------------------------------------|
| `getBoolean`                                                                                    | `false`      | `true` or `false`                                             |
| `getInt`                                                                                        | `0`          | Whole numbers that fit in an `int`                            |
| `getLong`                                                                                       | `0`          | Whole numbers that fit in a `long`                            |
| `getDouble`                                                                                     | `0`          | Any number                                                    |
| `getString`                                                                                     | `""`         | Strings, and also numbers and booleans, which are converted   |
| `getBooleanList`, `getByteList`, `getShortList`, `getIntList`, `getLongList`, `getDoubleList`   | Empty list   | Lists, where each element is converted like the methods above |
| `getCharacterList`                                                                              | Empty list   | Lists of single characters                                    |
| `getStringList`                                                                                 | Empty list   | Lists, where numbers and booleans are converted to strings    |
| `getList`                                                                                       | Empty list   | Any list, without converting the elements                     |

For example, `getLong` works for `5` even though YAML reads small numbers as integers, and `getString` returns `"5"` for it. In typed lists, elements that can't be converted, such as `300` in a byte list, are left out with a warning. The lists that are returned are read-only copies, so use `PluginConfig::set` to make changes.

`PluginConfig::get` and `PluginConfig::getOrDefault` return a value without converting it. If it isn't the type you expect, you'll get a `ClassCastException` where you use it, so prefer the typed methods where you can. Sections and lists are returned as read-only copies.

## Checking values

You can check for values with these methods. They all return `false` if the value doesn't exist.

* `isPresent` - There is a value at that key, even if it is set to nothing.
* `isBoolean` - The value is `true` or `false`.
* `isInt` - The value is a whole number that fits in an `int`.
* `isLong` - The value is a whole number that fits in a `long`.
* `isDouble` - The value is any number.
* `isString` - The value is a string. Numbers don't count, even though `getString` converts them.
* `isList` - The value is a list.

## Changing values

Values can be updated using `PluginConfig::set(key, value)`. If the sections in the key don't exist yet, they are created, so setting `"more.complex.nested-key"` on an empty configuration creates `more`, `more.complex`, and `more.complex.nested-key`. If part of the key already holds a value instead of a section, that value is replaced by a section, with a warning.

Values passed to `set` are copied, so changing a list or map after setting it doesn't change the configuration. Values should be simple YAML values like strings, numbers, booleans, lists, and maps.

# Writing

If you have modified the configuration at runtime, perhaps to add new values after a plugin upgrade or when settings were changed by a user in the program, you can write the file back to disk. `ConfigManager::saveConfigToDisk(pluginName)` writes the default configuration back to disk, and `ConfigManager::saveConfigToDisk(pluginName, configName)` writes another one. The configuration must have been loaded first. The whole file is replaced, and the file and its folders are created if they don't exist yet.

Note that comments and formatting will be lost.

# Threads

Configurations can be used from several threads at once. `ConfigManager` and `PluginConfig` are thread safe, every thread that loads a configuration gets the same object, and saving writes a snapshot of the configuration, so other threads can keep reading and changing it while it saves.
