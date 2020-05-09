# CommandRegister

## About
* The CommandRegister class contains a method to register a command only if the command is not null.
* The `registerCommand` method will return a boolean indicating if the command was successfully registered or not.

## Link to Class
[CommandRegister.class](https://github.com/lokka30/PhantomLib/blob/master/src/main/java/io/github/lokka30/phantomlib/classes/CommandRegister.java)

## Accessing the class
* **Optional, but recommended:** PhantomLib already stores an instance of CommandRegister, you can access it with `PhantomLib.getCommandRegister();`.
* Else, create a new instance of it.

## Example Usage
Example below is assuming you are running the method in your plugin's main class OR have an instance of such
```
PhantomLib phantomLib = Bukkit.getServer().getPluginManager().getPlugin("PhantomLib);
CommandRegister commandRegister = phantomLib.getCommandRegister();

if(commandRegister.registerCommand(this, "rules", new RulesCommand(this))) {
  // Command was registered successfuly
} else {
  // Command was unable to be registered
  // Plugin.yml missing the command?
}
```

## Method Javadoc
```
/**
     * Registers a command, first ensuring that it exists before setting its executor
     *
     * @param plugin          the JavaPlugin class that will register the command
     * @param label           the name of the command (without the starting slash)
     * @param commandExecutor the command executor class which will handle the command
     * @return boolean - if the command executor was successfuly registered
     */
    public boolean registerCommand(final JavaPlugin plugin, final String label, final CommandExecutor commandExecutor)
```