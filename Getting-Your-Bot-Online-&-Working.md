# Setting up bot.yml
Once the plugin is on your Minecraft server and you have completed the Introduction & Setup, go to the bot.yml file located inside of the config folder within MCDiscord's folder. (plugins/MCDiscord/config/bot.yml)

**Step 1.**
Put your bot's token in:
```
token: ""
```

**Step 2.**
Set your bot's prefix in:
```
prefix: "/"
```
It is "/" by default, it is recommended that you do not change the prefix but you can change it to anything you want, ex: "!", "$", etc, this will be the prefix used by all core MCDiscord commands.

**Step 3**
Set your bot's status in:
```
status:
  active: true
  type: "PLAYING"
  text: "Bot created with MCDiscord"
  url: ""
```
If you do not want your bot to have a status, set active to false, the options for the type of status are: PLAYING, WATCHING, LISTENING, COMPETING, STREAMING, if you want to use the STREAMING type, you must put the Twitch/YouTube URL for the stream you want to display in the url field. Discord only supports Twitch and YouTube streaming links. The text field is the status message of the bot.


Verify you did everything correctly by restarting your server once you complete all the steps, if your bot turns on, it works! If it doesn't, check your console for any error messages or join the support server for help.

**NOTE THAT ALL CHANGES TO THIS FILE MUST BE RELOADED BY RESTARTING YOUR SERVER, THE MCDSICORD RELOAD COMMAND WILL NOT LOAD YOUR CHANGES.**
