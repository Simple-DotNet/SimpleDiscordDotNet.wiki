# Traffic Control

> **Advanced tool.** Any bot can use this, but most don't need it. If you are just starting, see [Getting Started](Getting-Started) and [Choosing Your Setup](Choosing-Your-Setup).

Share Discord's request limits fairly between servers, and slow down a server that uses far more than its share.

## Before you start

- You need this only for a bot in many servers, or one that hosts other bots. A small bot can skip it: the defaults already protect it.
- Discord gives one bot 50 REST calls per second in total, and the library already waits for that limit and for each route's limit ([Rate Limit Monitoring](Rate-Limit-Monitoring)). Traffic control decides **who goes first** and **who has to wait** when the bot is at its limit.
- Traffic control is on the bot object only (`bot.Traffic`). Code that doesn't hold the bot object can't reach it, on purpose.
- Replies to commands and buttons (interaction replies and their follow-ups) are never capped, so users always get an answer.

## The ideas in plain words

- **Priority.** When the global limit is reached, waiting calls go out in this order: `High` (things a person is waiting for, such as command replies), `Normal` (everything else) and `Low` (background work such as bulk jobs and member lists). Within one level, servers take turns.
- **Rule.** A cap and a priority you set for one server or one channel (`TrafficRule`). A channel's rule wins over its server's.
- **Heavy server.** Each server's fair share is the global limit divided by the servers making calls. A server that makes several times its share for a while is moved through stages: `Normal`, `Watched`, `HeldBack`, and, only if you turn it on, `SlowMode`. A held-back server's calls (not command replies) get low priority and a cap.

## A simple example: cap one noisy server

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Rest;

public static class TrafficSimple
{
    public static void CapServer(DiscordBot bot, ulong guildId)
    {
        // At most 120 calls a minute for this server; its own waiting calls just wait
        bot.Traffic.SetServerRule(guildId, new TrafficRule { CallsPerMinute = 120 });
    }
}
```

`CallsPerMinute` must be at least 1, or `null` for no cap. `RemoveServerRule(guildId)` takes the rule away again.

What happens to a call over the cap is the rule's `AtCap`:

| `AtCap` | Meaning |
|---------|---------|
| `AtCapAction.Wait` (default) | The call waits until the cap has room |
| `AtCapAction.Merge` | For messages sent through a [message queue](Message-Queues): the message waits and the lines that arrive meanwhile are joined into it. Other calls wait |
| `AtCapAction.Drop` | The call is not sent and throws `RestCallDroppedException`, which has `RetryAfter` when known |

Other `TrafficRule` settings: `Priority` (for calls that aren't command replies), `Exempt` (never treat this server as heavy; its own cap still applies) and `AlwaysHeldBack`.

## Heavy server settings

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Rest;

DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds)
    .WithHeavyServers(new HeavyServerSettings { WatchAt = 3, HoldBackAt = 8, HeldBackCallsPerMinute = 30 })
    .Build();

// Change them while the bot runs
bot.Traffic.HeavyServers = bot.Traffic.HeavyServers with { HoldBackAt = 6 };

// Be told when a server changes stage
bot.Traffic.StageChanged += (_, e) =>
    Console.WriteLine($"{e.GuildId}: {e.From} -> {e.To} ({e.CallsPerSecond:F1} calls/s, fair share {e.FairShare:F1})");
```

| Setting | Default | Meaning |
|---------|---------|---------|
| `Enabled` | true | `false` turns tracking off |
| `WatchAt` | 3 | Watched at this many times the fair share, averaged over about 10 seconds |
| `HoldBackAt` | 5 | Held back at this many times the fair share, averaged over about 1 minute |
| `MinimumCallsPerSecond` | 1 | A server below this is never heavy, however small the fair share is |
| `HeldBackCallsPerMinute` | 60 | Calls a minute a held-back server may make (command replies excluded) |
| `CalmPeriod` | 5 minutes | Time below Watched before a server moves down one stage |
| `SlowModeEnabled` | false | Turn on Discord's slow mode in the server's busiest channels while its members flood messages |
| `SlowModeMessagesPerSecond`, `SlowModeSeconds`, `SlowModeChannels` | 5, 10, 3 | When slow mode starts, how long each member waits, and in how many channels |

Slow mode changes the server's channel settings, needs the Manage Channels permission, and the old settings are put back when the server calms down or the bot stops. It is off unless you turn it on.

A number that is not finite (NaN or infinity) or out of range is refused with `ArgumentOutOfRangeException` naming the setting. `HoldBackAt` must be at least `WatchAt`.

## A medium example: low priority for background work

Give a bulk job `Low` priority, so it never delays command replies:

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Rest;

public static class BulkJob
{
    public static async Task RunAsync(DiscordBot bot, IEnumerable<ulong> userIds, ulong guildId)
    {
        using (bot.Traffic.UsePriority(RestPriority.Low))
        {
            foreach (ulong userId in userIds)
                await bot.GetMemberAsync(guildId.ToString(), userId.ToString(), useCache: false);
        }
    }
}
```

`UsePriority` applies to the calls made in that flow of code until the handle is disposed.

## Looking at stages

```csharp
ServerStage stage = bot.Traffic.GetStage(guildId);
IReadOnlyDictionary<ulong, ServerStage> heavy = bot.Traffic.GetHeavyServers(); // every server that is not Normal

bot.Traffic.ResetStage(guildId); // back to Normal now; a server already Normal raises no StageChanged
```

## Common mistakes

- Setting `CallsPerMinute = 0`. It must be 1 or more; use `null` for no cap.
- Using `AtCapAction.Drop` for important calls: the call throws instead of waiting.
- Turning on slow mode without giving the bot Manage Channels.

## Next steps

- [Rate Limit Monitoring](Rate-Limit-Monitoring)
- [Statistics](Statistics) shows each server's calls and 429s
- [Message Queues](Message-Queues)
