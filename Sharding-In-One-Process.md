# Sharding In One Process

> **For big bots only.** You need this when your bot is in 2,500 servers or more, or runs on several machines. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

Run all of your bot's shards inside one program on one machine, or start one program per shard. This is the right choice for most bots that have to shard.

## Before you start

- You know why you need shards. See [Sharding](Sharding) for when Discord requires them.
- Your bot token and intents, as in [Getting Started](Getting-Started).
- For `WithSharding` only: a way to start several programs, each with its own shard number.

## The simple way: `WithShards()`

`WithShards()` runs every shard in this one process. You don't pick shard numbers.

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithShards()                       // every shard in this process, count chosen by Discord
    .Build();

await bot.StartAsync();
```

When the bot starts, it asks Discord how many shards it recommends (1 for a small bot) and starts them all. Shards log in one after another. Discord allows `max_concurrency` logins every 5 seconds (usually 1), so with 8 shards expect roughly 5 seconds per shard. `StartAsync` starts them one after another and returns when all of them have been started. A shard's `Status` is `Ready` once Discord has sent its READY.

If a shard doesn't start, the others still do. `StartAsync` then throws an `AggregateException` that lists the failures. Call `StartAsync` again to start only the shards that are missing.

## A set number of shards

Give `WithShards` a number to always run that many shards. This is useful when you want to plan the cost, or to stay ahead of your growth.

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithShards(8)                      // always 8 shards
    .Build();

bot.ShardConnected += (_, e) => Console.WriteLine($"Shard {e.ShardId} is ready");
bot.ShardDisconnected += (_, e) => Console.WriteLine($"Shard {e.ShardId} lost its connection: {e.Error?.Message}");

await bot.StartAsync();

foreach (ShardInfo shard in bot.Shards)
    Console.WriteLine($"Shard {shard.Id} of {shard.Total}: {shard.Status}, {shard.GuildCount} servers");
```

You need `using SimpleDiscordNet.Sharding;` for `ShardInfo`. `ShardDisconnected` is raised when a shard loses its connection. The library reconnects by itself, so you only need the event if you want to log or alert. More about `bot.Shards` is in [Shard Info And Shared Data](Shard-Info-and-Shared-Data).

The number must be at least 1. A lower number than Discord needs for your servers doesn't work: Discord closes the connections with 4011 once a shard carries 2,500 servers or more.

## Changing the shard count while the bot runs

Your bot grew and Discord now wants more shards? With `WithShards` you don't need to restart the program:

```csharp
if (bot.SessionStarts is { } logins)
    Console.WriteLine($"{logins.Remaining} of {logins.Total} gateway logins left until {logins.ResetsAt:u}");

try
{
    await bot.RestartWithShardCountAsync(16);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Not restarted: {ex.Message}");
}
```

What this does:

1. It stops every shard.
2. It clears the cache. The cache fills again from the servers Discord sends when each shard logs in.
3. It starts all shards again with the new count. Servers move to other shards because the shard of a server depends on the count.

Things to know:

- **It uses one login per shard.** Discord limits fresh logins per day (`bot.SessionStarts` shows what is left). If fewer logins are left than the new count, the call throws `InvalidOperationException` before it stops anything. Pass `force: true` to go ahead anyway.
- **Events are missed** while the shards reconnect.
- **Only for `WithShards`.** On any other bot it throws `InvalidOperationException`. The bot also has to be started.
- **A restart that fails halfway** (some shards don't start) throws an `AggregateException`. Call `RestartWithShardCountAsync` again: it stops everything and starts every shard again. `StartAsync` does nothing on a started bot.

## One shard per process: `WithSharding`

With `WithSharding(shardId, totalShards)` a process runs exactly one shard. To run four shards, start four processes.

```csharp
int shardId = int.Parse(args[0]);
int totalShards = int.Parse(args[1]);

var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithSharding(shardId, totalShards)
    .Build();

await bot.StartAsync();
```

```bash
dotnet run -- 0 4
dotnet run -- 1 4
dotnet run -- 2 4
dotnet run -- 3 4
```

`shardId` must be 0 or more and less than `totalShards`, or the builder throws.

Mind these:

- **Every process needs the same `totalShards`.** To change it, restart all of them with the new number.
- **The processes don't know each other.** Start them at least 5 seconds apart. A shard that logs in too early gets an invalid session from Discord and tries again by itself.
- **Each process caches only its own shard's servers.** For another server, use `bot.GetGuildAsync(guildId)`.
- **Slash commands work as usual** in each process. Use [Shard Info And Shared Data](Shard-Info-and-Shared-Data) if a handler should know its shard.

If you would rather not manage processes by hand, use `WithShards()`, or [Distributed Sharding](Distributed-Sharding) for several machines.

## Settings from code that builds options

If you build the bot from `DiscordBotOptions` (for example from a config file), the same settings are properties:

```csharp
public static DiscordBot FromOptions()
{
    return DiscordBot.FromOptions(new DiscordBotOptions
    {
        Token = "YOUR_BOT_TOKEN",
        Intents = DiscordIntents.Guilds,
        ShardMode = ShardMode.SingleProcess,
        RunAllShards = true,
        TotalShards = 8   // leave out to use Discord's recommended count
    });
}

public static DiscordBot OneShardFromOptions(int shardId, int totalShards)
{
    return DiscordBot.FromOptions(new DiscordBotOptions
    {
        Token = "YOUR_BOT_TOKEN",
        Intents = DiscordIntents.Guilds,
        ShardMode = ShardMode.SingleProcess,
        ShardId = shardId,
        TotalShards = totalShards
    });
}
```

`ShardMode.SingleProcess` is the default. `RunAllShards = true` is `WithShards()`: `TotalShards` is the count, or null for Discord's recommendation, and `ShardId` is ignored. With `RunAllShards` false, a `ShardId` and `TotalShards` together run that one shard. Without them the bot runs one unsharded connection. `FromOptions` throws for settings that don't fit, such as a shard number that is not below the total.

## Common mistakes

- **Calling `WithShards` and `WithSharding` together.** The last call wins completely. Nothing from the first one is kept.
- **Starting every `WithSharding` process at once.** Wait 5 seconds between them.
- **Setting a shard count and forgetting the servers move.** After a change, a server is on a different shard than before. Don't store a shard number as if it never changes.
- **Not enough logins left.** See `bot.SessionStarts`. With `WithShards`, a warning is logged at start if fewer logins are left than shards to start.

**Next steps**: [Shard Info And Shared Data](Shard-Info-and-Shared-Data) | [Distributed Sharding](Distributed-Sharding) | [Sharding Troubleshooting](Sharding-Troubleshooting)
