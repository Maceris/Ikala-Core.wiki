# Logs
Logs information and warnings. It defaults to the system output streams, but also is capable of outputting logging information to a console or files. Logging info has levels of importance, so what is shown in the output is customizable. Logs are dispatched from a queue using a thread devoted to that purpose.

## Levels
Logs can have different levels, based on significance. You can choose, for example, to only display logs describing program-breaking problems, or to display very fine detail about what is occurring in the program. The logger has a set Logging Level threshold, and any attempted logs that fall below that are ignored and not logged. The levels of logs are as follows (in increasing importance):

* Finest (`FINEST`) - Highly detailed trace messages
* Finer (`FINER`) - Fairly detailed trace messages. By default method calls, returns, or exception throws are traced at this level
* Fine (`FINE`) - Tracing information. Might include minor (recoverable) failures, or messages indicating potential performance problems
* Config (`CONFIG`) - Static configuration messages to assist debugging problems that may be associated with a particular configuration. These might include things such as OS architecture, the screen size, the GUI look-and-feel, etc
* Info (`INFO`) - Informational messages typically written to a console or equivalent. This should only be used for reasonably significant messages that will make sense to end users and system administrators
* Warning (`WARNING`) - Should describe events that will be of interest to end users or system managers, or which indicate potential problems
* Severe (`SEVERE`) - Indicates serious failure. They should describe events that are of considerable importance and which will prevent normal program execution. They should be reasonably intelligible to end users and to system administrators

Other levels that exist, but are for setting logger levels only (that is, no log should have these levels) are:
* All (`ALL`) - All messages are logged
* Off (`OFF`) - No messages will be logged

`FINE`, `FINER`, and `FINEST` are intended for relatively detailed tracing. The exact meaning of the three levels will vary between subsystems, but in general, `FINEST` should be used for the most detailed output, `FINER` for somewhat less detailed output, and `FINE` for the lowest volume (and most important) messages. In general the `FINE` level should be used for information that will be broadly interesting to developers who do not have a specialized interest in the specific subsystem.

The logger attempts to localize the logging levels, but falls back to the all caps English names if there is a problem.

## Events
There is a `Log` Event, that is fired when the logger determines a log should be recorded. It contains the String message to be logged. This is for packages interested in seeing logs, such as a console.

# Logger
The logger handles dispatch of logs. It uses static methods as no instancing is required, and due to the asynchronous nature of programs this is intended to support, it is designed to be safe for multi-threaded use. The logger can be created by the `Logging.create()` method and destroyed using the `Logging.destroy()` method. Status can be checked by calling `isInitialized()`.

Because the core library exports Lombok, the logger can also be set up for a class using an annotation like `@CustomLog(topic = "PluginName")`. This will create a static logger that will automatically log all messages using the prefix supplied.

## Logging info and errors
The `Logging` class has several static methods, one for each logging level. Messages can be logged with `Logging.log(String origin, LogLevel level, String details)` if you need to set the origin, log level, and details yourself. Log messages (if at a sufficient log level) are inserted into a queue for dispatch by an independent thread.

There is also a logger factory, which can provide `Logger` objects that provide utility methods for each log level which know the origin, like `fine(String details)` or `severe(String details)`. If using the `@CustomLog(topic = "PluginName")` annotation on a class, a static Logger will automatically be created for that class and called `log`.

Logs are displayed with level of the log, name provided as the origin of the log, and the contents of the log. By default it follows the format `[LEVEL] <ORIGIN> DETAILS`, but the prefixes (`[`, `<`) and postfixes (`]`, `>`) can be configured in the resource bundle.

## Logging threshold
The logger has a set threshold value which determines what logs are ignored and what logs are dispatched. This can be set by the `Logging.setLogLevel(LogLevel newLevel)` method and checked with the `Logging.getLogLevel()` method.