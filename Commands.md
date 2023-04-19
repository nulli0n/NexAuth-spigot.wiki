The main plugin command name can be changed in the `config.yml`. By default it's `nexauth` and `auth`.
**[]** - Optional, **<>** - Required

# 🛠 Admin Commands
* `/auth [help]` - List of all plugin commands.
* `/auth changepassword <player> <password>` - Force changes player's password.
* `/auth resetsecret <player>` - Reset player's secret question.
* `/auth setloginlocation` - Set login location at your position.
* `/auth unregister` - Unregisters the player.
* `/auth reload` - Reload the plugin (destoys all active sessions).

# 🧑‍💼 User Commands
* `/register <password>` - Try to register with specified password.
* `/login <password>` - Try to log in with specified password.
* `/changepassword <old pass> <new pass>` - Change password.
* `/secret [help]` - List of all secret question commands.
    * `/secret add` - Add secret question to the account.
    * `/secret remove` - Remove secret question from the account.