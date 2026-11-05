# Sharding

Discord requires sharding once a bot reaches 2,500 guilds. Each shard is one gateway connection that handles a slice of your guilds. SimpleDiscordDotNet can run shards in two ways:

| Mode | How it works | Good for |
|------|--------------|----------|
| No sharding (default) | One gateway connection | Bots under 2,500 guilds |
| One shard per process | You start one process per shard and manage them yourself | Medium bots that want simple deployment |
| Distributed (experimental) | A coordinator assigns shards to workers | Large bots spread across machines |

All modes work with Native AOT.

---

## No sharding

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .Build();

await bot.StartAsync();
```

---

## One shard per process

`WithSharding` starts one shard. To run four shards, start four processes.

```csharp
int shardId = int.Parse(args[0]);
int totalShards = int.Parse(args[1]);

var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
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

**One bot per process:** `DiscordContext` and `DiscordEvents` are static, so two `DiscordBot` instances in one process would overwrite each other. Run each shard in its own process.

**Startup pacing:** these processes don't know about each other. Discord allows `max_concurrency` identifies every 5 seconds (usually 1), so start them at least 5 seconds apart. A shard that identifies too early gets an invalid session and retries on its own.

---

## Distributed (experimental)

A coordinator process assigns shards to worker processes, watches their health, and moves shards when a worker fails or a new one joins. Workers run the shards and your command handlers.

```
┌───────────────┐
│  Coordinator  │  Reads the shard count from Discord
│               │  Assigns shards, monitors workers
└───────┬───────┘
        │
   ┌────┴─────┐
   │          │
┌──▼─────┐ ┌──▼─────┐
│Worker 1│ │Worker 2│
│Shards  │ │Shards  │
│0, 1    │ │2, 3    │
└────────┘ └────────┘
```

### Coordinator

```csharp
var coordinator = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .WithDistributedCoordinator(listenUrl: "http://+:8443/")
    .Build();

await coordinator.StartAsync();
```

The coordinator doesn't connect to the gateway or run your commands.

### Worker

```csharp
var worker = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .WithDistributedWorker(
        coordinatorUrl: "http://coordinator:8443/",
        listenUrl: "http://worker-1:8081/",
        workerId: "worker-1")
    .Build();

await worker.StartAsync();
```

Slash commands are found by the source generator as usual, and `ctx.ShardId` tells a handler which shard received the interaction.

**Use a real host in `listenUrl`.** The coordinator calls workers back at this address. If you listen on a wildcard like `http://+:8081/`, workers advertise their machine name instead, which only works if other nodes can resolve it.

### How shards are assigned

- The first worker gets every shard.
- Each new worker takes a fair share. Shards move from the busiest workers, which stop them first.
- When a worker misses heartbeats for 15 seconds, its shards go to the least loaded healthy workers.
- If no worker can take a shard, it waits for the next worker to register.
- The coordinator also moves shards off workers above 80% CPU or with gateway latency over 500ms.

A moved shard starts a new gateway session, so events for its guilds are missed during the move.

### Security

Every coordinator and worker endpoint requires an `X-Cluster-Secret` header. The secret is derived from your bot token with a one-way hash, so all nodes share it automatically and there's nothing to configure.

The secret is sent in plain text over `http://`. Someone who captures it can't get your bot token, but they could send cluster commands such as stopping shards. So:

- Keep cluster traffic on a private network, and firewall these ports from the internet.
- If traffic crosses an untrusted network, put a TLS-terminating proxy such as nginx or Caddy in front of each node.

`https://` listen URLs use `HttpListener`, which needs a certificate bound with `netsh http add sslcert` on Windows. On Linux, use a proxy for TLS.

### Limitations

- **No automatic coordinator failover.** If the coordinator goes down, workers keep running their shards, but nothing can register, rebalance, or recover failed workers until it's back. A restarted coordinator has no memory of the cluster, so restart the workers too.
- **Identify pacing is per worker.** Workers pace their own shards using Discord's `max_concurrency`, but two workers starting together can collide. Discord answers with an invalid session, and the shard retries.
- **Cache is per process.** A worker's cache holds only its own shards' guilds. There are no cross-worker cache queries.
- **Cache resets are process-wide.** If one shard's session is reset, the worker clears its whole cache and refills it from the gateway.

---

## Finding a guild's shard

```csharp
using SimpleDiscordNet.Sharding;

int shardId = ShardCalculator.CalculateShardId(guildId.ToString(), totalShards);
```

---

## Troubleshooting

### Workers don't get shards

- Check that the worker can reach `coordinatorUrl`, and that the coordinator started first.
- A `401` in the logs means the nodes are using different bot tokens.

### The coordinator can't reach a worker

Check the address in the coordinator's logs. If it's a machine name that doesn't resolve, set a reachable host in the worker's `listenUrl`.

### `HttpListener` access denied on Windows

Listening on `+` or `*` needs admin rights or a URL reservation:

```bash
netsh http add urlacl url=http://+:8081/ user=Everyone
```

---

**Next Steps**: [Rate Limit Monitoring](Rate-Limit-Monitoring) | [Configuration](Configuration)
