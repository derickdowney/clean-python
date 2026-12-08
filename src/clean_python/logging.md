# Miscellaneous
- Serializing Python data into binary code is called "pickling!"
    - Python "pickles" on one machine and "unpickles" on other machine


# Notes from Logging Basic Tutorial
https://docs.python.org/3/howto/logging.html#logging-basic-tutorial

## Intro
Python has a built in logger.
It also has a "warnings.warn()" feature.
`warnings.warn()` is "alert user that there's something they should fix"
`logger.warn()` is "log issue because there's nothing the user can do to fix this"

## Root vs Logger
Logging directly to `logging` module like `logging.warning('test')` looks like:
```
WARNING:root:test
```

Logging to a `logger` like:
```
logger = logging.getLogger('some name')
logger.warning('test')
```
Looks like:
```
WARNING:some name:test
```


## Objects to Strings
Although all of this shows passes in a "string" directly,
you can also pass in an arbitrary object into a logger,
and it will call that object's `__str__` method.

You can also create a "format string" or "template" helper that
has no runtime overhead and results in similar logging abilities.
LEARN MORE HERE: https://docs.python.org/3/howto/logging-cookbook.html#using-custom-message-objects


## Basic Config
```
import logging
logger = logging.getLogger(__name__)
logging.basicConfig(filename='example.log', encoding='utf-8', level=logging.DEBUG)
```
- `getLogger(__name__)` will name the logger after current file's name
- `basicConfig(..)` will append all logs to that file by default

To overwrite contents of log file instead of append to it:
- `basicConfig(filemode='w')`

## String Formatting
The logger pre-dates f"string"! So you format strings like:
`logging.warning('%s before you %s', 'Look', 'leap!')`

It supports fstrings but tutorial doesn't use them to support legacy programs

Change the root format like:
`logging.basicConfig(format='%(levelname)s:%(message)s')`

Here's everything that can appear in format strings:
https://docs.python.org/3/library/logging.html#logrecord-attributes

To display datetime, use `%(asctime)s`. For example:
```
logging.basicConfig(format='%(asctime)s %(message)s')
logging.warning('test')
```
Will log:
`2026-12-06 04:38:34,412 test'`

Use `datefmt` to customize the date output like:
```
logging.basicConfig(
    format='%(asctime)s %(message)s',
    datefmt='%m/%d/%Y %I:%M:%S %p'
)
```





# Advanced Logging Tutorial
https://docs.python.org/3/howto/logging.html#advanced-logging-tutorial


## Pytest and Root Configuration
A basicConfig at a parent level will override all child basicConfigs.
To force a child's basicConfig, pass in `force=True`
Pytest would not trigger my logging until I set `force=True` because Pytest
silences logs by default (I think...). See about `caplog` at bottom of this doc.


## Logging Components
- "Loggers" exposes the interface that code directly uses
- "Handlers" send the log records to appropriate destinations
- "Filters" finetune which log records to output
- "Formatters" specify layout of log records in final output
- Log event info is passed around as a `LogRecord` instance


## Logger Name
Logger "name" should include namespace hierarchy. For example:
- "scan" is parent namespace
- "scan.text" is child namespace
- "scan.pdf" is child namespace

However doing `getLogger(__name__)` will name it
- "__main__" if it's the main entrypoint called
- the namespace hierarchy if it's not the main entrypoint. Example:
```
WARNING:counter_os.hello:This is a warning
```

`getLogger()` has Logger manager return Logger instance.
Calling getLogger() in multiple places with the same name returns same instance.


## Logging Handlers
Python has handlers that enable sending log messages to:
- sys.stderr stream (this is the default handler if none provided!)
- Files
- HTTP GET/POST locations
- Email via SMTP
- Generic sockets
- Queues
- OS-specific logging mechanisms like `syslog` or Windows NT event log

You can also create your own log destination class.


## Logging Flow
There's a neat diagram of the "logging flow" here:
https://docs.python.org/3/howto/logging.html#logging-flow


## Loggers
Loggers have three jobs. They:
- Expose ability to "log messages" to application code
- Filter "log messages" based on current severity
- Pass "log messages" to all interested log handlers


The most common logger configuration methods are:
- `Logger.setLevel()` which sets lowest-severity message to include
    - If no level is set, it will inherit from parent
    - Root logger has default of "WARNING" 
- `Logger.addHandler()` and `Logger.removeHandler()`
- `Logger.addFilter()` and `Logger.remoteFilter()`


The following `Logger` methods create log messages:
- `debug()`, `info()`, `warning()`, `error()`, `critical()`
- `exception()` is similar to `error()` but dumps stack trace
    - **call this method only from an exception handler!**
- All of these support kwarg and position args. For example:
    - `stack_info=True` will include stack dump in log file
    - `exc_info=True` will include exception info (if there is one)
    - `stacklevel=1` controls which call frame is recorded as origin
        - This is so logger can be in a wrapper and still point to correct frame


## Handlers
Loggers can have **multiple** handlers! An example setup might be:
- All log messages always go into a log file
- Error and higher messages also go to the standard out stream
- Critical messages also go to an email address!


Here's a list of some "useful handlers":
https://docs.python.org/3/howto/logging.html#useful-handlers
Note that the `Handler` class is a Base class.
Only child classes of it should be instantiated.


Handlers has the two configuration methods:
- `setLevel()` specifies lowest-severity message to handle
- `setFormatter()` selects a Formatter object for this handler to use
- `addFilter()` and `removeFilter()` attaches/detaches filter objects

**If no handler is set in hierarchy, it will use `lastResort` handler!**


If you specifically don't want a handler, you can pass in `NullHandler`.
For example, this code...
```
logging.getLogger('foo').addHandler(logging.NullHandler())
```
...will result in `foo` and all child `foo.x` loggers outputting to null handler
It is advised that "library devs" set a `NullHandler` in their library
so that "application devs" can be in control of which Handler to use.


## Formatters
The `Formatter` class has three constructor args:
- `fmt` = how you want the message formatted
- `datefmt` = how you want dates formatted
- `style` = how you want "substitution" to work. There's 3 choices:
    - `%` = default and does `%(<dictionary key>)s`. See keys here:
            https://docs.python.org/3/library/logging.html#logrecord-attributes
    - `{`= use more modern str.format. Learn more:
           https://docs.python.org/3/builtins/stdtypes.html#str.format
    - `$` = use `string.Template.substitute()`. Learn more:
            https://docs.python.org/3/library/string.html#string.Template.substitute


You can change `Formatter.converter` attribute to control how time is formatted


There's also a `BufferingFormatter` which allow you to "batch format" messages:
- `formatHeader()` will add header before the batch
- `formatFooter()` will add footer below the batch


## Logging Configuration
You can configure Logging configuration via:
- Application code called directly
- A "config" file read using `fileConfig()` function
- A "dict" object read using `dictConfig()` function


Since you can populate Python dictionaries very easily that means you can:
- Store your config in `JSON`, populate `dict`, and use `dictConfig()`
- Store your config in `YML`, populate `dict`, and use `dictConfig()`


## Logging Levels
These are the numeric values associated with standard logging levels:
- CRITICAL: 50
- ERROR: 40
- WARNING: 30
- INFO: 20
- DEBUG: 10
- NOTSET: 0


You can create custom "log levels" between these values.
(Otherwise setting to one of these values will overwrite it.)
However custom log levels are discouraged, ESPECIALLY for library devs!


To filter by severity:
- A `Logger` compares its number against incoming message's number
- A `Handler` compares its number against incoming `LogRecord` number


## Filter Objects
If you need more logging filter customization than log level,
you can use a `logging.Filter` object. Learn more here:
https://docs.python.org/3/library/logging.html#logging.Filter


## Exceptions Raised During Logging
`logging` is designed to "swallow exceptions" during production.
(Although `SystemExit` and `KeyboardInterrupt` are never swallowed.)

Handlers check `logging.raiseExceptions` boolean to determine `traceback` print.


## Avoiding Expensive Compute
If you want to avoid an expensive function call that your logger is going to
filter away anyways, then you can instead do `logger.isEnabledFor(...)` first.
```
if logger.isEnabledFor(logging.DEBUG):
    logger.debug('Message with %s, %s', expensive_func1(), expensive_func2())
```


And in extreme cases where `isEnabledFor(...)` is expensive because of the
deeply-nested logging configuration of the program, then you can instead cache
the result of `isEnabledFor()` to a local variable and check that var instead.


# Logging Cookbook
These are example "recipes" of how to configure Logging:
https://docs.python.org/3/howto/logging-cookbook.html#logging-cookbook

Highlights:
- Using root and child loggers within an app

- Capturing logs across multiple threads

- Using multiple handlers and formatters

- Logging to multiple destinations

- Filtering a handler so it only shows logs BETWEEN specific log levels
    - In other words, output "warning" alone, without "error" or "critical"

- Setting up a **logging configuration server!**
    - A separate application can dictate current logging configuration

- Preventing log calls from blocking the thread by using `QueueHandler`
    - `QueueListener` is counterpart to `QueueHandler`
    - `QueueListener` has its own internal thread
    - Efficient because one "listener" can run thread for ALL handlers
    - "It might be best, if any async code is used in an application,
       to use the above approach for logging, so that any blocking
       code runs only in the QueueListener thread."
    - Version 3.14: `QueueListener` can start and stop with `with` statement
        - `with QueueListener(que, handler) as listener:`

- Sending and receiving logging events across a network
    - Uses `SocketHandler` for sending
    - Gives example of Gunicorn server that receives logs

- **`LoggerAdapter`** class
    - This allows you to include contextual information in logging event
    - All context is wrapped in "extra" keyword argument as a dict
    - `Filter` can also inject contextual information into log?

- `ContextVar()` class lets you create info local to each thread

- Add a `Filter` to a `Handler` that totally replaces the `LogRecord`!
    - Just reiterating that `Filter` can also modify `LogRecord`

- To have multiple processes log to a single .log file...
    - Option 1:
        - Send log records to a `SocketHandler`
        - Have a separate process read from the socket and log to file
        - https://docs.python.org/3/howto/logging-cookbook.html#running-a-logging-socket-listener-in-production
    - Option 2:
        - Each thread `multiprocessing.Lock` the file before writing
    - Option 3:
        - Use `Queue` and `QueueHandler`
        - In example:
            - `main()` starts "listener" process
            - starts ten "worker" processes
            - does `w.join()` for all workers
                - This means "block main process until all threads done"
                - Returns "None" when join() is done
            - does `listener.join()`
                - "block main process until listener processes entire queue"
    - Option 4:
        - Using `concurrent.futures.ProcessPoolExecutor`

- Using `RotatingFileHandler` to create new file when old hits certain size
    - Latest log file has no suffix
    - Then suffix .1 to .5+ is newest to oldest
    - Use `rotator` and `namer` to customize rotation process such as:
        - Use a different suffix
        - Auto-zip up each log after rotating to a new one

- Creating helper class to auto create `str.format()` or `string.Template`

- Customize `LogRecord` via `setLogRecordFactory` and `getLogRecordFactory`
    - However, changing this may cause run-time overhead
    - `Filter` should be first choice, but this is another option

- Create subclasses of `QueueHandler`, such as a `ZeroMQSocketHandler`
    - Extend off `QueueHandler` and override `def enqueue`
    - Also extend off `QueueListener` and create `ZeroMQSocketListener`

- Example of "dictionary-based configuration" taken from Django:
    - https://docs.python.org/3/howto/logging-cookbook.html#running-a-logging-socket-listener-in-production

- Using different configs for different multi-processes

- Inserting a Byte Order Mark into `SysLogHandler` to be RFC 5424 compliant

- Custom "json encoding of log info" so it is machine parseable

- Customizing handlers/filters with `dictConfig()`
    - You can pass a handler factory function into a Python dictionary config
    - This means you can do pre-work BEFORE creating the actual handler
      such as running the `chown` change ownership function on log file
    - `dictConfig` accepts:
        - actual function passed into dictionary:
            '()': owned_file_handler,
        - external object reference to function's location:
            '()': 'ext://project.util.owned_file_handler',
                module is named "project.util" in this situation
            Learn more: https://docs.python.org/3/library/logging.config.html#logging-config-dict-externalobj
    - You can configure `Filter` classes with `dictConfig()` too

- Customized exception formatting

- "Speaking logging messages" using text-to-speech (TTS) functionality

- Buffering logging messages and outputting them conditionally
    - Accrue logs into a `logging.handlers.MemoryHandler` then
      "flush" the buffered events after it reaches a certain capacity

- Sending logging messages to email, with buffering
    - Subclass the `BufferingHandler` and override the `flush` function

- Override `Formatter.converter` to use UTC time instead of local time

- Customizing logging **from within a `with` block!!!**
    - Create a `class LoggingContext:`
    - Call it with `with LoggingContext(logger, level=logging.DEBUG):`

- "A CLI Application starter template"

- "A Qt GUI for logging"

- "Logging to syslog with RFC5424 support"
    - 2009 proposal describing "syslog protocol... to convey event notififcation messages"
    - Python's native `SysLogHandler` works with old version of syslog
    - You will need to update `SysLogHandler` to 2009 protocol, if you want it

- Treat a logger like an output stream
    - 3rd-party API can "write" to a Logger
    - The logger can simulate being a "file writer" even though it's not
- How to uniformly handle newlines in logging output

- List of patterns to avoid
    - Opening the same log file multiple times
        - Logging output can be jumbled together
        - An attempt to delete the file may silently fail
    - Using loggers as attributes or passing them as parameters
        - No need to since there's the `getLogger()`
          which communicates to the runtime's "logger manager"
    - Library devs adding Handlers to their code
        - All libraries should just use a `NullHandler` instance
        - All handlers, formatters, and filters are app dev responsibility
    - Creating a lot of loggers
        - Loggers are singletons and never freed during script execution
        - Creating loggers per module is fine. But don't overdo it.





# Pytest and `caplog` Fixture
Pass a `caplog` parameter into a pytest test_ function:
https://docs.pytest.org/en/stable/how-to/logging.html#caplog-fixture

Note that `caplog` only captures Warning and above by default,
so you must do `caplog.set_level(logging.DEBUG)` if you want DEBUG and above.

Here's an example of the type of info available from `caplog` and `LogRecord`.
Imagine I have this logger capturing info and some context:
```
logger.info(
    "Create info log",
    extra={"context": {"title": "someTitle", "project_id": "someProject"}},
)
```

Then when I run this test:
```
def test_CounterDecrementUseCase_execute_log_success_result(caplog):
    caplog.set_level(logging.DEBUG)
    ... execute function with logger in it ...
    print(f"{caplog.messages=}\n")
    print(f"{caplog.text=}\n")
    print(f"{caplog.records=}\n")
    print(f"{caplog.record_tuples=}\n")
    print(f"{caplog.handler=}\n")

```

The print statements above output:
```
caplog.messages=['Create info log']

caplog.text='INFO     counter_os.application.use_cases.counter_decrement_use_case:counter_decrement_use_case.py:19 Create info log\n'

caplog.records=[<LogRecord: counter_os.application.use_cases.counter_decrement_use_case, 20, /Users/derick/projects/counter-os/src/counter_os/application/use_cases/counter_decrement_use_case.py, 19, "Create info log">]

caplog.record_tuples=[('counter_os.application.use_cases.counter_decrement_use_case', 20, 'Create info log')]

caplog.handler=<LogCaptureHandler (DEBUG)>

```


## LogRecord 'extra' attributes and `__dict__`

### __dict__ Special Method
Python objects generally have a `__dict__` special method.
If you print the `__dict__`, it will print all attributes on the class.
Example:
```
class Person:
    def __init__(self, name):
        self.name = name

person = Person("Derick")
print(person.__dict__)       # prints out: {'name': 'Derick'}
```

Adding any new entry to `__dict__` effectively adds an attribute to Python object:
```
person.__dict__["age"] = 36
print(person.age)            # prints out: 36
print(person.__dict__)       # prints out: {'name': 'Derick', 'age': 36}
```


### "extra" attributes on LogRecord
Python's `makeRecord` function automatically loops through all entries in the
`extra` argument, and appends them to the `__dict__` like this:
```
if extra is not None:
    for key in extra:
        if (key in ["message", "asctime"]) or (key in rv.__dict__):
            raise KeyError("Attempt to overwrite %r in LogRecord" % key)
        record_value.__dict__[key] = extra[key]
return record_value
```

Therefore when you log a record like this:
```
logger.info(
    "Create info log",
    extra={"context": {"title": "someTitle", "project_id": "someProject"}},
)
```

You can then just access the extra information as standard attributes like:
```
print(f"{l.context=}")
print(f"{l.context["title"]=}")
print(f"{l.context["project_id"]=}")
```
Which prints out:
```
l.context={'title': 'someTitle', 'project_id': 'someProject'}
l.context["title"]='someTitle'
l.context["project_id"]='someProject'
```

Note how "extra" arg included **all of the `context` as a single dictionary.**
This is why you need to do `l.context["title"]` instead of `l.context.title`.
I imagine you would need to do recursive __dict__ adding in makeRecord to
make the `title` accessible as an attribute in the `context` attribute.



## LogRecord other standard attributes
Here's more attributes you can grab from `LogRecord` instances:
https://docs.python.org/3/library/logging.html#logrecord-attributes
(Some listed on this doc don't work; I did a "go to defintion" on `LogRecord`)


Print statements:
```
        print(f"{l=}")
        print(type(l))
        print(f"{l.name=}")
        print(f"{l.msg=}")
        print(f"{l.args=} {type(l.args)=}")
        print(f"{l.levelname=}")
        print(f"{l.levelno=}")
        print(f"{l.pathname=}")
        print(f"{l.filename=}")
        print(f"{l.module=}")
        print(f"{l.exc_info=}")
        print(f"{l.exc_text=}")
        print(f"{l.stack_info=}")
        print(f"{l.lineno=}")
        print(f"{l.funcName=}")
        print(f"{l.created=}")
        print(f"{l.msecs=}")
        print(f"{l.relativeCreated=}")
        print(f"{l.thread=}")
        print(f"{l.threadName=}")
        print(f"{l.processName=}")
        print(f"{l.process=}")
        print(f"{l.taskName=}")
```


Outputs:
```
l=<LogRecord: counter_os.application.use_cases.counter_decrement_use_case, 20, /Users/deri
ck/projects/counter-os/src/counter_os/application/use_cases/counter_decrement_use_case.py,
 19, "Create info log">
<class 'logging.LogRecord'>
l.name='counter_os.application.use_cases.counter_decrement_use_case'
l.msg='Create info log'
l.args=() type(l.args)=<class 'tuple'>
l.levelname='INFO'
l.levelno=20
l.pathname='/Users/derick/projects/counter-os/src/counter_os/application/use_cases/counter
_decrement_use_case.py'
l.filename='counter_decrement_use_case.py'
l.module='counter_decrement_use_case'
l.exc_info=None
l.exc_text=None
l.stack_info=None
l.lineno=19
l.funcName='execute'
l.created=1796731011.037268
l.msecs=37.0
l.relativeCreated=122.128
l.thread=8633717504
l.threadName='MainThread'
l.processName='MainProcess'
l.process=70247
l.taskName=None
```
