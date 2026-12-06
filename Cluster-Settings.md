# Cluster Settings

> **For big bots only.** You need this when your bot is in 2,500 servers or more, or runs on several machines. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

The settings of a distributed cluster: the minimum cluster size, a worker's shard limit, and the fixed timings the cluster runs on, including the 50 second startup wait.

## Before you start

- A running [Distributed Sharding](Distributed-Sharding) setup, or the plan for one.
- The words from [Distributed Failover](Distributed-Failover): **member** (the coordinator or a worker), **lease** and **majority**.

There are two settings you can change. Everything else about timing is fixed.

## Minimum cluster size (coordinator)

Set this on the **coordinator** to the number of members the cluster normally has (the coordinator plus its workers).

```csharp
var coordinator = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithDistributedCoordinator("http://+:8443/")
    .WithMinimumClusterSize(3)      // the coordinator and two workers
    .Build();

await coordinator.StartAsync();
```

### Why it exists

A coordinator renews leases only while it has heard from **more than half of the members it knows**. A coordinator that has just started knows only itself and the workers that have reported since. Take a cluster of four machines (a coordinator and three workers). The coordinator restarts while it is cut off from most of them. It meets one new worker: that is 2 of 2, a majority. It would start shards. Meanwhile the other workers have chosen a temporary coordinator that still runs those shards. Every shard would run twice.

With `WithMinimumClusterSize(4)` the restarted coordinator needs to hear from more than half of **4**. Two members aren't enough.

### How it counts

The coordinator counts the larger of the members it knows and the minimum you set. It needs to hear from **more than half** of that number. Workers learn the minimum from the coordinator's replies, and use it too when they decide whether to take over (see [Distributed Failover](Distributed-Failover)). You set it only on the coordinator.

| Minimum | Members heard from needed |
|---------|---------------------------|
| 0 (the default: no minimum) | More than half of the members known |
| 3 | At least 2 |
| 4 | At least 3 |
| 5 | At least 3 |

### Mistakes

- **Setting it higher than the machines you have.** With a minimum of 10 and 3 machines, the coordinator can never hear from more than 5 members. No lease is renewed and no shard runs. The coordinator logs "has heard from N of M known members, and the minimum cluster size is S, so it needs more than ...: no lease is renewed and no shard runs until enough members report. Check that the minimum cluster size isn't larger than the machines the cluster has."
- **Setting it to the exact number, and then removing a machine.** Lower it, or the cluster can't renew leases.
- **Setting it too low.** A value of 1 or 2 does nothing a normal cluster doesn't already have.

The minimum is also written in the coordinator's start line: "Coordinator ... started on ...: 8 shards, max_concurrency 1, term ..., minimum cluster size 3".

## A worker's shard limit

By default the coordinator spreads shards evenly and gives a worker as many as its share. A worker can ask for a cap.

```csharp
var worker = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithDistributedWorker("http://machine-a:8443/", "http://machine-b:8081/", "worker-b")
    .WithWorkerShardLimit(8)        // never more than 8 shards on this worker
    .Build();

await worker.StartAsync();
```

- The limit must be 1 or more. Without it the worker has no limit.
- **The limits of all workers together must cover the shard count.** A shard that no worker has room for doesn't run. If 3 workers have a limit of 8 and Discord wants 32 shards, 8 shards don't run.
- The worker sends its limit with every heartbeat, so the coordinator keeps to it. If you lower the limit and restart the worker with the same ID, or a worker joins running more than its limit, the coordinator **takes the extra shards back** (idle ones first, then the highest numbers) and gives them to a worker with room. They start there once the first worker has stopped them. The coordinator logs "Worker ... has a limit of N shards but was assigned M: shards [...] are taken back and will be assigned elsewhere".
- The load balancer never moves a shard to a worker that is at its limit.

## The same settings in `DiscordBotOptions`

If you build the bot from options, the names are:

```csharp
public static DiscordBot CoordinatorFromOptions()
{
    return DiscordBot.FromOptions(new DiscordBotOptions
    {
        Token = "YOUR_BOT_TOKEN",
        Intents = DiscordIntents.Guilds,
        ShardMode = ShardMode.Distributed,
        WorkerListenUrl = "http://+:8443/",   // no CoordinatorUrl: this process is the coordinator
        MinimumClusterSize = 3
    });
}

public static DiscordBot WorkerFromOptions()
{
    return DiscordBot.FromOptions(new DiscordBotOptions
    {
        Token = "YOUR_BOT_TOKEN",
        Intents = DiscordIntents.Guilds,
        ShardMode = ShardMode.Distributed,
        CoordinatorUrl = "http://machine-a:8443/",
        WorkerListenUrl = "http://machine-b:8081/",
        WorkerId = "worker-b",
        WorkerMaxShards = 16
    });
}
```

Which role a process has depends on `CoordinatorUrl`: set, it is a worker that registers there. Not set, it is the coordinator, and `WorkerListenUrl` is the coordinator's listen address (default `http://+:8443/`). A worker's default listen address is `http://+:8080/`. `ShardId` and `TotalShards` are refused with `ShardMode.Distributed`, because the coordinator decides them. `FromOptions` also refuses a `WorkerMaxShards` below 1 and a negative `MinimumClusterSize`.

## The fixed timings

You can't change these. They are chosen so that a lease always ends before the coordinator gives its shards to someone else.

| What | Value | Meaning |
|------|-------|---------|
| Heartbeat | every 5 s | How often a worker checks in |
| Call timeout | 4 s | How long one call between nodes may take |
| Search for a coordinator | after 10 s, then every 2 s | When workers start looking for another coordinator |
| Majority window | 15 s | A member counts as heard from for this long |
| Lease | 30 s | A worker stops its shards after this long without a reply |
| Drop | 45 s | The coordinator frees a silent worker's shards after this long |
| Startup wait | 50 s | A new coordinator waits this long before it gives out shards nobody reports |
| Original probe | every 5 s | How often a temporary coordinator checks if the original is back |
| Balancing | every 10 s, cooldown 60 s | See [Distributed Sharding](Distributed-Sharding) |
| Login spacing | 5.5 s per bucket | See [Cluster Login Permit](Cluster-Login-Permit) |

**How they fit, as an example.** A worker is cut off from the network. At 30 s it stops its shards. At 45 s the coordinator gives them to another worker. The 15 s between those two is the margin that guarantees the old worker has stopped first.

These hold while the machines' clocks run at about the same speed and no program is paused for longer than the gaps between the values. A paused virtual machine can break that.

## The 50 second startup wait

A new coordinator knows nothing about shards that may already run on workers. So it waits 50 seconds before it hands out a shard that no worker reports running. Shards that workers report are kept at once. That wait is longer than the majority window plus the lease plus one call, so any lease an older coordinator granted is over by the time it ends.

For a brand new cluster, the wait is what you see as "shards start about 50 seconds after the coordinator starts". While it runs, each worker is given only the shards it reports running.

**The wait starts again** when the coordinator may have missed leases that someone else granted:

- It has a majority **after at least 15 seconds without one**. The 15 seconds are counted from the coordinator's start until its first majority. This is the case that surprises people: if the coordinator has no majority at the start (for example because you set a minimum cluster size and the workers join more than 15 seconds after it started), its **first** majority restarts the 50 second wait, counted from that moment. The shards then start 50 seconds after the workers joined, not 50 seconds after the coordinator started. The coordinator logs a warning: "it has a majority (none for N.Ns). Waiting 50s again before handing out shards no worker reports running; until then each worker is granted only the shards it runs". The "none for" time is counted from the coordinator's start when it had no majority yet, so it can look long.
- A worker joins whose last reply came from another coordinator, for example a temporary coordinator whose handoff to this one failed.

A coordinator that is alone has a majority of one, so a plain cluster with no minimum, whose workers join within 15 seconds, sees no restart.

When the wait ends: "Coordinator ...: startup wait over, assigning shards no worker reported".

## Clocks

Nodes sign every request with the time, and refuse a request that is more than 30 seconds from their own clock. Keep every machine's clock in sync, for example with NTP. If one drifts further, its requests get 401 and it can't join.

**Next steps**: [Cluster Login Permit](Cluster-Login-Permit) | [Distributed Failover](Distributed-Failover) | [Sharding Troubleshooting](Sharding-Troubleshooting)
