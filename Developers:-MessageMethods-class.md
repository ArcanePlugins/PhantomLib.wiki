# MessageMethods

## About
* MessageMethods allows you to easily colour code translate your message or prefix it

## Link to Class
* [MessageMethods.java](https://github.com/lokka30/PhantomLib/blob/master/src/main/java/io/github/lokka30/phantomlib/classes/MessageMethods.java)

## Accessing the Class
* PhantomLib already stores an instance of MessageMethods if you wish to access the class from there. Simply use `PhantomLib.getMessageMethods();`.
* Otherwise, you can store an instance of MessageMethods.

## Example Usage
```
MessageMethods messageMethods;
Player player;

player.sendMessage(messageMethods.colorize("&bColours!"));
player.sendMessage(messageMethods.prefix("&bPrefix: &7", "Message here!"));
```

## Methods
### Method: colorize(String)
```
/**
     * This method will translate colour codes (e.g. &a) in the specified message.
     *
     * @param msg the message which should have colour codes translated
     * @return the translated string
     */
    public String colorize(final String msg)
```

### Method: prefix(String, String)
```
/**
     * This method will join a prefix and message together and return a chat color translated string.
     *
     * @param prefix the prefix string
     * @param msg    the message string
     * @return the colorized string of the prefix and msg joined together
     */
    public String prefix(final String prefix, final String msg)
```