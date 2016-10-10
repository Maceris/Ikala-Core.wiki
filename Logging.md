Logs information and warnings. It defaults to the system output streams, but also is capable of outputting logging information to a console or files. Logging info has levels of importance, so what is shown in the output is customizable. Logs are dispatched from a queue using a thread devoted to that purpose.

##Logs


##Levels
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

##Logging info and errors