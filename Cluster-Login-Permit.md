# Cluster Login Permit

> **For big bots only.** You need this when your bot is in 2,500 servers or more, or runs on several machines. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

How a distributed cluster keeps its workers from logging in to Discord at the same time. There is nothing to set up: it works by itself on every worker.

## Before you start

- A [Distributed Sharding](Distributed-Sharding) cluster with a coordinator and at least one worker.
- A rough idea of **IDENTIFY**: the message a shard sends to Discord to log in. Discord allows `max_concurrency` of them every 5 seconds for the whole bot (`max_concurrency` is usually 1). A shard that logs in too early gets an "invalid session" answer and has to try again.

## The problem

Each worker spaces the logins of its own shards. But two workers don't know about each other's logins. If both start a shard at the same moment, Discord gets two logins in the same 5 seconds and refuses one. The shard then tries again, which wastes time.

## What the cluster does

Before each fresh login of a shard, the worker asks the coordinator for a **permit**. Then it sends the login and tells the coordinator it did.

- The coordinator gives a permit for a `max_concurrency` bucket (the bucket of a shard is `shard % max_concurrency`) only **5.5 seconds** after the previous permit or reported login of that bucket, on **any** worker. The extra half second covers the time a reply needs to reach the worker.
- If the bucket isn't free, the coordinator says how long to wait. The worker asks again then.
- This covers every fresh login, also the ones after an invalid session and after reconnects that start a new session. A resume is not a login and needs no permit.
- A worker first waits for its own spacing (the same one a single process uses), then asks for the permit.

You can see nothing of this in normal running, except that logins in a cluster come one at a time, 5.5 seconds apart per bucket.

The coordinator also staggers when it lets a worker **start** a shard, using the same 5.5 seconds per bucket across the whole cluster. So at startup, workers don't all begin at once.

## If no coordinator answers

A login must never be stopped for ever just because the coordinator is down. If a worker can't get an answer, it falls back to its own spacing and goes ahead. That happens when:

- the worker has no coordinator that accepted its heartbeat in the last 10 seconds, or
- the call to the coordinator fails or times out, or
- the coordinator doesn't know the route.

When it happens, the worker logs **once** at Information level, for example:

```
Worker worker-b: no coordinator gave a login permit (<reason>); shard 3 and the shards after it log in on this worker's own spacing until one does
```

When a coordinator answers again, it logs once: "a coordinator answers login permits again".

Falling back has a small risk: two workers might log in within the same 5 seconds, and Discord answers one with an invalid session. The shard then tries again by itself. Nothing breaks.

The same holds after a takeover. A temporary coordinator starts with no memory of the logins the earlier coordinator saw, so a login in the first 5.5 seconds after a takeover isn't spaced against them.

A worker that hosts the temporary coordinator asks it in-process, with no network call.

## Worked example

A cluster has 2 workers and 4 shards, and `max_concurrency` is 1. All shards are in one bucket.

1. Worker A has shards 0 and 1, worker B has shards 2 and 3. They all want to log in.
2. The coordinator gives shard 0 a permit. A sends the login and reports it.
3. B asks for shard 2. The coordinator answers "wait 5.5 seconds" (minus the time that has passed).
4. B asks again and gets the permit. It logs in. Then shards 1 and 3 follow, one every 5.5 seconds.

With `max_concurrency` 4 there are 4 buckets, and shards 0, 1, 2 and 3 can log in at about the same time because each is in its own bucket.

If the coordinator dies in step 3, B logs the line above once, as soon as it knows no coordinator answers, and logs in on its own spacing.

## Details and limits

- A permit reserves its bucket until the worker reports the login sent. If the worker dies holding it, the hold ends after **34 seconds** (the 4 second call time plus the 30 seconds a connection may wait for Discord's HELLO), or sooner when the worker is removed or replaced. It can't block a bucket for good.
- Asking again for the same shard (a login that failed) replaces its own permit.
- The coordinator refuses a permit for a shard the worker doesn't run (403) and for a worker it doesn't know or that runs a different shard count (409). The worker asks again after a heartbeat. This shows up only at Debug level.
- There is no queue between workers. If two ask at the exact moment a bucket is free, the first one the coordinator handles wins.
- **Upgrade all nodes together.** The permit uses two new cluster routes, so a worker and a coordinator of different versions don't agree.
- The permit spaces logins in the cluster. It does not raise Discord's limits: the number of logins per day is still limited. See `bot.SessionStarts` and [Sharding In One Process](Sharding-In-One-Process).

**Next steps**: [Cluster Settings](Cluster-Settings) | [Distributed Failover](Distributed-Failover) | [Sharding Troubleshooting](Sharding-Troubleshooting)
