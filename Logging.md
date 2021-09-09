# Logger
Logging is done with SLF4J using log4j2 bindings. Because the core library exports Lombok, a logger can be set up for a class using the `@Slf4j` annotation. This will create a static logger called `log`.

See also:
* [slf4j manual](http://www.slf4j.org/manual.html)
* [Lombok log annotation](https://projectlombok.org/features/log)
* [Configuring log4j 2](https://logging.apache.org/log4j/2.x/manual/configuration.html)
