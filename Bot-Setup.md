# JarvBot Setup

## Permissions & Moderation

* Bot configuration and "mod only commands" can be done by users with the **"Administer Server"** permission.
* Alternatively, specific users can be given bot moderation privileges manually using:

```
!addmod @user
```

* This command **will not change that user's roles or permissions**, it will just register that user as a server mod internally.
* To see the list of added moderators:

```
!checkmods
```

## Role for Mines, Nukes & !Shoot

* Commands like `!Shoot`, `!mines`, and `!nukes` temporarily assign a role to the user when triggered.
* By default, this role is called **"Shadow Realm"**.
* You can configure the role name with:

```
!setcustomtimeoutrole ROLENAME
```

* The configured role should be below Jarvbot's role and Jarvbot needs "Manage roles" permissions to add/remove users to it.

## Channel Spamming

* Channels are **not spammable by default**.
* To allow spamming in a channel:

```
!allowspamming
```

* To prevent spamming again:

```
!preventspamming
```

## Recommended Commands

* It’s recommended to use these commands in a channel that the bot can read (like a bots/mods channel):

  * **Error reporting**:

    ```
    !errorshere
    ```

    Lets the bot report command errors in that channel.
  * **Announcements**:

    ```
    !announcehere
    ```

    Lets Jarv post announcements (like incoming downtimes) in that channel.
