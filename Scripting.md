# Scripts

Scripts are a single file (or string), with exactly one script per file. There are no classes, methods, or memory allocations (in terms of `new`) in the scripts. Other than that, the syntax and usage is very similar to Java.

# Language
## Accesses
### Array

Arrays can be accessed and modified using the bracket notation, and are zero-indexed. If we have a variable `int[] ages` then we can do things like `int x = ages[0]`, or `ages[3] = 20`.

### Object Member

Any reference type can have its fields accessed as you would in Java. So you can write `player.x` to access the member variable `x` of the `player` object. This is done using reflection, so if that field does not exist in the object or there are type errors reading from or writing to a variable, the script will fail to do so.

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

In addition to these, you may also have reference types, and any primitive or reference types also have array versions. Reference types can be any identifier, as this is more of a reference for the programmer than actual Java types. For example, `Player[]` and `int[][][]` are valid types, but internally `Player` is considered a generic Object.

## Variables
## While Loop