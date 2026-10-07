# Scripts

Scripts are a single file (or string), with exactly one script per file. There are no classes, methods, or memory allocations (in terms of `new`) in the scripts. Other than that, the syntax and usage is very similar to Java.

They can be run using `ScriptManager.runScript(String script)` or `ScriptManager.runScript(File script)`.

# Language
## Blocks

Blocks can be places essentially anywhere, like in Java. Most conditionals and loops use blocks, but you can just have loose blocks in the code for whatever reason.

```
if (true) {
   // this is a block
}

{ /* let's put an extra block here */ }
```

## Casting

Casting is done like `(desired type) expression`, for example `(string) 14`. This is only possible for primitive (to the scripting language) types.

Rules for casting to each type:

* `int` - Numbers are cast using java explicit casting. `true` booleans are 1, `false` are 0. Strings are parsed to an integer, but if that fails then the value is set to 0.
* `char` - Numbers are cast using java explicit casting. `true` booleans are 1.0, `false` are 0.0. Strings are parsed to an integer, then cast to a character, but if that fails then the value is set to 0.
* `double` - Numbers are cast using java explicit casting. `true` booleans are 1.0, `false` are 0.0. Strings are parsed to an integer, but if that fails then the value is set to 0.0.
* `boolean` - For numbers, 0 is considered false, and anything else is considered true. For strings, empty strings and null are false, everything else is true.
* `string` - All values are converted directly to a string using their default formatting.

## Conditionals

We have if/else and ternaries.

```
if (x == 1) {

}
else if (x == 2) {

}
else {

}
```

For ternaries, it's `boolean ? <value if true> : <value if false>`. For example

```
boolean b = true;
int x = b ? 2 : 3; // results in a value of 2
```

Ternaries do not allow `null` for both values, though you may use it for one. This is to avoid too much type information being lost, and it is also redundant.

## Do While Loop

```
do {
  // contents
} while (condition);
```

## Expressions

### Arithmetic

We have the arithmetic operators `+` (binary and prefix), `-` (binary and prefix), `*`, `/`, `%`, `++` (prefix and suffix), and `--` (prefix and suffix). If we can calculate the result of an expression at compile time, we will and replace the expression with a constant.

The `++` and `--` operators are only valid for numeric variables.

### Assignment

We have the assignment operators `=`, `+=`, `-=`, `*=`, `/=`, and `%=`.

### Equality

We have the equality operators `==`, and `!=`.

### Logical

We have the logical operators `!`, `||`, and `&&`. If we can calculate the result of or simplify an expression at compile time, we will. We don't short circuit, however part of an expression could be optimized out. For example, expressions like `true && x` will be replaced with `x`, and something like `x || true` would be replaced by `true`, so x is never evaluated.

### Relational

we have the relational operators `<`, `<=`, `>`, and `>=`. If we can calculate the result of or simplify an expression at compile time, we will. Expressions comparing the same variable, like `x <= x`, and expressions comparing constants of the same type will be simplified to constants.

## Flow Control
### Break

Any loop or switch statement can have a `break;` that will exit the loop. We do not have labeled breaks, but we do have arbitrary goto so these are not required.

### Continue

Any loop or switch statement can have a `continue;` that will skip the rest of the loop body.

### Exit

At any point you can use the `exit;` instruction to end execution of the script.

## For Loop

```
for (/* initializer */; /* conditional */; /* increment */) {}
// You can have a comma separated list of statement expressions too
for (int i = 0; i < 10; i++, x+= 10) {}
```
## Labels

You can place labels anywhere statements go, in the format `name_here:`, where name_here is any valid identifier. Label names start with a letter, and can contain letters, numbers, and underscores.

### goto

We use `goto` in order to jump to a label, in the format `goto labelname;`. Execution will immediately jump to the statement following the label. This follows rules like C++, in that you cannot jump past initialization (including declarations) of a variable. You can still jump into a block if you don't skip any declarations, or backwards over a declaration so it runs again.

```
TRY_AGAIN:

if (x < 2) {
  goto TRY_AGAIN;
} else {
  goto elsewhere;
}
// ...
elsewhere:

```

## Method calls

Any `public static` method that has been registered with the `ScriptManager` (`ScriptManager.registerClass(class)`) can be called from the script using it's name. Additionally any public methods on an object can be called on that object. Should we fail to find the method you tried to call, the script will halt since we can no longer guarantee it has a reasonable state going forward.

There are a couple special methods that are reserved, `yield()` and `yield(String tag)`. These are used to yield (stop) execution of the script until something else in the main program resumes them using `ScriptManager.resume()` and `ScriptManager.resume(String tag)` respectively. 

Anything that calls `yield()` will act as if execution returned normally from a void method, but will not continue to execute until `ScriptManager.resume()` is called. Using a tag behaves similarly, but only resumes when the same tag is resumed. Multiple scripts may yield on the same (or lack of) tag, and will all resume at the same time. 

So if we call `yield("Dialogue")` from a script, it will stop executing until something calls `ScriptManager.resume("Dialogue")`. This allows us to do things like set up a dialogue window in a script, then show it and wait indefinitely for the player to make a choice on the UI, then immediately resume executing the script once an option is selected.

```
ExampleObject obj = getExampleObject();
obj.setAge(45);
```

## Switch

Switch statements have fall-through unless break statements are used. There may not be more than 1 default case, and all of the cases must match the type of expression exactly. For example, we cannot have a double expression but integer cases.

If you need to call a method to switch on, you should store it in a variable and then switch on the variable, so that the program is clear what type the response is expected to be.

```
switch (x) {
  case 1:
    break;
  case 2:
    // fall through
  case 3:
    doSomething();
  default:
    break;
}
```

## Types

There are 5 primitive types. These types are:

* int
* char
* double
* boolean
* string

## Variables

Variables can be created with any primitive type or reference type, and there are array versions of both. You can just declare a variable, or declare and initialize it. Variable names start with a letter, and can contain letters, numbers, and underscores.

Reference types can be any identifier, as this is more of a reference for the programmer than actual Java types. Array types can have an arbitrary number of indices and are only for reference, as we cannot index into arrays in the scripts.

If we say `Player player;`, that is a valid declaration but player will be considered a generic object internally. If we say `Player player = getPlayer();`, and that method returns a real object, we will remember the actual runtime type if possible.

You can initialize a numerical type with any type that will automatically be cast to that type, but doing something like assigning an int to a char requires an explicit cast.

Variables may be marked `final`, but this is currently ignored.

Examples:

```
int x;
double y = 1.0;
char a = 'a', b = 'x', c = 'd';
string test = "testing";
boolean b = 1 > 2 || false
int[][][][] numbers;
java.lang.Boolean pathName;
```

## While Loop

```
while (condition) {
}
```