# Distributed Failover

> **For big bots only.** You need this when your bot is in 2,500 servers or more, or runs on several machines. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

What a cluster does when a worker or the coordinator goes down, and what that means for the way you lay your machines out. The goal is simple: **a shard never runs on two workers at once**, even when the network breaks.

## Before you start

- You have read [Distributed Sharding](Distributed-Sharding) and know the coordinator and workers.
- You know your machines. The most important question here is how many members your cluster has. The **members** are the coordinator plus every worker.

## The two ideas

**A lease.** Each worker checks in with the coordinator every 5 seconds. Each reply tells the worker which shards to run and renews its **lease**, which is its permission to run them. A worker that hears nothing for 30 seconds stops all its shards by itself.

**A majority.** The coordinator only renews leases while it has heard from **more than half of the members** in the last 15 seconds. This is what stops two coordinators from running the same shards when the network splits in two.

Those two ideas explain everything below.

## A worker goes quiet

A worker crashes, or its network is cut.

1. The worker itself: after 30 seconds without a reply it stops all its shards. It logs an error: "no coordinator has renewed the lease in 30s, stopping shards [...] so none can run twice".
2. The coordinator: after 45 seconds of silence it removes the worker and gives its shards to the other workers. It logs "Worker ... silent for 45s, removed; its shards [...] will be reassigned".

The 15 second gap is on purpose: by the time a shard moves, the old worker has already stopped it, even if that worker is still alive and only cut off.

A worker that stops normally (for example you stop the program) stops its shards and tells the coordinator, so its shards move at once.

## The coordinator goes down

This is the case the majority exists for.

1. After 10 seconds without a reply, a worker looks for a coordinator. It checks every 2 seconds.
2. If it finds none, it asks the other workers whether they have lost the coordinator too.
3. If **more than half of the members** have lost it, the earliest-joined of those workers starts a **temporary coordinator** inside its own process. The others switch to it. Its log line: "no coordinator reachable, took over as temporary coordinator (term N)".
4. Shards keep running. The timings are set so that this happens before the 30 second lease runs out.

If there is no majority, no one takes over. The worker logs "no coordinator found, and only N of M members have lost theirs, so none may take over. Check that workers can reach each other's listen URLs." After 30 seconds its shards stop.

The members are counted as the coordinator plus every worker the coordinator knows, or the [minimum cluster size](Cluster-Settings) if that is larger.

## The coordinator comes back

You start the coordinator again, or it comes back by itself. The temporary coordinator checks every 5 seconds whether the original is back. When it is, it hands the cluster back and the workers switch to the original on their own. You don't restart anything.

The returning coordinator doesn't know yet what the workers run, so it:

- keeps every shard a worker reports as running, and
- waits 50 seconds before it hands out any shard that no worker reports.

A temporary coordinator that has not heard from more than half of the members for 50 seconds steps down by itself.

## What the majority rule costs

| Layout (members) | The coordinator program stops | The machine of the coordinator dies |
|------------------|-------------------------------|--------------------------------------|
| Coordinator + 1 worker (2) | The worker stops its shards after 30 s. No takeover: 1 of 2 isn't more than half | Same |
| Coordinator and worker on machine A, worker on machine B (3) | A worker takes over: 2 of 3 | **No takeover.** Only 1 of 3 is left. Worker B stops its shards after 30 s |
| Coordinator alone on A, workers on B and C (3) | A worker takes over: 2 of 3 | A worker takes over: 2 of 3 |
| Coordinator + 3 workers on 4 machines (4) | A worker takes over: 3 of 4 | A worker takes over: 3 of 4 |

Plain advice:

- **One coordinator and one worker cannot survive losing the coordinator.** They work fine, but a lost coordinator means stopped shards until it is back.
- **Don't put the coordinator on a machine that also runs workers you depend on,** unless the workers on other machines are more than half of the members.
- **The coordinator runs no shard and no handlers,** so it can live on a small machine of its own.
- If the network splits into two equal halves, neither half has more than half, so every shard stops until the network heals. That is the price of never running a shard twice.
- With two or more workers on separate machines from the coordinator, the cluster can lose the coordinator, or one worker, and keep running.

A silent worker is only removed while the coordinator has its majority. Without one, a silent worker's shards stay assigned to it and don't move. The coordinator logs a warning, at most once a minute, naming the members it hasn't heard from.

## Restarting things on purpose

**A worker with the same ID.** A worker is stopped and started again with the same worker ID. If it stops cleanly it tells the coordinator, and its shards are free at once. If it crashed, the coordinator holds its shards until 45 seconds after its last heartbeat, because the old process might still run them. Then they start on the new process. The coordinator logs "Worker ... restarted (a new process uses its ID); ...".

**A worker with a new ID.** The old ID stays on the member list and counts toward the majority until the coordinator removes it. Keep worker IDs stable.

**The coordinator.** Restarting it is safe. It waits 50 seconds, keeps what the workers report, and hands out the rest. Workers keep their shards as long as they get a lease again within 30 seconds.

**A whole cluster restart.** Start the coordinator, then the workers. The first shards start about 50 seconds later. If you change the shard count, restart everything.

## A worked example

Three machines: A (coordinator), B and C (one worker each). 8 shards, so B and C run 4 each.

1. A's program crashes. B and C each log that a heartbeat to the coordinator failed, and after about 10 seconds they start looking for a coordinator.
2. B and C ask each other: both have lost the coordinator. 2 of 3 members is more than half.
3. B joined the cluster first, so B starts the temporary coordinator. C follows it. B and C keep their shards.
4. You restart A's program. Within about 5 seconds the temporary coordinator sees it and hands the cluster back. B and C report their shards to A.
5. A waits 50 seconds before it hands out any shard nobody reports. There are none, so nothing changes.

Now the same cluster, but A's whole machine loses power for good. Steps 1 to 3 are the same. The cluster runs with a temporary coordinator on B until you bring a coordinator back.

## Common mistakes

- **A cluster of two machines with the coordinator on one of them.** It can't survive that machine. Use a third machine, or accept the stop.
- **Workers that can't reach each other.** The takeover can't count its votes.
- **Changing worker IDs on restart.** The old ones fill the member list.
- **Not watching the log.** Every case above writes a line you can search for. See [Sharding Troubleshooting](Sharding-Troubleshooting).

**Next steps**: [Cluster Settings](Cluster-Settings) | [Cluster Login Permit](Cluster-Login-Permit) | [Sharding Troubleshooting](Sharding-Troubleshooting)
