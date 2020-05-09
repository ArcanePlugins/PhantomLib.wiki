# UpdateChecker

## About
* This is an asynchronous update checker class taken from the Spigot Wiki which scans Spigot for the latest version of your plugin. You can use it in your `onEnable`, for example, to see if your user is running the latest version of the plugin.

## Credit
* Full credit is given to the editors of the UpdateChecker class on the SpigotMC Wiki. See the link below for more information.

## Recommended
* If you allow toggling of your update checker, please, make it so the method doesn't run at all, instead of not tell you the messages. Of course this isn't required, but for some reason people do this..
* e.g.
  * Good: `I want to run the update checker method! But first, does the config want me to?`
  * Not desirable: `I want to run the update checker! Let me scan... Oh, does the config want me to send the messages out?`

## Link to Spigot Wiki (documentation & more)
* [Link](https://www.spigotmc.org/wiki/creating-an-update-checker-that-checks-for-updates/)