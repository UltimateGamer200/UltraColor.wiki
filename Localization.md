Want to change messages in the plugin such as the reload message? This is the section to help you out!

We currently support a couple of languages you can translate messages into and we plan to add more as time goes on. 

**Available Localizations:**
* English (en)
* Spanish (es)
* German (de)
* Italian (it)

***

# Changing Localization:
By default, the localization is set to _English (en)_. Changing the localization is just a simple process!:

1. Go to the settings.yml and find the Locale key and change it to the locale to any of the four available.
![LocaleKey](https://i.imgur.com/gWmakt2.png)


2. Reload the plugin with /ucolor reload.

3. Check the localization/ folder and see if it’s updated with any new messages file (example image below).
![LocalizationExample](https://i.imgur.com/uEBzyyE.png)


4. Modify the file to your needs.
![LocalizationExample2](https://i.imgur.com/sZGDlqo.png)


***

# Making Your Own Localization:
You can create your own localization. If you make a unique localization, you’re welcome to send it to me to receive credit!

This process is similar to updating your localization, except for some changes. To avoid potential data loss, you are recommended to shut down your server when manipulating files. For example, let’s make a French localization.

1. Make a copy of a previous messages_x.yml file and add it to the localization/ folder. Rename it to the locale you want to add (example: messages_fr.yml for French localization).

![FrenchLocale](https://i.imgur.com/7gh8NJp.png)

2. Modify the new copy of the file to your needs.

3. Change the Locale key in your settings.yml to the new locale you made (in this example, **Locale** would be from _en_ to _fr_).

4. Start the server back up.