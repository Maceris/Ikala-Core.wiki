# Scripts

Scripts are a single file (or string), with exactly one script per file. There are no classes, methods, or memory allocations (in terms of `new`) in the scripts. Other than that, the syntax and usage is very similar to Java.

# Language
## Blocks
## Casting

Casting is done like `(desired type) expression`, for example `(string) 14`. This is only possible for primitive (to the scripting language) types.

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