## About
* The ItemBuilder class allows you to create item stacks in only one line, saving time and clutter put into your plugin.

## Link to class
* [ItemBuilder.java](https://github.com/lokka30/PhantomLib/blob/master/src/main/java/io/github/lokka30/phantomlib/classes/ItemBuilder.java)

## Accessing the Class
* Simply create a new `ItemBuilder` instance when you need it.

## Example usage:
### Create a Bedrock item with a custom displayname `"Bedrock!"`
```
ItemStack bedrockItemStack = new ItemBuilder(Material.BEDROCK).withDisplayName("Bedrock!").buildItemStack();
```

### Create a Player Head item with displayname `"Player Head!"`, skull owner `"Notch"` and amount of `1`
```
ItemStack playerHeadItemStack = new ItemBuilder(Material.PLAYER_HEAD, 1).withDisplayName("Player Head!").withSkullOwner("Notch").buildItemStack();
```

### Work on an existing ItemStack
```
ItemStack newItemStack = new ItemBuilder(oldItemStack).withLore("&7This is a lore line with &bcolour&7!").buildItemStack();
```