Updating the plugin is also similar to the installation. Simply replace the old plugin jar with the new plugin jar in your **plugins/ folder**. Also, make sure you read the changelog for the update as it may contain important changes. 

When the plugin updates, any changes to the settings.yml and messages.yml files are automatically updated and are logged to the console so you can see what’s changed.

![settings.yml update log](https://i.imgur.com/1Jbrxp5.png)

**Those using versions 1.0.5 or below:** Comments with # are removed when these files update. This is managed by Bukkit and I can’t do anything to fix this. If you don’t want the # comments removed, take a look at the config changes provided in the update’s description and how to manually add them in.

**Those using versions 1.0.6+ (or those updating from lower versions to 1.0.6+):** An attempt is made to save # comments when these files update. So when updating, you may just install the new jar, reboot the server, and let the plugin update the files automatically for you, while keeping # comments.

