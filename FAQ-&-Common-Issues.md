This page covers any common questions or issues reported. Please check this page before opening a ticket because your question or a fix to your issue might be here!

# **Frequently Asked Questions:**
* For Java 15+ support, why do you require NashornPlus plugin?
  * NashornPlus is required for those Java 15+ because the Nashorn JavaScript engine is no longer shipped by default. This is a solution to that problem and it's just a drag and drop to your server to get working. You can download NashornPlus from [here](https://bitbucket.org/kangarko/nashornplus/downloads). **NOTE: If you're using 1.16 or greater, NahshornPlus isn't required!**
* Can a player's name color be used in DeluxeChat?
  * Yes, you can use the "%player_displayname%" placeholder by going into the DeluxeChat config and setting the "name-color" option in your formats to be '' and replace "name" with the placeholder mentioned.
* Why do in-game commands like `/ucolor listnicknames` and nickname substitution in commands not support all nicknames?
  * Because right now for nicknames, we iterate through player data sections in the data.db file in a special map that expires player entries 30 minutes after they are created (**THIS DOESN'T PURGE DATA IN YOUR DATA FILE OR DATABASE**). This will help the larger servers that use this plugin from crashing due to so many players being stored. **This system is most likely temporarily while I find a better way to iterate through large data.db files!**

# **Common Issues:**
* Chat and name colors do not work and I'm using the EzChat plugin for formatting.
  * **Cause:** This is caused because of potential misconfiguration with EzChat. Make sure you go into EzChat config.yml and set **chat-event-priority** to **MONITOR** and that the **player-name** in each of the formats in formats.yml is set to **{displayName}**. Then, reboot your server, and it should be fixed.
* Name colors do not display in chat!
  * **Cause:** The most common cause for this is for those who have EssentialsX/Essentials, CMI, or another plugin that prevents modification of a user's display name. If this applies to you, make sure to toggle the prevention off. For Essentials users, you'll need to change **change-displayname:** inside its config from `true` to `false`. For CMI users, you'll need to change **Change** under the **DisplayName** inside their config from `true` to `false`. For other plugins that offer this feature, you'll need to find it either through its documentation or elsewhere.
* When a username color is set, the color goes all the way through the chat. If I set the chat color to white, it still has the closing angle bracket colored.
  * **Cause:** This is an issue with a server's chat format plugin's configuration, rather than with UltraColor. This issue is most reported with EssentialsXChat.
  * To fix this if you're using EssentialsXChat, go to the format/s options of the EssentialsXChat section of EssentialsX config, and add a &f or &r before the {MESSAGE} part for your format/s. Then reload EssentialsX.
  * For other chat plugins, please refer to their documentation on configuring their chat system.