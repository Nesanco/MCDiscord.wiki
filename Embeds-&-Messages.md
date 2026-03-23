There are 2 types of Discord messages, an embed, and a regular text message. An embed looks like:
<img width="880" height="195" alt="image" src="https://github.com/user-attachments/assets/6f74092d-ff7e-42e7-8ef3-851853a5fe89" />

There are many different parts of an embed, each one is represented in this image:
<img width="520" height="730" alt="image" src="https://github.com/user-attachments/assets/dca5a842-7419-471a-9b48-31a1ba485e86" />

With MCDiscord, you can create an embed with a custom title, description, color, footer, and thumbnail.

If you see a part in an MCDiscord file that looks like:
```
  linked-message:
    embed:
      title: "Linked Information"
      description: "User: %user%\nPlayer: %player%"
      thumbnail: "%player-head%"
      color: "125,125,125"
```
You can either use an embed or a regular message, an embed should be formatted and look like the example above. The usage of each embed item is as follows:
```
embed:
  title: "title"
  color "r,g,b"
  thumbail: "image URL"
  description: "description"
  footer "footer"
```
If you wanted to use a regular message instead of an embed, it would look like:
```
  linked-message:
    message: "Linked Info - %user% - %player%"
```

The variables that you can use for each embed/message (%user%, %player%, %player-head%, etc) can be found in the default values of each configuration field, you can also find them in each feature's page within the wiki.