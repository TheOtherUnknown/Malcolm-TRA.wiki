### In-depth command documentation 


| Command | Usage | Restricted? | Ratelimit? | Behavior |
|---------|-------|-------------|------------|----------|
|`bofh`   |`bofh` |No           |No          |Sends a random tech excuse|
|  `kb`   |`kb @user`|ban_members  |No       |Bans the mentioned user|
|   `eval`|`eval <code>`|Bot owner|No  |Evaluates a Ruby expression  |
| `kick`  | `kick @user`|  kick_members|   No |Kicks the mentioned user|
| `kl`    | `kl <ID>`     |ban_members   |No   |Bans based on user ID, even after they leave the server|
| `nuke`  |`nuke <number>`|manage_messages|No|Deletes the last `<number>` messages from the current channel|
|`ping`   |`ping`       |No|90 secs|Returns the ping time based on message timestamps|
|`quit`   |`quit`       |Bot owner|No|Shuts down the bot globally|
|`rr`     |`rr`         |No|1 day on loss|Russian roulette, kicks the unlucky user|
|`serverinfo`|`serverinfo`|No|No|Returns basic info on the current server|
|`trivia` |`trivia start` OR `trivia add` OR `trivia top`|Yes, add function|No|start: Starts a trivia game in the current channel add: Allows the owner to add questions to the DB top: Shows the trivia leaderboard
|`userinfo`|`userinfo` OR `userinfo @user` OR `userinfo <id>`|No|No|Returns server-specific user information about you, a @user, or an ID. See limitations|
|`verify`  |`verify`    |Join time >= 3 days|90 secs|Adds you to the configured "verified" role|

### Userinfo limitations 
Due to Discord API restrictions, user information can can only be retrieved for users which the bot shares a server with. Retrieving information for users not in the current sever can lead to odd behavior.