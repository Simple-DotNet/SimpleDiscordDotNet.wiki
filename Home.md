# Welcome to SimpleDiscordDotNet

A lightweight Discord bot library for .NET 10 with no extra packages. It talks to Discord API v10 (REST and gateway), works with Native AOT and trimming, and runs on Windows and Linux. You write commands as plain methods with attributes; the library does the rest.

**New here?** Start with [Installation](Installation), then [Getting Started](Getting-Started), then the [Beginner's Guide](Beginners-Guide). Most bots only need the "Building your bot" part of this wiki; [Choosing Your Setup](Choosing-Your-Setup) tells you if yours needs more.

**Updating from an older version?** Read the [1.13.1 changelog](Changelog-1.13.1) first, then the [1.13.0 changelog](Changelog-1.13.0): it covers the hosted guild cache, diagnostics and the upgrade notes.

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

## Building your bot

Everything a normal bot needs: one program, one token, in your own server or in many.

| I want to... | Read |
|---|---|
| Make slash commands | [Commands](Commands), [Slash Commands](Slash-Commands), [Command Options](Command-Options) |
| Add buttons, menus and forms | [Components](Components), [Buttons and Selects](Buttons-and-Selects), [Modals](Modals) |
| Control who can use a command | [Command Checks and Cooldowns](Command-Checks-and-Cooldowns), [Permissions](Permissions) |
| Make new commands show up at once while I build | [Command Registration](Command-Registration) |
| Send messages and embeds | [Embeds](Embeds), [Text Formatting](Text-Formatting), [Layout Messages](Layout-Messages) |
| Work with servers, channels, members | [Entities](Entities), [Entity Cache and Preload](Entity-Cache-and-Preload) |
| React to events | [Events](Events), [Event Examples](Event-Examples) |
| Moderate a server | [Moderation](Moderation), [Moderation Bot Example](Moderation-Bot-Example) |
| Configure the bot | [Configuration](Configuration), [Bot Options Reference](Bot-Options-Reference) |
| Watch rate limits | [Rate Limit Monitoring](Rate-Limit-Monitoring) |
| Fix a build error SDNxxx | [Generator Errors](Generator-Errors) |
| Get answers to common questions | [FAQ](FAQ) |

## Bigger or special setups

You don't need these for a normal bot. Not sure? Read [Choosing Your Setup](Choosing-Your-Setup).

| My bot... | Read |
|---|---|
| is in 2,500 servers or more | [Sharding](Sharding), [Sharding in One Process](Sharding-In-One-Process) |
| must run on several machines | [Distributed Sharding](Distributed-Sharding) |
| serves other people's bots, one server each | [Server Hosting](Server-Hosting) |
| is a client of such a host | [Hosting Clients](Hosting-Clients) |
| passes Discord's events on to another program | [Raw Mode](Raw-Mode) |
| needs per-server limits, statistics or commands made in code | [Traffic Control](Traffic-Control), [Statistics](Statistics), [Runtime Commands](Runtime-Commands) |

Looking up a type or member? See the [API Reference](API-Reference).

Older release notes are in [Version History](Version-History).

## Links

- [GitHub repository](https://github.com/Simple-DotNet/SimpleDiscordDotNet)
- [NuGet package](https://www.nuget.org/packages/SimpleDiscordDotNet/)
- [Discord community](https://discord.gg/2KrUPCgh)
