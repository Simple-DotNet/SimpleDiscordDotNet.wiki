# Distributed Sharding

> **For big bots only.** You need this when your bot is in 2,500 servers or more, or runs on several machines. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

Run your shards on several machines. One program, the **coordinator**, hands the shards out. The other programs, the **workers**, run them. This mode is **experimental**.

## Before you start

- You need [Sharding In One Process](Sharding-In-One-Process) first in your mind: this mode only pays off when one machine can't carry all shards. For most bots `WithShards()` is simpler.
- The same bot token on every machine. The nodes find each other with it (see "How nodes trust each other" below).
- A network where every node can reach every other node. See "The network" below.
- The machines' clocks agree to within 30 seconds (use NTP).
- The same library version everywhere. **Upgrade all nodes together**: nodes of different versions don't understand each other.

## Who does what

- The **coordinator** reads the shard count from Discord, gives shards to workers, watches them and moves shards when a worker leaves or joins. It does not connect to the gateway and does not run your commands.
- A **worker** runs the shards the coordinator gives it, and your command handlers for the servers on those shards. Put your normal bot code on workers.

```
┌───────────────┐
│  Coordinator  │  Reads the shard count from Discord
│               │  Assigns shards, watches workers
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

## The simple setup: one coordinator, one worker

Machine A runs the coordinator. It listens on port 8443.

```csharp
var coordinator = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithDistributedCoordinator(listenUrl: "http://+:8443/")
    .Build();

await coordinator.StartAsync();
```

Machine B runs a worker. It tells the worker where the coordinator is, and where the worker itself can be reached.

```csharp
var worker = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithDistributedWorker(
        coordinatorUrl: "http://machine-a:8443/",
        listenUrl: "http://machine-b:8081/",
        workerId: "worker-b")
    .Build();

await worker.StartAsync();
```

Start the coordinator first, then the workers. About 50 seconds after the coordinator starts, it gives the shards out and the worker's shards begin to connect. That wait is on purpose: it lets workers that are already running report what they run (see [Cluster Settings](Cluster-Settings)).

A worker started before the coordinator is ready logs "coordinator at ... not reachable yet, retrying in the background" and keeps trying.

With one worker, the cluster works but can't survive the coordinator going down. Read [Distributed Failover](Distributed-Failover) before you run it for real.

## A two-machine setup with logs

Here machine A runs the coordinator and a worker, and machine B runs a second worker. All three are members of the cluster.

On machine A, the worker (the coordinator from above runs as a second program on the same machine, on port 8443):

```csharp
DiscordEvents.Log += (_, msg) => Console.WriteLine($"[{msg.Level}] {msg.Message}");

var worker = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithDistributedWorker("http://machine-a:8443/", "http://machine-a:8081/", "worker-a")
    .Build();

worker.ShardConnected += (_, e) => Console.WriteLine($"This worker now runs shard {e.ShardId}");

await worker.StartAsync();
```

Machine B uses the worker from the simple setup. With 4 shards and two workers, each worker ends up with two shards.

Use `using SimpleDiscordNet.Events;` for `DiscordEvents`. The log shows the whole story: "Coordinator coordinator started ...", "Worker worker-a joined at ...", "Assigned shards [0, 1] to worker-a", and so on.

This layout survives the **coordinator program** crashing: both workers still run, and one of them takes over. It does **not** survive machine A dying, because then two of the three members are gone. See [Distributed Failover](Distributed-Failover) for the rule and for layouts that do.

## Addresses

- **`listenUrl` of the coordinator** is where it listens. `http://+:8443/` means every network address of the machine on port 8443.
- **`coordinatorUrl` of a worker** is the address the worker calls. It must be one the worker can reach, such as the machine's name or IP.
- **`listenUrl` of a worker** is where the worker listens, and the address it tells the others. Use a host name or IP the other nodes can reach. If you use a wildcard like `http://+:8081/`, the worker tells the cluster its machine name instead, which only works if the others can resolve that name.
- All cluster addresses are `http://`. An `https://` listen address is refused. See "How nodes trust each other" for why this is safe on a private network.
- No Windows URL reservation or certificate setup is needed.

## The network

Every worker must be able to reach the coordinator **and every other worker**. Workers call each other when the coordinator is down; without that, no worker can take over. Open the ports you chose (here 8443 and 8081) between the machines. Keep them closed to the internet.

## Worker IDs

The worker ID names a worker in the cluster. The rules:

- 1 to 128 characters, with no spaces, control characters or invisible formatting characters.
- Not `coordinator`. That is the coordinator's own ID. The builder throws if you use it.
- Without one, the worker makes an ID from the machine name and the port of its `listenUrl`, for example `BUILD01-8080`.
- **The ID must be the same every time the same worker starts.** A worker that restarts under a new ID joins as a new member. The old ID stays on the member list and still counts toward the majority the coordinator needs (see [Distributed Failover](Distributed-Failover)) until the coordinator removes it.
- **Two workers must not share an ID.** Two machines with the same name that listen on the same port get the same default ID. Set `workerId` by hand there. Otherwise the one that started earlier is refused (the coordinator answers 409) and runs no shard.
- Don't put a random part or a container ID in the ID.

## How shards are given out

- A new cluster waits 50 seconds after the coordinator starts, then shares the shards evenly. Shards a worker already runs (for example after the coordinator restarts) are kept straight away.
- A new worker takes a fair share. The shards come from the busiest workers.
- A moving shard always stops on its old worker before it starts on the new one, so a shard never runs twice.
- Every 10 seconds the coordinator looks for a worker that is above 80% CPU, or has a shard whose gateway latency is over 500 ms. It moves one shard off such a worker to a worker below 60% CPU. It moves at most one shard a minute off the same worker, and doesn't move the same shard again within a minute. A worker with only one shard is left alone.
- A worker that stops normally stops its shards and tells the coordinator, so they move at once.
- `WithWorkerShardLimit` caps how many shards a worker gets. See [Cluster Settings](Cluster-Settings).
- A shard Discord closes for good (a wrong token, a wrong shard count, intents Discord refuses) stays with its worker with the status `Failed`. It is not started elsewhere, where Discord would refuse it the same way.

A moved shard starts a new gateway session, so events of its servers are missed during the move. The old worker removes that shard's servers from its cache when the shard stops.

The shard count is read from Discord once, when the coordinator starts, and kept while it runs. To change it, restart the cluster (the library's own log says "Restart the cluster to change the shard count"). A worker that finds the coordinator now runs another shard count stops its shards and restarts them with the right one.

Logins to Discord are spaced out across the whole cluster. See [Cluster Login Permit](Cluster-Login-Permit).

## How nodes trust each other

Every node has the bot token, so the library makes a cluster key from it with a one-way hash. There is nothing to configure, and the key can't be turned back into the token.

- Every request is signed with the key and carries the time and a one-off number. A node refuses a request that is more than 30 seconds old, or that it has seen before. Replies are signed too. Someone on the network can't send cluster commands, replay a request or fake a reply.
- Message bodies are encrypted with a fresh key that the two nodes agree on before their first call (ECDH, then AES-GCM). A session key lasts an hour.
- The routes, the timing and the size of messages stay visible. That is why you still keep cluster ports on a private network or behind a firewall.

On Linux, cluster encryption needs AES-GCM, which comes from OpenSSL 1.1 or later. Without it, creating the node's cluster server throws a `PlatformNotSupportedException` that says so.

## Limits

- **Clocks must agree** to within 30 seconds, or nodes refuse each other's requests (401).
- **The cache is per process.** A worker's cache holds only the servers of its own shards. There are no cross-worker cache queries. Use REST calls such as `bot.GetGuildAsync(guildId)`.
- **Everyone upgrades together.** A cluster of mixed versions will not work.
- **The coordinator isn't a command host.** It runs no shard and no handlers.

## Common mistakes

- Starting workers with `listenUrl: "http://+:8081/"` on machines the others can't resolve by name. Give a reachable host.
- Opening the port to the coordinator but not between workers.
- Giving two machines the same worker ID.
- Using a different bot token on one node. Its requests are refused with 401.

**Next steps**: [Distributed Failover](Distributed-Failover) | [Cluster Settings](Cluster-Settings) | [Sharding Troubleshooting](Sharding-Troubleshooting)
