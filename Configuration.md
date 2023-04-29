PixiBot has few things you can configure


# Bot Options

Here's the full scheme for PixiBot you can use in your `appsettings.json` file

```json
{
    "Bot": {
        "BotToken": "<bot-token-here>",
        "FileChannels": {
            ".pixi": [
                "*",
                "792146924110479361"
            ]
        },
        "LoadingEmoji": "<a:processing:911926544560169020>"
    }
}
```

### Bot Token

The bot's token which you can find in yours Bot settings in the [Discord Developer Portal](https://discord.com/developers/applications/)

### FileChannels

The FileChannels array contains a collection of file types that you want your Bot to handle, currently there's only support for .pixi files

The asterisk ('*') means that all the messages are handled, the second one is just there to show of you can also put in a [channel id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

### LoadingEmoji

You can specify a emoji that the bot will use to react to a message while it's processing a file

You will need to [copy the emoji's id](https://support.discord.com/hc/en-us/community/posts/360043210111/comments/360008548431), just a simple `:superCoolEmoji:` won't work

# Discord Options

There are also a few options for configuring the connection to discord

```json
{
    "Discord": {
        "GatewayIntents": "GuildMessages, DirectMessages, Guilds, MessageContent"
    }
}
```

These are the recommended settings you should have which tells discord what things your bot want's to be notified about

All of them are listed [here](https://docs.stillu.cc/api/Discord.GatewayIntents.html) and all options the discord connection are [here](https://docs.stillu.cc/api/Discord.WebSocket.DiscordSocketConfig.html)

# Logging Options

There are also a few options for logging which you can find [here](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-6.0)

If you want to setup your logging to use the journalctl formatting you can go [here](systemd)