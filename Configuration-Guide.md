This guide will help you configuring your instance of SteamBot through the ``settings.json`` file. This file is located in the same place as the ``SteamBot.exe`` executable. A file named ``settings-template.json`` is available to use as a go-by.

## Build SteamBot
See the [Installation Guide](Installation-Guide) for details on building the SteamBot project.

## Configure the Bot
In order to run SteamBot you need to configure your bots properties. This is done by creating a ``settings.json`` file located in the same place as the SteamBot executable or by renaming the ``settings-template.json``.

The settings file is formatted using [JavaScript Object Notation (JSON)] (http://www.json.org) and must adhere to the syntactic structure of the language. Therefore it is advised to base your configuration off of the provided template file.

Here is a copy the [template file](https://github.com/iMagooo/SteamBot/blob/master/Bin/Debug/settings-template.json). This guide will describe each configuration option in the following sections.

```json
{
"Admins":["234567"],
"ApiKey":"Steam API Key goes here!",
"mainLog":"syslog.log",
"DeleteFriends":"true",
"AutoCraftWeapons":"true",
"DeleteCrates":"true",
"DeleteCrateExclusions":[10,20,30,40,50,60],
"Bots": [
        {
            "Username":"BOT USERNAME",
            "Password":"BOT PASSWORD",
            "ApiKey":"Bot specific apiKey",
            "DisplayName":"TestBot",
            "ChatResponse":"Hi there bro",
            "logFile": "TestBot.log",
            "BotControlClass": "SteamBot.ItemCollectingUserHandler",
            "MaximumTradeTime":180,
            "MaximumActionGap":30,
            "DisplayNamePrefix":"[AutomatedBot] ",
            "TradePollingInterval":800,
            "LogLevel":"Success",
        }
    ]
}
```

### Main Configuration Options

These configuration options are global to the entire SteamBot application as opposed to the per-bot options in the next section.

`Admins`: An array of Steam Profile IDs (64 bit IDs) of the users that are an Admin of your bot(s). Each Profile ID should be a string in quotes and separated by a comma. These admins are global to all bots listed in the ``Bots`` array.

`ApiKey`: The API key you have been assigned by Valve. If you do not have one, it can be requested from Valve at their [Web API Key](http://steamcommunity.com/dev/apikey) page. **This is required and the bot(s) will not work without an API Key**. The API Key should be a string in quotes.

`mainLog`: The log containing runtime information for all bots. This is independent of the logs for each Bot.

`DeleteFriends`: If set to true, collecting bots will delete all of their Steam friends upon successful login.

`AutoCraftWeapons`: Determines whether or not weapons are smelted to metal.

`DeleteCrates`: If set to true, all bots will delete crates. Crates that you do not wish to be deleted can be specified in the next setting.

`DeleteCrateExclusions`: An array of crate series numbers to be excluded from deletion. **Be sure to set exclusions so that you do not lose high value crates**

### Bot Configuration Array

The `Bots` object is an array of JSON objects containing information about each individual bot you will be running. You can run multiple bots at the same time by having multiple elements in the `Bots` array. Each bot object must be separated by a comma. **You must have at least one collecting bot and one giving bot for this system to be useful.**

Each entry in the ``Bots`` array consists of the following string-values pairs:

- ``Username``: **REQUIRED** The Steam user name for this bot. It should be a string in quotes.

- ``Password``: **REQUIRED** The password for the Steam user associated with this bot. It should be a string in quotes.

- ``ApiKey``: **REQUIRED for trade offers** Specific API key that is registered to this particular account. If not set, the bot will use the global API key.

- ``DisplayName``: **REQUIRED** The name the bot will present on Steam. It should be a string in quotes.

- ``ChatResponse``: **REQUIRED** This is the response the bot will provide when a user chats with it via Steam Friends. It should be a string in quotes.

- ``logFile``: **REQUIRED** The log file for this specific bot. It should be a string in quotes. This file must be unique for each bot.

- ``BotControlClass``: **REQUIRED** Either SteamBot.ItemCollectingUserHandler for bots that you wish to collect items from other bots or SteamBot.ItemGivingUserHandler for bots that you wish to give items to collecting bots. **The collection functionality requires at least 1 collecting bot and 1 giving bot.** It should be a string in quotes.

- ``Admins``: Additional admins, specific to this bot. 64-bit Steam IDs _(optional)_

- ``MaximumTradeTime``: Maximum length of time for a trade session (in seconds). It should be a numeric value. Defaults to 180 seconds. _(optional)_

- ``MaximumActionGap``: Length of time the bot will allow the user to remain inactive. It should be a numeric value. Defaults to 30 seconds. _(optional)_

- ``DisplayNamePrefix``: A prefix to display in front of the DisplayName. It should be a string enclosed by quotes. Defaults to an empty string. _(optional)_

- ``TradePollingInterval``: Length of time, in milliseconds, between polling events. Higher values reduce CPU usage at the cost of a slower trading session. It should be a numeric value. Default is 800 ms. Lowest value is 100 ms. _(optional)_

- ``ConsoleLogLevel``: Detail level of bot's console log. In order from most verbose to least verbose, valid options are:
    - ``Debug``: Information that is helpful in performing diagnostics.
    - ``Info``: Generally useful information such as start/stop, polling events, etc. _(default)_
    - ``Success``: Events that have completed in an expected manner.
    - ``Warn``: Potential application problems, but which have been automatically handled.
    - ``Error``: Event that prevents the bot from continuing to function without corrective action.
    - ``Interface``: Events that require user interaction, such as entering a Steam Guard code to complete a login.
    - ``Nothing``: A log level that suppresses all previous levels. _(not recommended)_

- ``FileLogLevel``: Same as `ConsoleLogLevel` but for the file log.