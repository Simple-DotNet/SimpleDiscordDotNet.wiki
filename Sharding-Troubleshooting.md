# Sharding Troubleshooting

> **For big bots only.** You need this when your bot is in 2,500 servers or more, or runs on several machines. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

Log lines you may see when you shard, what they mean, and what to do. The text of each line below is what the library writes (the parts that change, such as names and numbers, are shown as words).

## Before you start

Turn the log on, so you can see the lines. The library raises each line through `DiscordEvents.Log`:

```csharp
DiscordEvents.Log += (_, msg) => Console.WriteLine($"[{msg.Level}] {msg.Message}");
```

You need `using SimpleDiscordNet.Events;`. Search the log for the start of a line, for example `Worker worker-b`, `Coordinator coordinator` or `Shard 3/8`.

---

## Starting shards in one process

### "Discord requires more shards for this bot (sharding required)"

Discord closed the connection with code 4011. A shard can carry fewer than 2,500 servers. The shard stops and doesn't reconnect.

**Do:** use `WithShards()` so the bot runs the count Discord recommends. If the bot already shards, raise the count: with `WithShards` call `RestartWithShardCountAsync(newCount)`, with `WithSharding` restart every process with a larger total. See [Sharding In One Process](Sharding-In-One-Process).

### "Starting N shards needs N gateway logins, and only M are left until ..."

A warning when the bot starts with `WithShards`. Discord limits fresh logins per day, and fewer are left than shards to start. Shards past that number won't log in until the reset time shown.

**Do:** wait, or start fewer shards. `bot.SessionStarts` shows what is left.

### "Restarting N shards needs N gateway logins, and only M are left ..."

`RestartWithShardCountAsync` throws this `InvalidOperationException` before it stops anything.

**Do:** wait for the reset, or call it with `force: true` if you accept shards staying offline until then.

### "Shard X of N didn't start: ..."

An error. That shard failed to start. The others kept starting, and `StartAsync` throws an `AggregateException` at the end that lists every failure.

**Do:** read the reason after the colon. Call `StartAsync` again to start only the missing shards.

### A shard gets an invalid session when processes start together

With `WithSharding`, the processes don't know each other. Discord allows `max_concurrency` logins every 5 seconds.

**Do:** start them at least 5 seconds apart. The shard that logged in too early tries again by itself.

### "Couldn't read the session-start limit from Discord: ..."

A warning. The bot couldn't read its remaining logins at start. It still runs. `bot.SessionStarts` stays null until a read succeeds.

---

## Joining a cluster

### "Worker ...: coordinator at ... not reachable yet, retrying in the background"

The worker started but couldn't reach `coordinatorUrl` on its first try. It keeps trying.

**Do:** start the coordinator first, check the address and port, and check the firewall between the machines.

### "Worker ...: heartbeat to ... failed (...)"

The worker's check-in failed. It is logged once for each outage, with the reason in parentheses:

- `returned 401`: the nodes don't share a key, or a clock is off. Use the **same bot token** on every node, and keep the clocks within 30 seconds (NTP). On the other side you see the next line.
- `it is out of date: ...`: the coordinator answered 409. Read the text. It names a newer process with the same worker ID, a newer coordinator, or a process that started before the live one.
- A timeout or "connection refused": the coordinator isn't there. See [Distributed Failover](Distributed-Failover).

### "Rejected a cluster request from ..., unsigned or stale" (also: "wrongly signed or repeated", "body doesn't match its signature")

A node refused a request that didn't pass the signature check. Further refusals are counted and logged at most once a minute.

**Do:** the usual cause is a different bot token or clocks more than 30 seconds apart. It can also be something that isn't a cluster node calling the port. Keep cluster ports away from the internet.

### "Machines with the same name and listen port get the same default ID: set WorkerId by hand"

Two workers have the same worker ID, so the one that started earlier is refused (409) and runs no shard. The coordinator also logs "Worker ...: a process that started before the live process with this ID was refused ...".

**Do:** give every worker its own `workerId`. Keep it the same on every start of the same worker. See [Distributed Sharding](Distributed-Sharding).

### The worker connects but gets no shards

- On a new cluster, shards start about 50 seconds after the coordinator starts. Wait, and look for "startup wait over, assigning shards no worker reported".
- The coordinator may have no majority (next item).
- All workers may have a shard limit that is too low (see below).

### Starting throws because the port is in use, or "isn't an address"

A node can't listen on its `listenUrl`. Pick a free port, or check the address: it must be `http://` plus host and port, with no path (`http://+:8443/`). An `https://` address is refused: "Cluster addresses use http:// ...". No URL reservation or certificate is needed on Windows. The start can be tried again.

### "Cluster encryption needs AES-GCM, which this machine doesn't support"

On Linux, cluster encryption comes from OpenSSL. **Do:** install OpenSSL 1.1 or later.

---

## Shards that don't run

### "Coordinator ... has heard from N of M members and needs more than H, so no lease is renewed and no shard runs. Not heard from in the last 15s: ..."

The coordinator has heard from half of the cluster or fewer. It renews no leases, so shards stop on the workers after 30 seconds. The names are the members it hasn't heard from.

**Do:** find out why those workers are silent (crashed, cut off, or restarted under a new worker ID). A worker that restarts under a new ID leaves its old ID on the list, so keep IDs stable. See [Distributed Failover](Distributed-Failover).

### "... the minimum cluster size is S, so it needs more than H: no lease is renewed and no shard runs until enough members report"

The [minimum cluster size](Cluster-Settings) is higher than the machines you run.

**Do:** lower `WithMinimumClusterSize`, or start the missing machines.

### "Worker ...: no coordinator has renewed the lease in 30s, stopping shards [...] so none can run twice"

An error, on purpose. A worker that can't reach a coordinator stops its shards, so a shard can never run in two places.

**Do:** bring a coordinator back, or make sure a worker can take over. Check the next lines.

### "Worker ...: no coordinator found, and only N of M members have lost theirs, so none may take over. Check that workers can reach each other's listen URLs."

No worker can start a temporary coordinator, because not enough members lost the coordinator and can say so. One coordinator with one worker can never take over.

**Do:** check that workers can reach each other's `listenUrl` (and that it is a name or IP they can resolve), and check the layout in [Distributed Failover](Distributed-Failover).

### "Worker ...: has a limit of N shards but was assigned M ... taken back"

A worker's shard limit is lower than what it had. The coordinator moves the extra shards. If **no** worker has room, those shards don't run. **Do:** raise a limit or add a worker. See [Cluster Settings](Cluster-Settings).

---

## Normal events worth knowing

| Line | Meaning |
|------|---------|
| "Worker ... joined at ..., running [...], assigned [...]" | A worker registered |
| "Assigned shards [...] to ..." | The coordinator gave shards to a worker |
| "Moving shard X from A to B: ..." | The load balancer or a join moved a shard |
| "Worker ... no coordinator reachable, took over as temporary coordinator (term N)" | A worker started a temporary coordinator |
| "Temporary coordinator ... handed back to the original coordinator at ..." | The original is back |
| "Temporary coordinator ... stepped down: ..." | It lost its majority or a newer coordinator exists |
| "Worker ... restarted (a new process uses its ID); ..." | A worker with the same ID started again. Its shards move after the old process has surely stopped, up to 45 seconds after its last heartbeat |
| "Worker ... silent for Ns, removed; its shards [...] will be reassigned" | The coordinator dropped a silent worker |
| "Coordinator ...: it has a majority (none for N.Ns). Waiting 50s again ..." | The startup wait restarted. See [Cluster Settings](Cluster-Settings) |
| "Worker ...: shard count changed from A to B, restarting its shards" | The coordinator runs another shard count, so the worker restarts its shards |
| "Worker ...: no coordinator gave a login permit (...); shard X ... log in on this worker's own spacing" | No coordinator answered. See [Cluster Login Permit](Cluster-Login-Permit) |

### "Keeping the cluster's N shards from the handoff; Discord now suggests M. Restart the cluster to change the shard count."

A coordinator that took the cluster back keeps the shard count the cluster runs. The shard count is read from Discord once, when the coordinator starts. **Do:** to change it, restart the cluster.

### "Couldn't read the shard count from Discord (...). Trying again in Ns."

The coordinator couldn't call Discord at start. It retries a few times, then throws "Couldn't read the shard count from Discord after N tries". **Do:** check the machine's internet access and the token.

---

## Shard information

- **A `[ShardContext]` parameter is always null.** The owner shares nothing by default. Call `bot.ShareShardData` or `bot.ShareShardDataWithAllServers`. See [Shard Info And Shared Data](Shard-Info-and-Shared-Data).
- **Build error SDN013.** `[ShardContext]` must be on an interaction handler, and the type must be `ShardInfo?`.
- **A server's `ShardId` is -1.** This process doesn't know the shard count yet (a distributed worker with no shard so far).
- **`GetShardForGuild` returns null.** Another process runs that server's shard, or the count isn't known yet.
- **`bot.Shards` is empty on the coordinator.** That is normal: it runs no shard.

---

## Old advice that no longer applies

- "`HttpListener` access denied on Windows, use `netsh http add urlacl`." Cluster nodes use the library's own server. No URL reservation is needed.
- "Cluster traffic is only signed." Message bodies are encrypted as well. See [Distributed Sharding](Distributed-Sharding).

**Next steps**: [Sharding](Sharding) | [Distributed Failover](Distributed-Failover) | [Cluster Settings](Cluster-Settings)
