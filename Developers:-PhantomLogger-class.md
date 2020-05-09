# PhantomLogger

## About
* PhantomLogger provides a better way to log your messages to console

## Link to Class
* [PhantomLogger.java](https://github.com/lokka30/PhantomLib/blob/master/src/main/java/io/github/lokka30/phantomlib/classes/PhantomLogger.java)

## Accessing the Class
* `PhantomLib.java` already stores an instance of this class if you want to access it from there.
* Otherwise you can create your own instance of PhantomLogger.

## Example Usage
### Log a message without a prefix
```
PhantomLogger.log(LogLevel.INFO, "&bHi!");
```

### Log a message with a prefix
```
PhantomLogger.log(LogLevel.SEVERE, "&cWARNING PREFIX: &7", "This is a warning!");
```

## Methods
```
/**
     * This method will log a message to the console.
     *
     * @param logLevel the LogLevel enum determining the severity of the logged message
     * @param msg      the message which should be sent in the log
     */
    public void log(final LogLevel logLevel, String msg)
```

```
/**
     * This method will log a message to the console
     *
     * @param logLevel
     * @param prefix
     * @param msg
     */
    public void log(final LogLevel logLevel, final String prefix, final String msg)
```

## LogLevel Enum
* This enum is used to determine the severity of the message.
* Values allowed are `INFO`, `WARNING` and `SEVERE`.
* [LogLevel.java](https://github.com/lokka30/PhantomLib/blob/master/src/main/java/io/github/lokka30/phantomlib/enums/LogLevel.java)