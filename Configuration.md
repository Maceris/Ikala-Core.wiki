# About
Plugins can have configuration files, which are .yml files that contain settings relevant to the plugin which allow users to configure the way it works. These are stored in the `config` directory for each plugin, and the default configuration is named `config.yml`.

When plugins start up for the first time, or any time the configuration has been deleted, the system will look for `config.yml` in the jar (from src/test/resources in the normal build setup) and copy it to the config directory.

A plugin may have multiple config files. If you want to automatically save additional configs to disk, you can override `Plugin::saveDefaultConfig()` and save configs there using `ConfigManager::saveDefaultConfig` or .

# Reading

You can use the `ConfigManager` class to fetch a configuration object for your plugin from disk. If the configuration you requested does not exist, a blank one will be provided. Otherwise, you will get a `PluginConfig` object that contains all the settings in the .yml file you asked for.

Values can be queried using methods like `PluginConfig::getInt`, checked for with methods like `PluginConfig::isBoolean`, or updated using `PluginConfig::set`.

# Writing

If you have modified the configuration at runtime, perhaps to add new values after a plugin upgrade or when settings were changed by a user in the program, you can write the file back to disk. The `ConfigManager::saveConfigToDisk` method will write the contents back to disk. Note that comments and formatting will be lost.