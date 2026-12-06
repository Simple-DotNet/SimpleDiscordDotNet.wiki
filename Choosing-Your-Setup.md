# Choosing Your Setup

This page tells you which parts of the wiki you need. **Most bots need only the normal setup:** one program, one bot token, in your own server or in many servers. Everything else (shards, clusters, hosting, raw mode) is for special cases, and you can ignore it until you hit one.

## Answer these questions in order

1. **Is your bot in fewer than 2,500 servers?** Then you have a **normal bot**. Don't set anything for shards. Start at [Getting Started](Getting-Started) and stay in the "Building your bot" part of the sidebar.
2. **Is your bot in 2,500 servers or more?** Discord then requires shards. Use [Sharding in One Process](Sharding-In-One-Process): one builder call, same program, same code.
3. **Is one machine not enough, or do you want another machine to take over if one fails?** Use [Distributed Sharding](Distributed-Sharding) (experimental). Only very large bots need this.
4. **Do you want other people's programs to run commands in one server each, without giving them your token?** That is [Server Hosting](Server-Hosting). Your bot is the host; their programs are clients.
5. **Is your program a proxy, logger or bridge that passes Discord's events on instead of handling them?** That is [Raw Mode](Raw-Mode).

If none of 2 to 5 fits, you have a normal bot.

## At a glance

| Your situation | What you use | Where to read |
|----------------|--------------|---------------|
| A bot for your own server, or a public bot under 2,500 servers | Nothing extra: the normal builder | [Getting Started](Getting-Started), [Commands](Commands) |
| Trying out new commands while you build | `WithCommandRegistration(CommandRegistration.PerServer)` so changes show at once | [Command Registration](Command-Registration) |
| 2,500 servers or more | `WithShards()` | [Sharding](Sharding), [Sharding in One Process](Sharding-In-One-Process) |
| Several machines, failover | A coordinator and workers | [Distributed Sharding](Distributed-Sharding) |
| One real bot serving client bots in one server each | `WithServerHosting(...)` on the host | [Server Hosting](Server-Hosting) |
| A client bot connecting to a host | `ForServer(...)` and the host's addresses | [Hosting Clients](Hosting-Clients) |
| Passing events on to another program | `WithRawMode()` | [Raw Mode](Raw-Mode) |

## A normal bot

This is all most bots ever need:

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;

await using DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithCommandRegistration(CommandRegistration.PerServer) // new commands show up at once
    .Build();

await bot.StartAsync();
await Task.Delay(Timeout.Infinite);
```

## A bot that has grown past 2,500 servers

The same bot with one more line. Your commands, events and handlers don't change:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithShards()                       // every shard in this process, count chosen by Discord
    .Build();

await bot.StartAsync();
```

## Common mistakes

- **Adding shards to a small bot "to be safe".** Under 2,500 servers one connection is enough; Discord recommends 1 shard.
- **Starting with distributed sharding.** Start with `WithShards()`. Move to several machines only when one machine really isn't enough.
- **Using hosting to run your own commands.** Your own bot's commands need no hosting. Hosting is for code that must not hold your token.

## Next

- [Getting Started](Getting-Started)
- [Sharding](Sharding)
- [Server Hosting](Server-Hosting)
