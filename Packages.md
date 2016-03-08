##Packages
Packages are discreet subsystems that interact with each other to make up the server. They can be loaded, unloaded, enabled and disabled all while the program is running. This is similar to how package management works on some Linux systems. They each have a name (such as "console" or "event-manager"), which follow these naming rules:
* Named something simple that describes what the package is and does
* All lower case, using 'a'-'z', '0'-'9', and '-'
* '-' is used for separating words instead of space
Two packages may not have the same name. Each package has a version, and if there is a name collision trying to load a package, and the new package has a higher version, the old package will be unloaded and the new one loaded in its place. Otherwise the new package is not loaded at all.

##Package management

##Package info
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
