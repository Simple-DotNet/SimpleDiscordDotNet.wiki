# Welcome to SimpleDiscordDotNet

A lightweight Discord bot library for .NET 10 with no extra packages. It talks to Discord API v10 (REST and gateway), works with Native AOT and trimming, and runs on Windows and Linux. You write commands as plain methods with attributes; the library does the rest.

**New here?** Start with [Installation](Installation), then [Getting Started](Getting-Started), then the [Beginner's Guide](Beginners-Guide).

**Updating from an older version?** Read the [1.12.0 changelog](Changelog-1.12.0) first: it lists the breaking changes and how to update your code.

## A first bot

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;

string token = Environment.GetEnvironmentVariable("DISCORD_TOKEN")
    ?? throw new InvalidOperationException("Set the DISCORD_TOKEN environment variable first.");

await using DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds)
    .WithCommandRegistration(CommandRegistration.PerServer) // new commands show up at once
    .Build();

await bot.StartAsync();
await Task.Delay(Timeout.Infinite);

public sealed class AppCommands
{
    [SlashCommand("hello", "Say hello")]
    public async Task HelloAsync(InteractionContext ctx)
    {
        EmbedBuilder embed = new EmbedBuilder()
            .WithTitle("Hello!")
            .WithDescription("Welcome to SimpleDiscordDotNet")
            .WithColor(DiscordColor.Green);

        await ctx.RespondAsync(embed: embed);
    }

    [SlashCommand("ping", "Check that the bot is awake")]
    public string Ping() => "Pong!";
}
```

## Find what you need

| I want to... | Read |
|---|---|
| Make slash commands | [Commands](Commands), [Slash Commands](Slash-Commands), [Command Options](Command-Options) |
| Add buttons, menus and forms | [Components](Components), [Buttons and Selects](Buttons-and-Selects), [Modals](Modals) |
| Control who can use a command | [Command Checks and Cooldowns](Command-Checks-and-Cooldowns), [Permissions](Permissions) |
| Send messages and embeds | [Embeds](Embeds), [Text Formatting](Text-Formatting), [Layout Messages](Layout-Messages) |
| Work with servers, channels, members | [Entities](Entities), [Entity Cache and Preload](Entity-Cache-and-Preload) |
| React to events | [Events](Events), [Event Examples](Event-Examples) |
| Moderate a server | [Moderation](Moderation), [Moderation Bot Example](Moderation-Bot-Example) |
| Configure the bot | [Configuration](Configuration), [Bot Options Reference](Bot-Options-Reference) |
| Run a big bot on many shards or machines | [Sharding](Sharding), [Distributed Sharding](Distributed-Sharding) |
| Host client bots on one real bot | [Server Hosting](Server-Hosting) |
| Watch rate limits and load | [Rate Limit Monitoring](Rate-Limit-Monitoring), [Statistics](Statistics) |
| Fix a build error SDNxxx | [Generator Errors](Generator-Errors) |
| Look up a type or member | [API Reference](API-Reference) |
| Get answers to common questions | [FAQ](FAQ) |

Older release notes are in [Version History](Version-History).

## Links

- [GitHub repository](https://github.com/Simple-DotNet/SimpleDiscordDotNet)
- [NuGet package](https://www.nuget.org/packages/SimpleDiscordDotNet/)
- [Discord community](https://discord.gg/2KrUPCgh)
