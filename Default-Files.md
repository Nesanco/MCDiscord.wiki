This page contains the default content of each file in MCDiscord in case you encounter any errors or want to revert back to its original state.

## bot.yml
#
# Thank you for using MCDiscord, below is the configuration for the Discord bot
# If you have any questions or encounter an issue, please join the Discord server for help:
# (server link)
#
# You can also read the docs for in-depth explanations on what each feature does and how to configure them:
# (docs link)
#
# NOTE:
# ALL CHANGES DONE TO THIS FILE MUST BE RELOADED BY RESTARTING YOUR SERVER, USING THE MCDISCORD RELOAD
# COMMAND WILL NOT LOAD YOUR CHANGES
#

# Put your bot's token in here, NEVER share your bot's token with anyone else
token: ""
# What prefix should the bot commands use, it is highly recommended that you keep the prefix as '/'
prefix: "/"
status:
  # Should the bot have a status
  active: true
  # Type of status, options: PLAYING, WATCHING, LISTENING, COMPETING, STREAMING
  type: "PLAYING"
  # Text part of the status
  text: "Bot created with MCDiscord"
  # ONLY used with the STREAMING status, URL of whatever you want to stream (YouTube, Twitch, etc), must be a valid link
  url: ""

## config.yml
#
# Thank you for using MCDiscord, below is the configuration for the features of this plugin
# If you have any questions or encounter an issue, please join the Discord server for help:
# (server link)
#
# You can also read the docs for in-depth explanations on what each feature does and how to configure them:
# (docs link)
#

# Options:
# en - English
# es - Español
# fr - Francés
# ho - Holandés
language: "en"

#
# MySQL (Coming soon)
#
mysql:
  active: false
  host: ""
  port: ""
  name: ""
  username: ""
  password: ""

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

#
# Minecraft - Discord Chat
#
chat:
  # Should the chat linking system be active
  active: false
  # The channel id where the Minecraft messages should be sent
  channel: ""
  # Players listed here will not have their chats, join messages, or leave messages sent to the Discord server
  bypass:
    - Notch
  # Configure a message for when a player joins the Minecraft server
  join-message:
    # Should this feature be active
    active: true
    # Message that is sent to the Discord channel
    embed:
      title: "%player% has joined the server"
      description: "%player%'s Discord name is: %user%"
      color: "0,255,0"
      thumbnail: "%player-head%"
  # Configure a message for when a player leaves the Minecraft server
  leave-message:
    # Should this feature be active
    active: true
    # Message that is sent to the Discord channel
    embed:
      title: "%player% has left the server"
      description: "%player%'s Discord name is: %user%"
      color: "255,0,0"
      thumbnail: "%player-head%"
  # Message that is sent to the Discord channel when a player on the Minecraft server chats
  discord-chat-message:
    message: "%player% > %message%"
  # Message that is sent to the Minecraft server when a player in the Discord channel chats
  minecraft-chat-message:
    message: "&a[%user%] > %message%"

#
# Minecraft Logs
#
logs:
  # Should the logging system be active
  active: false
  # The channel id where the logs should be sent
  channel: ""
  # Configuration for when a player runs a command
  commands:
    active: true
    message: "**[COMMAND]** %player% > %command%"
  # Configuration for when a player chats
  chat:
    active: true
    message: "**[CHAT]** %player% > %message%"
  # Configuration for when a player joins the server
  join:
    active: true
    message: "**[JOIN]** %player%"
  # Configuration for when a player leaves the server
  leave:
    active: true
    message: "**[LEAVE]** %player%"
  # Configuration for when the server stops
  stop:
    active: true
    message: "**Server has stopped**"
  # Configuration for when the server starts
  start:
    active: true
    message: "**Server has started**"

#
# General Discord Utilities
#
utilities:
  # Configuration for giving a user a role when they join the Discord server
  join-role:
    # Role ID
    role: ""
    active: false
  # Configuration for blocking certain words from being said
  blocked-words:
    # Message that is sent to the user if they say a blocked word
    message: "You can not say ||%word%|| in this server"
    active: false
    # The plugin will block attempted bypasses of blocked words if a user adds an extra letter, symbol, number, etc
    words:
      - some_message1
      - some_message2

## example_command.yml
settings:
  prefix: "/"
  description: "Get the IP for the server"
  name: "ip"
  enabled: false
execute:
  embed:
    title: "IP"
    description: "The IP for the server is: 1234.567.8910"
    color: "255,0,0"

## en.yml
minecraft:
  only-players: "&cOnly players can use this command"
  no-permission: "&cYou do not have permission to use this command"
  already-linking: "&cYou are already involved in linking your account"
  already-linked: "&cYou have already linked your account"
  link-message: "&aType /link %code% in the Discord server to link your account, your code will expire in %time% seconds"
  link-expired: "&cYour code to link accounts has expired"
  linking-disabled: "&cLinking has been disabled in your config"
  reloaded: "&aConfig reloaded"
discord:
  link-command-description: "Use this command after you get your code from the Minecraft server to link your accounts"
  link-command-arg: "Input your code"
  link-usage: "Incorrect usage: %prefix%link <code>"
  not-linking: "You are not actively involved in linking your account or you have entered the wrong code"
  already-linked: "You have already linked your accounts"
  wrong-prefix: "Your current prefix is set to: %prefix%"
  linking-disabled: "Linking has been disabled in your config"
  linked-command-description: "Use this command to check if a player is linked & to get their UUID or ID"
  linked-command-arg1: "User to check"
  linked-command-arg2: "Player to check"
  linked-usage: "Incorrect usage: %prefix%linked |user| |player|"
  not-linked: "User has not linked their account"

## es.yml

## fr.yml

## ho.yml