# Introduction
To start Kodax, you'll need to create a configuration file.
It should be named `config.json` and must include the bot token field.
If you wish to run Kodax with a different configuration name, change the argument `-c config.json` to `-c YOUR_CONFIG.json`.

# The structure
```json
{
  "token": "YOUR BOT TOKEN",
  "locale": "en_US",
  "owners": [
    "YOUR USER ID"
  ],
  "admins": []
}
```

# Description

### Token
This is your bot's token from the Discord developers page.
If you don't already have a bot token to use, follow the steps [here](https://github.com/KodaxBot/Kodax/wiki/Creating-your-bot).

### Locale
This is the language Kodax will use for its messages.
Currently only English is supported, but feel free to add more languages in a pull request.

### Owners & Admins
These fields are both arrays of user ids.
All the people with the user ids in these arrays will have this permission level.

Bot owners have access to every command on every server, and bot admins have access to admin level commands on any server.