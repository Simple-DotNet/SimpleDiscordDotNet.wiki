# Statistics

> **Advanced tool.** Any bot can use this, but most don't need it. If you are just starting, see [Getting Started](Getting-Started) and [Choosing Your Setup](Choosing-Your-Setup).

Figures about the bot while it runs: events per second, REST calls, 429s, how fast it answers commands, and how many logins it has left today.

## Before you start

- Statistics are on the bot object (`bot.GetStatistics()` and the others below). Code that does not hold the bot can't read them, on purpose.
- The figures cover this process only. With [distributed sharding](Distributed-Sharding) each worker reports its own shards.
- In raw mode, command-reply figures such as `MissedInteractions` are not counted ([Raw Mode](Raw-Mode)).
- Handler code that wants its own shard's figures (not the whole bot's) uses a `[ShardContext]` parameter. See [Shard Info and Shared Data](Shard-Info-and-Shared-Data).

## A simple example

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Statistics;

public static class StatsSimple
{
    public static void Print(DiscordBot bot)
    {
        BotStatistics stats = bot.GetStatistics();

        Console.WriteLine($"{stats.ServerCount} servers, {stats.RestCalls} REST calls, {stats.Rest429s} rate limited");
        foreach (ShardStatistics shard in stats.Shards)
            Console.WriteLine($"Shard {shard.Id}/{shard.Total}: {shard.Status}, {shard.LatencyMs} ms, {shard.EventsPerSecond} events/s");
    }
}
```

`GetStatistics()` reads the figures at that moment (`stats.Timestamp`). Call it when you need it, for example once a minute for a dashboard.

## What is in `BotStatistics`

| Field | Meaning |
|-------|---------|
| `Shards` | One `ShardStatistics` for each shard this process runs |
| `ServerCount` | Servers statistics are kept for. A server no connection here has, with nothing counted for 10 minutes, is dropped (checked once a minute) |
| `RestCalls`, `Rest429s` | REST calls since the bot started, and how many Discord answered with 429 |
| `InvalidRequestsLast10Minutes` | Replies of 401, 403 or 429 in the last 10 minutes. Discord blocks an IP address for a while after 10,000 in 10 minutes, so keep this far below |
| `RateLimitedBuckets` | REST rate-limit groups that are used up right now |
| `SessionStarts` | Fresh logins left today (see below), or `null` if not read yet |

## What is in `ShardStatistics`

| Field | Meaning |
|-------|---------|
| `Id`, `Total`, `Status` | Which shard, how many in all, and its `ShardStatus` |
| `LatencyMs` | Time for Discord to answer a heartbeat. `-1` until the first answer on the current connection |
| `EventsPerSecond`, `CommandsPerSecond` | Events and interactions received in the last second |
| `EventsByType` | Events since the shard started, by Discord's name (such as `MESSAGE_CREATE`). Up to 256 names are counted on their own; more, and names over 64 characters, go under `(other)` |
| `GatewaySendsLastMinute`, `GatewaySendLimit`, `SendsWaiting` | Messages the bot sent on this connection in the last 60 seconds, the most the library sends per 60 seconds, and sends waiting because that was reached |
| `Reconnects`, `Resumes` | Times the connection was opened again, and times Discord let it pick up its old session |
| `LastCloseCode`, `LastCloseAt` | The last close code Discord sent (0 if none) and when |
| `GuildCount` | Servers on this shard |
| `RestCalls`, `Rest429s` | REST calls about this shard's servers, a running total |

## Figures for one server

```csharp
ServerStatistics? s = bot.GetServerStatistics(guildId);
if (s is not null)
    Console.WriteLine($"{s.EventsPerSecond} events/s, {s.RestCalls} REST calls, replies take {s.InteractionReplyMs:F0} ms");
```

`GetServerStatistics` returns `null` until the bot has seen the server. `bot.GetAllServerStatistics()` returns every server; for 10,000 servers that builds 10,000 records, so don't call it many times a second.

| `ServerStatistics` field | Meaning |
|-------------------------|---------|
| `ShardId` | The shard the server is on, or `-1` while the shard count is not known yet |
| `EventsPerSecond`, `Events` | Events from this server, in the last second and in all |
| `GatewaySends` | Gateway messages the bot sent for this server (member requests and so on). Only counted after the send went out |
| `RestCalls`, `Rest429s`, `RestErrors` | REST calls about this server, the 429s, and the calls that failed another way or got no answer |
| `RestResponseMs` | Recent REST response time, including waits for rate limits |
| `EventDelayMs` | Recent time from Discord creating a message or command to the bot receiving it. It reads the item's ID, so it depends on this machine's clock being right |
| `InteractionReplyMs` | Recent time from receiving a command to Discord's answer to the first reply it accepted. It includes that reply's round trip, so it reads a little higher than when Discord got it. Discord allows 3000 |
| `InteractionsAnswered` | Interactions whose first reply Discord accepted (a 2xx answer) |
| `SlowReplies` | Of those, replies that took more than 2.5 seconds |
| `MissedInteractions` | Interactions with no accepted reply within 3 seconds: none was sent, or each was refused (for example a 404 after the token expired). The user saw "The application did not respond" |
| `MemberRequestsWaiting` | Member list requests for this server still waiting for Discord |

## A medium example: get warned

`StatisticsWarning` is raised when a figure crosses a warning level. Each kind is raised at most once a minute for the same shard or server.

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Statistics;

public static class StatsWarnings
{
    public static void Watch(DiscordBot bot)
    {
        bot.StatisticsWarning += (_, w) =>
        {
            Console.WriteLine($"[{w.Kind}] {w.Message}");
            if (w.Kind == StatisticsWarningKind.MissedInteraction && w.GuildId is { } guild)
                Console.WriteLine($"  Server {guild} missed a command; value {w.Value}, limit {w.Limit}");
        };
    }
}
```

| `StatisticsWarningKind` | Raised when |
|-------------------------|-------------|
| `GatewaySendsNearLimit` | A shard used 90% of its gateway sends for the minute |
| `SlowInteractionReply` | A reply to a command took more than 2.5 seconds (Discord allows 3) |
| `MissedInteraction` | A command got no reply within 3 seconds |
| `RestRateLimited` | Discord answered a REST call with 429 |
| `InvalidRequestsHigh` | 401, 403 and 429 replies passed 5,000 in 10 minutes, half of the 10,000 at which Discord blocks the IP address |

## Logins left today

A bot may log in (IDENTIFY) only so many times a day, and every shard that logs in fresh uses one. At the limit Discord ends every session.

```csharp
SessionStartLimit? logins = bot.SessionStarts;
if (logins is { Remaining: < 10 })
    Console.WriteLine($"Only {logins.Remaining} of {logins.Total} logins left until {logins.ResetsAt}");

bot.SessionStartsLow += (_, e) =>
    Console.WriteLine($"Logins running low: {e.Limit.Remaining} left");
```

`SessionStarts` is Discord's last figure minus the fresh logins this process made since. It is `null` until it has been read at start, and always `null` on a distributed coordinator, which logs no shard itself (each worker counts its own). `SessionStartsLow` is raised once per reset period when the logins left fall to 5% of the total or 5 logins, whichever is more. `MaxConcurrency` is how many shards may log in at the same time, every 5 seconds.

## Common mistakes

- Reading `GetAllServerStatistics()` in a loop on a bot in thousands of servers.
- Trusting `EventDelayMs` on a machine whose clock is wrong.
- Reading statistics on a distributed coordinator: it runs no shard, so `Shards` is empty.
- Expecting the figures to survive a restart. They are in memory only.

## Next steps

- [Rate Limit Monitoring](Rate-Limit-Monitoring) for buckets and 429 events
- [Traffic Control](Traffic-Control) to act on a heavy server
- [Server Index](Server-Index) to find a server by name or label
