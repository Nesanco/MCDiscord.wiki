This page will talk about setting up the linking system

```
#
# Minecraft - Discord Linking
#
linking:
  # Should the linking system be active
  active: true
  # How many digits should the linking code be
  digits: 4
  # How many seconds should the player have to link before their code expires
  time: 30
  # Put in the ID of a role you want users to get after linking, leave blank to disable
  role: ""
  # The Discord permission required to use the linked command, find the list of options here:
  # https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/Permission.html
  # Leave it blank if you want anyone to be able to use it
  linked-permission: "MANAGE_SERVER"
  # Message that should be sent after the user uses the linked command
  linked-message:
    embed:
      title: "Linked Information"
      description: "User: %user%\nPlayer: %player%"
      thumbnail: "%player-head%"
      color: "125,125,125"
  # The message that should be sent in the Discord server after a user links
  discord-linked-message:
    embed:
      title: "Account Linked"
      description: "Your account has been linked! You have been given $500 as a reward"
      thumbnail: "%player-head%"
      color: "0,0,255"
  # The message that should be sent to the player in the Minecraft server after linking
  minecraft-linked-message:
    message: "&aYour account has been linked! You have been given $500 as a reward"
  # What commands should be run after the player links their account
  # %player% - Player's name
  commands:
    - eco give %player% 500
```

If you want to disable this feature, set active to false

The digits is how many digits the linking code will be (recommended to stay between 3 and 5)

The time is how many seconds the player has to link before their code will expire

The role is what role the user should get after they link their accounts, leave it blank if you do not want to use this feature

The linked permission is what permission a user has to have in order to use the linked command, leave it blank if you want anyone to be able to use it, you can find the list of permissions here: https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/Permission.html

The linked message is the message that is sent when a user runs the linked command, %user% respresents the user's name, %player% respresents their Minecraft name, and %player-head% is the player's Minecraft skin's head as an image 

The discord linked message is the message that is sent to the Discord server after the user links their accounts, %user% respresents the user's name, %player% respresents their Minecraft name, and %player-head% is the player's Minecraft skin's head as an image 

The minecraft linked message is the message that is sent to the Minecraft player after they link their accounts

The commands are commands that are ran through the server after a player links their accounts, %player% represents the player's name, you can use this feature to reward the player for linking