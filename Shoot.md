### TLDR

Jarv Bot lets you shoot other users with !shoot, this adds a temporary role to the user for some minutes.

### Usage

`!shoot @user`

### Configuration

 - The bot needs **"Manage Roles" permissions** in the server for this command to work.
 - The configured timeout role must be **below** Jarv Bot's role, otherwise it can't add/remove the role from others.
 - By default, the role the bot will try to use is "Shadow Realm".
   - You can configure a custom role with !setcustomtimeoutrole [rolename].

Example:  
`!setcustomtimeoutrole Deadge`

You can configure that role in the server with some fun stuff, examples:
* Add a custom role icon for realmed users.
* Creating a channel that only shooted users can see.
* Removing "Send Messages" permissions for shooted users in some channels.

### Notes

* The role lasts some minutes.
* There's a chance you miss, and the bot will add the role to yourself.
* Users with the role can't shoot.
* There's a very small chance of a nuclear catastrophe.