#Utility Classes
There are several utility classes and methods in the library that provide some common functionalities for convenience.
##Array operations
The `ArrayOperations.convertToString(Object[] array)` method converts an array to a nicely formatted string (e.g. `[1,2,3]` or `["TX", "OK", "ND"]`). This uses the objects `toString()` method, which may or may not be pretty depending on if it is overridden or not.
##File operations
The `FileUtils` class has several file-related static methods, that take some of the boilerplate out of file access and permissions. These are:
* `createFile(String path, String filename)` - Creates a file in the given path, returns a boolean representing success.
* `createFolder(String path)` - Creates a folder specified by the path, returns a boolean representing success.
* `deleteFile(String path)` - Deletes a file specified by the path, returns a boolean representing success.
* `deleteFolder(String path)` - Deletes a folder specified by the path, returns a boolean representing success.
* `fileExists(String path)` - Returns true if the file exists and the security manager lets you read it.
* `getFile(String path)` - Returns a reference to the requested file. The file may be null, and no permissions are guaranteed.

##Resource loading
The `SafeResourceLoader` class has a couple static methods for loading strings from resource files. These are `getString(String name, ResourceBundle from, String fallback)` and `getString(String name, String from, String fallback)`. These take in the name of a string as it would appear unlocalized in a resource bundle, either a specific bundle or the base name of a bundle, and a fallback string. 

The `from` String is defined as the baseName parameter for `java.util.ResourceBundle.getBundle(String baseName, Locale locale)`, where `locale` is the current/default locale in the `Localization` class.

If the resource bundle could not be opened, locale or resource name could not be found, or some other error occurs, the fallback string is returned. If all goes right, the localized form of the resource string is returned.

##Name Registry
The `NameRegistry` class does not really fit into any other package, but provides a useful function. It maps names (Strings) to a list of numbers (`IntegerTree`) representing ID's. This is used for a list of things that all need unique names, but only know a base name. It takes the basic name (such as "House") in the `registerName(String baseName)` method, generates, registers and returns a unique name based on that name and a unique ID generated sequentially (such as "House-0"). You can also remove individual names (`unregisterName(String fullName)`), remove all unique versions of a base name (`clear(String baseName)`), get the next ID that would be generated for a given name (`getNextID(String baseName)`), or check if a unique name is registered (`contains(String fullName)`).

##Miscellaneous
Other methods or classes available are:
* `BinaryTree` class (An AVL tree, for a generic `T` such that `<T extends Comparable<T>>`)
* `IntegerTree` class (Binary Tree of Integers). Has a method for finding the smallest number that is not in the list.
* `StringOperations` class that contains methods for counting occurrences of characters or sub-strings in a given string.
