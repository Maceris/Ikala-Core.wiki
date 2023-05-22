# Scripts

Scripts are a single file (or string), with exactly one script per file. There are no classes, methods, or memory allocations (in terms of `new`) in the scripts. Other than that, the syntax and usage is very similar to Java.

# Language
## Blocks
## Casting

Casting is done like `(desired type) expression`, for example `(string) 14`. This is only possible for primitive (to the scripting language) types.

Rules for casting to each type:

* `int` - Numbers are cast using java explicit casting. `true` booleans are 1, `false` are 0. Strings are parsed to an integer, but if that fails then the value is set to 0.
* `char` - Numbers are cast using java explicit casting. `true` booleans are 1.0, `false` are 0.0. Strings are parsed to an integer, then cast to a character, but if that fails then the value is set to 0.
* `double` - Numbers are cast using java explicit casting. `true` booleans are 1.0, `false` are 0.0. Strings are parsed to an integer, but if that fails then the value is set to 0.0.
* `boolean` - For numbers, 0 is considered false, and anything else is considered true. For strings, empty strings and null are false, everything else is true.
* `string` - All values are converted directly to a string using their default formatting.

## Conditionals
## Do While Loop
## Expressions
### Assignment
### Conditional
### Logical
### Mathematical
### Relational
## Flow Control
### Break
### Continue
### Exit
## For Loop
## Labels
### goto
## Switch
## Types

There are 5 primitive types. These types are:

* int
* char
* double
* boolean
* string

## Variables

Variables can be created with any primitive type or reference type, and there are array versions of both. You can just declare a variable, or initialize it.

Reference types can be any identifier, as this is more of a reference for the programmer than actual Java types. Array types can have an arbitrary number of indices and are only for reference, as we cannot index into arrays in the scripts.

If we say `Player player;`, that is a valid declaration but player will be considered a generic object internally. If we say `Player player = getPlayer();`, and that method returns a real object, we will remember the actual runtime type if possible.

Examples:

```
int x;
double y = 1.0;
char a = 1, b = 2, c = 'd';
string test = "testing";
boolean b = 1 > 2 || false
int[][][][] numbers;
java.lang.Boolean pathName;
```


## While Loop