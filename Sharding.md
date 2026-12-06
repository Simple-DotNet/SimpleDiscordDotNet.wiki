# Sharding

> **For big bots only.** You need this when your bot is in 2,500 servers or more, or runs on several machines. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

Discord splits a big bot's servers over several gateway connections. Each connection is called a **shard**. This page helps you pick a way to run them. The pages it links to have the steps.

## Before you start

- A bot token and intents (see [Getting Started](Getting-Started)).
- An idea of how many servers your bot is in, or will be in.

## Do I need shards?

- Fewer than 2,500 servers: no. One connection is enough. Don't set anything.
- 2,500 servers or more: yes. Discord closes the connection of an unsharded bot with code 4011 ("sharding required"), and the library logs "Discord requires more shards for this bot (sharding required)". The limit is also in the library as `DiscordLimits.GuildsPerShard` (2,500).

Discord tells the library how many shards it recommends. For a small bot that is 1.

## Pick a mode

| Mode | Builder call | Good for |
|------|--------------|----------|
| No sharding (the default) | nothing | Bots under 2,500 servers |
| All shards in one process | `WithShards()` | Most bots that need shards. One program, one machine |
| One shard per process | `WithSharding(shardId, totalShards)` | You already run a process manager and want to start each shard yourself |
| Distributed (experimental) | `WithDistributedCoordinator(...)` and `WithDistributedWorker(...)` | Very large bots spread over several machines |

If you are not sure, use `WithShards()`. It is the simplest way to run shards, and it can change the shard count while the bot runs.

### The simplest case

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithShards()                       // every shard in this process, count chosen by Discord
    .Build();

await bot.StartAsync();
```

That is all you need to run every shard the bot needs in one program. The next page explains the details.

## The pages

**Running shards**

- [Sharding In One Process](Sharding-In-One-Process): `WithShards`, `WithSharding`, changing the shard count.
- [Distributed Sharding](Distributed-Sharding): a coordinator and workers on several machines.
- [Distributed Failover](Distributed-Failover): what happens when a worker or the coordinator goes down.
- [Cluster Settings](Cluster-Settings): minimum cluster size, a worker's shard limit, the startup wait.
- [Cluster Login Permit](Cluster-Login-Permit): how a cluster spaces out its logins to Discord.

**Using shard information**

- [Shard Info And Shared Data](Shard-Info-and-Shared-Data): `bot.Shards`, `GetShardForGuild`, and `[ShardContext]` in your commands.

**When something goes wrong**

- [Sharding Troubleshooting](Sharding-Troubleshooting): log lines and what to do about them.

## Things that are true in every mode

- **Each process keeps its own cache.** A process knows only the servers of the shards it runs. For another server, ask Discord with a REST call such as `bot.GetGuildAsync(guildId)`.
- **A shard logs in with an IDENTIFY, and Discord limits those.** Discord allows `max_concurrency` logins every 5 seconds (usually 1) and a number per day. `bot.SessionStarts` shows how many are left. See `DiscordLimits` for the figures.
- **A server is on the shard `(guild_id >> 22) % shard_count`.** `ShardCalculator.CalculateShardId(guildId, totalShards)` works it out for you.
- **Changing the shard count moves servers to other shards.** Every shard logs in again, and events are missed while it does.

**Next steps**: [Sharding In One Process](Sharding-In-One-Process) | [Rate Limit Monitoring](Rate-Limit-Monitoring) | [Configuration](Configuration)
