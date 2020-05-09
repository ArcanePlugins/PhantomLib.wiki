The CommandRegister class contains a method to register a command only if the command is not null. It will return a boolean indicating if the command was successfully registered or not.

**Optional, but recommended:** PhantomLib already stores an instance of CommandRegister, you can access it with `PhantomLib.getCommandRegister();`.

Method javadoc:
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