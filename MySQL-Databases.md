Are you using UltraColor on a network and want it to synchronize data across your whole network? Well, you came to the right place! MySQL Databases allow for this to happen. So one player's chat color, for instance, on one server can be the same on another server if they are both connected to the same database! For this feature to work, you'll need:
* Access to use MySQL databases either by your hosting provider or your local machine.
* Two or more Spigot/Paper servers using UltraColor.

You can enable this feature via the settings.yml file in the Database section for each of your server/s and configure the database information based on the database you created. When you got the feature setup for all of the server/s you want to sync data from, you'll need to reboot your server/s. The below image illustrates what MySQL connections would look like.

![MySQL Connection](https://i.imgur.com/vFk52gi.png)

And you're done! When the database connects for the first time, it may take longer since we're creating all the tables we need to store a player's data, but it should be loading quicker after that.

**IMPORTANT:** This feature is only available for those who use UltraColor versions 1.1.5 or over!
