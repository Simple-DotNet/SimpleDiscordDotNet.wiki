# Shard Info And Shared Data

> **For big bots only.** You need this when your bot is in 2,500 servers or more, or runs on several machines. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

Find out which shards your bot runs, which shard a server is on, and how a command can see its own shard. The bot's owner sees everything. Command code sees only what the owner chooses to share.

## Before you start

- A sharded bot: [Sharding In One Process](Sharding-In-One-Process) or [Distributed Sharding](Distributed-Sharding). Unsharded bots work too, as shard 0 of 1.
- `using SimpleDiscordNet.Sharding;` for `ShardInfo`, `ShardSharePermission` and `[ShardContext]`.
- For commands, the basics from [Commands](Commands).

## Two kinds of code, two views

- **The owner** is the code that builds and holds the `DiscordBot`. It reads `bot.Shards`, `bot.GetShard(...)` and `bot.GetShardForGuild(...)`, and sees all of a shard's data.
- **Handler code** (slash commands, buttons and the like, and plugins that run inside them) sees nothing by default: it can't even tell that the bot is sharded. The owner chooses what to share, server by server, and the handler asks for it with a `[ShardContext]` parameter.

There is no `ctx.ShardId` on `InteractionContext`. Use `[ShardContext]`.

## For the owner

### Simple: list the shards

```csharp
foreach (ShardInfo s in bot.Shards)
    Console.WriteLine($"Shard {s.Id}/{s.Total}: {s.Status}, {s.GuildCount} servers, {s.Latency} ms");
```

`bot.Shards` lists the shards **this process** runs, ordered by shard ID:

- An unsharded bot has one entry, shard 0 of 1.
- With `WithShards()` it lists every shard. With `WithSharding(id, total)` it lists that one.
- A distributed worker lists the shards the coordinator gave it right now. The list changes as shards move.
- A distributed coordinator runs no shard, so its list is empty.

What a `ShardInfo` holds (every value is nullable):

| Member | Meaning |
|--------|---------|
| `Id`, `Total` | The shard's number (from 0) and how many shards there are |
| `Status` | `Disconnected`, `Connecting`, `Connected`, `Ready`, `Reconnecting` or `Failed` |
| `GuildCount` | How many servers this shard carries right now |
| `Latency` | Gateway latency in ms. -1 until the first heartbeat is acknowledged |
| `EventsPerSecond`, `CommandsPerSecond` | Events and interactions received in the last second |
| `HostUrl` | The address of the process that runs it (distributed workers only; null otherwise) |
| `GuildIds` | The IDs of the servers on this shard. Copied the first time you read it |

### Medium: which shard is this server on?

```csharp
ShardInfo? shard = bot.GetShardForGuild(guildId);
if (shard is null)
{
    Console.WriteLine("Another process runs that server's shard, or the shard count isn't known yet.");
    return;
}

Console.WriteLine($"Shard {shard.Id} ({shard.Status}) carries it; shard latency {shard.Latency} ms");
if (shard.GuildIds is { } ids)
    Console.WriteLine($"That shard has {ids.Count} servers");
```

- `bot.GetShard(shardId)` gives one shard this process runs, or null when it doesn't run that shard.
- `bot.GetShardForGuild(guildId)` works out the shard with Discord's formula, `(guild_id >> 22) % shard_count`, and returns it. It is null when this process doesn't run that shard (on another worker, say), or doesn't know the shard count yet.

To get only the number, without needing the shard, use the formula yourself:

```csharp
int shardId = ShardCalculator.CalculateShardId(guildId, totalShards: 4);
Console.WriteLine($"With 4 shards this server is on shard {shardId}");
```

### Shard events

`bot.ShardConnected`, `bot.ShardResumed` and `bot.ShardDisconnected` are raised with a `ShardConnectionEvent` (`ShardId`, and `Error` for a disconnect). In the app's own code you can also mark a method:

```csharp
[OnShardConnected]
public static void ShardIsUp(ShardConnectionEvent e) => Console.WriteLine($"Shard {e.ShardId} connected");
```

`[OnShardConnected]`, `[OnShardDisconnected]` and `[OnShardResumed]` run only in the app's own assembly, or one the app trusts with `TrustAssembly`. A plugin never gets them. `using SimpleDiscordNet.Commands;` gives you the attributes.

### Servers whose shard is unknown (-1)

A distributed worker learns the shard count when it gets its first shard. Until then it can't say which shard a server is on. `bot.GetServerStatistics(guildId)`, `bot.GetAllServerStatistics()` and the server index (`bot.GetIndexedServer(guildId)`) then give `ShardId` **-1**, and `GetShardForGuild` gives null.

```csharp
IndexedServer? server = bot.GetIndexedServer(guildId);
if (server is { ShardId: -1 })
    Console.WriteLine("The shard count isn't known to this process yet");
else if (server is not null)
    Console.WriteLine($"{server.Name} is on shard {server.ShardId}");
```

Treat -1 as "not known yet", never as a shard number.

## For commands: `[ShardContext]`

### Simple

Add a `ShardInfo?` parameter marked `[ShardContext]` after the context:

```csharp
public class ShardCommands
{
    [SlashCommand("shard", "Which shard am I on?")]
    public async Task ShardAsync(InteractionContext ctx, [ShardContext] ShardInfo? shard)
    {
        await ctx.RespondAsync(shard?.Id is int id
            ? $"Shard {id} of {shard.Total}"
            : "The bot's owner doesn't share shard data here.");
    }
}
```

The parameter isn't sent to Discord as an option. It is `null` unless the owner shared something for the server (next section). Always handle null.

Rules, checked when you build (diagnostic SDN013):

- The type must be `ShardInfo?`. A parameter that isn't nullable is a build error.
- It works on slash commands, menu commands, buttons, select menus, modals and autocomplete handlers. Not on event handlers.
- A modal handler takes the context, the `[ShardContext]` values, then its form.

### The owner shares data

```csharp
// One server: the shard number and its latency
bot.ShareShardData(guildId, ShardSharePermission.Id | ShardSharePermission.Latency);

// Every other server: only the shard number
bot.ShareShardDataWithAllServers(ShardSharePermission.Id);

// Back to the all-servers setting for one server
bot.ClearShardSharing(guildId);
```

`ShardSharePermission` is a set of flags you combine with `|`:

| Flag | Fills in |
|------|----------|
| `Id` | `Id` and `Total` |
| `Status` | `Status` |
| `Latency` | `Latency` |
| `GuildCount` | `GuildCount` (how many servers, not which) |
| `EventRates` | `EventsPerSecond` and `CommandsPerSecond` |
| `All` | all of the above |
| `None` | nothing (the default) |

- A server's own setting wins over `ShareShardDataWithAllServers`. `None` for one server hides it there even if all servers share.
- The all-servers setting also covers direct messages.
- **`GuildIds` and `HostUrl` are never shared**, because they reveal other servers and your setup.
- Anything not shared is `null` in the `ShardInfo`.

### Medium: a status command that respects what is shared

```csharp
public class ShardStatusCommands
{
    [SlashCommand("shardstatus", "How is my shard doing?")]
    public async Task StatusAsync(InteractionContext ctx, [ShardContext] ShardInfo? shard)
    {
        if (shard is null)
        {
            await ctx.RespondAsync("No shard data is shared here.");
            return;
        }

        string id = shard.Id is int i ? $"Shard {i}" : "This shard";
        string status = shard.Status is { } s ? s.ToString() : "status not shared";
        string latency = shard.Latency is int ms and >= 0 ? $"{ms} ms" : "latency not shared or not measured yet";
        await ctx.RespondAsync($"{id}: {status}, {latency}");
    }
}
```

With `ShareShardData(guildId, ShardSharePermission.Id | ShardSharePermission.Status)` this answers for example "Shard 2: Ready, latency not shared or not measured yet".

A command runs on the shard that got the interaction, and `[ShardContext]` looks up that shard. In a distributed cluster it is the worker running the command that answers, so `shard` is that worker's shard.

## Common mistakes

- **Not handling null.** Nothing is shared by default.
- **Using `GuildIds` in a command.** It is never shared. Use the owner's `bot.Shards` instead.
- **Treating `ShardId` -1 as a shard.** It means the shard count isn't known yet.
- **Looking for `ctx.ShardId`.** It doesn't exist.
- **Reading another worker's shard.** `GetShard` and `GetShardForGuild` only know the shards this process runs.

**Next steps**: [Sharding Troubleshooting](Sharding-Troubleshooting) | [Commands](Commands) | [Rate Limit Monitoring](Rate-Limit-Monitoring)
