## Available commands:

### Anyone:
- **!source**: Links to the bot's source code (redundant since you are here!)
- **!remindme [99h 99m 99s] [message]**: Reminds you of the message after the specified time has passed (beta)
- **!roll [99]**: Rolls a dice with the specified sides amount
  - Example: !roll 20
- **!genshinDailyCheckIn**: Will remind you to do the Genshin Daily Check-In
- **!genshinDailyCheckInStop**: The bot will stop reminding you to do the Genshin Daily Check-In
- **!parametricTransformer**: Will remind you to use the Parametric Transformer every 7 days. Use it again to reset the reminder
- **!parametricTransformerStop**: The bot will stop reminding you to use the Parametric Transformer
- **!playStore**: Will remind you weekly to get the Play Store prizes
- **!playStoreStop**: The bot will stop reminding you about the Play Store
- **!randomAbyssLineup**: The bot will give you two random teams and some replacements. Have fun ¯\_(ツ)_/¯. Optional: Write 8+ character names separated by commas and the bot will only choose from those
- **!randomArtifact**: Generates a random Lv20 Genshin Impact artifact
- **!randomArtifactSet**: Generates five random Lv20 Genshin Impact artifacts
- **!randomDomainRun (set A) (set B)**: Generates two random Lv20 Genshin Impact artifacts from the input sets
  - Example: !randomDomainRun (Deepwood) (Gilded)
- **!shoot @user**: Shoot another user, gives them the "Shadow Realm" (or other configured role) temporarily to them
  - See: https://github.com/j4rv/discord-bot/wiki/Shoot

### Mod only:
- **/warn (user) (reason) (ping)**: Warns an user, sending them a direct message with the reason if ping is set to true
- **/warnings (user)**: Lists the warnings sent to one user from that server
- **!fixBadEmbedLinks**: The bot will replace messages with twitter/pixiv links with fxtwitter/phixiv links
  - Use it again to disable it
- **!messageLogs**: The bot will add message edits/deletions done in the server to that channel
- **!addCommand [!key] [response]**: Adds a simple command
  - Example: !addCommand !rules Don't be a dick
- **!removeCommand [!key]**: Removes a simple command
- **!listCommands**: Lists all current simple commands
- **!allowSpamming**: Lets users call as many commands as they want in the channel
- **!preventSpamming**: Prevents users from spamming commands in the channel
- **!roleIds**: The bot DMs you this server roles and IDs
- **!react4Roles**: Check: https://github.com/j4rv/discord-bot/wiki/React4Roles-Help
- **!setcustomtimeoutrole [rolename]**: Use another role for !shoot in the server. The default is "Shadow Realm"
  - Example: !setcustomtimeoutrole Deadge

### Admin only:
- **!addGlobalCommand [!key] [response]**: Adds a simple command globally
- **!removeGlobalCommand [!key]**: Removes a simple command globally
- **!reboot**: Reboot the bot's system
- **!shutdown** [99h 99m 99s]: Shuts down the bot's system
- **!abortShutdown**: Aborts the bot's system shutdown
