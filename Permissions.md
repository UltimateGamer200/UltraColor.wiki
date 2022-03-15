This page explains all the permissions the plugin has to offer. If you need permission plugin recommendations, we recommend LuckPerms (https://www.spigotmc.org/resources/luckperms.28140/).

**Tip:** If you’re an operator and don’t want some permissions, add the permission/s in as a negative in your permissions plugin (Example: /lp user CoolGuy822 permission set ultracolor.name.9 false).

Another cool feature is that you can see the required permission in the error message of a command you don’t have access to.
![Invalid Permission](https://i.imgur.com/5yG8cfV.png)

**Tip:** You can see all permissions for the plugin in-game by using the `/ucolor perms` command (permission is: **ultracolor.command.permissions**)! This command is offered as it may become harder to maintain this page!

***

# /ucolor commands:
* /ucolor reload
  * **Permission:** ultracolor.admin.reload
* /ucolor resetcolor {player}
  * **Permission:** ultracolor.command.resetcolor
* /ucolor setchatcolor {color} {format}
  * **Permission:** ultracolor.command.chatcolor
* /ucolor setnamecolor {color} {format}
  * **Permission:** ultracolor.command.namecolor
* /ucolor setgradient {chat|name} {color}
  * **Permission:** ultracolor.command.setgradient
* /ucolor forcecolor {chat|name} {player} {color} {format}
  * **Permission:** ultracolor.admin.forcecolor
* /ucolor forcegradient {chat|name} {player} {color1} {color2}
  * **Permission:** ultracolor.admin.forcegradient

***

# Other Commands:
* /color
  * **Permission:** ultracolor.gui
* /chatcolor (To access chat colors if you only want players to have access to chat colors!)
  * **Permission:** ultracolor.chatcolor
* /namecolor (To access name colors if you only want players to have access to name colors!)
  * **Permission:** ultracolor.namecolor
* /hexcolor
  * **Permission:** ultracolor.command.hexcolor
* /gradientcolor
  * **Permission:** None

***

# Chat & Name Color Permissions:
To give a player access to a certain chat color, you need to give them **ultracolor.chat.(character of the chat color you wish to give, between 0-9 or a-f or r for rainbow colors)**.

Example: ultracolor.chat.2 gives access to dark green chat color.

To give a player access to a certain name color, you need to do the same as above, but instead put in **ultracolor.name.(character)**.

**Tip:** If you want to give players access to all chat colors, you can give them ultracolor.chat.*, or `ultracolor.name.*` for all name colors!

***

# Format Permissions (Both Name and Chat):
**Name Format Permission:** ultracolor.nameformat.(character)
Example: ultracolor.nameformat.n gives underline name format.

**Chat Format Permission:** ultracolor.chatformat.(character)

**Tip:** If you want to give players access to all chat formats, you can give them `ultracolor.chatformat.*`, or `ultracolor.nameformat.*` for all name formats!

***

# Gradient Permissions (1.16+ only!):
To give someone access to use gradient colors for their username, give them the permission node **ultracolor.gradient.(color)** (available colors: red, blue, green, purple, orange-yellow, pink-purple, and custom).

To give someone access to use gradient colors for their chat messages, give them the permission node **ultracolor.chatgradient.(color)** (same options as above)

**Tip:** If you want to give players access to all name gradients, you can give them `ultracolor.gradient.*`, and `ultracolor.chatgradient.*` for all chat gradients!