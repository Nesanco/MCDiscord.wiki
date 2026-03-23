## Enabling Developer Mode
If you plan on configuring MCDiscord, you must enable Discord developer mode so you can get channel IDs and role IDs. Enabling this does not do anything to your account other than allowing you to get IDs for channels, roles, messages, etc.

Step 1. 
Open your user settings

<img width="530" height="82" alt="image" src="https://github.com/user-attachments/assets/9c78e4c9-b745-4d4f-9f48-0693b52f9d65" />

Step 2.
Go to "Advanced" and enable "Developer Mode"
<img width="1062" height="356" alt="image" src="https://github.com/user-attachments/assets/c3306091-81ab-45ef-a036-7aa11d1be397" />

To get the ID of a channel, right click it and click "Copy Channel ID"
<img width="447" height="753" alt="image" src="https://github.com/user-attachments/assets/f0d8e0b0-f96a-4137-a257-ae9a80710d28" />

To get the ID of a role, go to your server's settings, go to roles, then right click the 3 dots next to the role and click "Copy Role ID"
<img width="1737" height="1408" alt="image" src="https://github.com/user-attachments/assets/590ef928-a51c-4937-9748-748a1313c6ad" />

## Creating Your Bot
This section tells you how to create the Discord bot and set it up so it works with the plugin.

Step 1.
Go to the [Discord Developer Portal](https://discord.com/developers/applications) and sign in to your Discord account

Step 2.
Create a new application, name it whatever you want, this will be the name of your Discord bot as it appears in your server
<img width="1727" height="172" alt="image" src="https://github.com/user-attachments/assets/c620866f-fb57-4f12-ae43-dfa8fefd4e8a" />
<img width="1727" height="172" alt="image" src="https://github.com/user-attachments/assets/c620866f-fb57-4f12-ae43-dfa8fefd4e8a" />


Step 3.
Go to the "Bot" section and enable the 3 Presence Intents (you might need to scroll down a little bit) as shown in the image, then save changes
<img width="3229" height="1555" alt="image" src="https://github.com/user-attachments/assets/fad76ae8-7181-48a4-8c9c-28c8ea8445d6" />

Step 4.
Reset your bots token by clicking "Reset Token" in the same "Bot" section. Write down your bot's token, you will need it later. **DO NOT GIVE YOUR BOT'S TOKEN TO ANYONE**
<img width="1135" height="178" alt="image" src="https://github.com/user-attachments/assets/98755e5c-a4c4-4aec-ac18-326ea73065f7" />

Step 5 & 6 (Optional but recommended).

If you want to make your bot private so other people can't add it to their servers, go to the "Installation" section, click the "Install Link" dropdown, and set it to "None", then save changes
<img width="3157" height="1087" alt="image" src="https://github.com/user-attachments/assets/af0d8e48-f96e-4993-b605-a8ba2a01ab82" />

Go back to the "Bot" section and turn "Public Bot" off, then save changes
<img width="3193" height="1486" alt="image" src="https://github.com/user-attachments/assets/001c3a3b-0c99-4e3a-8db7-47e44af4fe98" />

Step 7.
Go to the "OAuth2" section and select "bot" in the "OAuth2 URL Generator" (you may need to scroll down a little bit), then you will see another panel below with a list of permissions, the permissions enabled in the screenshot are the ones required for the bot to function
<img width="2908" height="1865" alt="image" src="https://github.com/user-attachments/assets/bbc13dc4-82f3-4b1e-99f6-c245a5f7fc4e" />

Step 8.
Below the permissions panel, you will see a "Generated URL", copy and paste this URL in to your browser and add your bot to your server
<img width="1662" height="220" alt="image" src="https://github.com/user-attachments/assets/82643375-c7e3-4464-a0ac-10295a3a1f96" />


You can change the bot's profile picture and banner from the top of the "Bot" section. Note that changes to your bot may take a few minutes to appear and you may need to completely restart your Discord.

**Once your bot is in your server and you have your bot's token written down, you may proceed.**