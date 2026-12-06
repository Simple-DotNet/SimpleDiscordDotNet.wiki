# Owner Events

> **Advanced tool.** Any bot can use this, but most don't need it. If you are just starting, see [Getting Started](Getting-Started) and [Choosing Your Setup](Choosing-Your-Setup).

Owner events are attributes for things that only the app that owns the bot should see: raw gateway events, shards connecting and disconnecting, login limits, statistics warnings, traffic stages and message queue stops. Like `[OnMessageCreated]` they are one line on a method, but they only run for your own code.

## Before you start

- A bot that is built and started. See [Getting Started](Getting-Started).
- Your handler is in your **own project** (the one the program runs from). Code in a plugin or any other assembly only runs after you trust it. See [Who may use them](#who-may-use-them).
- For ordinary events such as new members and messages, see [Events](Events). This page is for the special ones below.

## A simple example

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Sharding;

public static class ShardLogging
{
    [OnShardConnected]
    public static void Connected(ShardConnectionEvent e)
    {
        Console.WriteLine($"Shard {e.ShardId} connected.");
    }

    [OnShardDisconnected]
    public static void Disconnected(DiscordBot bot, ShardConnectionEvent e)
    {
        Console.WriteLine($"Shard {e.ShardId} lost its connection: {e.Error?.Message ?? "no reason given"}");
    }
}
```

When a shard connects, `Connected` runs. The library reconnects by itself after a disconnect; `Disconnected` is for you to know. A method can take the data, the bot, both in that order (`DiscordBot bot, ShardConnectionEvent e`), or nothing at all. Anything else is error SDN016.

## The owner events

| Attribute | Runs when | Data |
|-----------|-----------|------|
| `[OnRawEvent]` or `[OnRawEvent("MESSAGE_CREATE")]` | Every gateway event as Discord sent it, or only the one with that name | `RawGatewayEvent` (in `SimpleDiscordNet.Events`) |
| `[OnShardConnected]` | A shard connects (READY) | `ShardConnectionEvent` |
| `[OnShardDisconnected]` | A shard loses its connection | `ShardConnectionEvent` (its `Error` may say why) |
| `[OnShardResumed]` | A shard picks its session up again after a short disconnect | `ShardConnectionEvent` |
| `[OnSessionStartsLow]` | The bot token's fresh gateway logins run low | `SessionStartsLowEvent` |
| `[OnStatisticsWarning]` | A statistics warning is raised | `StatisticsWarning` (in `SimpleDiscordNet.Statistics`) |
| `[OnServerStageChanged]` | A busy server's traffic stage changes | `ServerStageChangedEvent` (in `SimpleDiscordNet.Rest`) |
| `[OnMessageQueueStopped]` | A channel's message queue stops | `MessageQueueStoppedEvent` (in `SimpleDiscordNet.Messaging`) |

Raw event handlers run one at a time, in order.

## A medium example: raw events and warnings

```csharp
using System.Text.Json;
using SimpleDiscordNet.Events;
using SimpleDiscordNet.Statistics;
using SimpleDiscordNet.Sharding;

public class Monitoring
{
    private int _messages;

    // Every message-create dispatch, exactly as Discord sent it
    [OnRawEvent("MESSAGE_CREATE")]
    public void CountMessage(RawGatewayEvent e)
    {
        Interlocked.Increment(ref _messages);
        if (e.Data.TryGetProperty("content", out JsonElement content))
            Console.WriteLine($"[shard {e.ShardId}] {content.GetString()?.Length ?? 0} characters");
    }

    [OnStatisticsWarning]
    public async Task WarnAsync(DiscordBot bot, StatisticsWarning warning)
    {
        Console.WriteLine($"Warning ({warning.Kind}): {warning.Message}");
        await Task.CompletedTask;
    }

    [OnSessionStartsLow]
    public static void LoginsLow(SessionStartsLowEvent e)
    {
        Console.WriteLine($"Only {e.Limit.Remaining} logins left until {e.Limit.ResetsAt}.");
    }
}
```

`Data` of a raw event is a copy, so you can keep it after the handler returns. The class here is created once per bot, so `_messages` lives as long as the bot. Static methods need no instance.

## Who may use them

These events can carry everything the bot sees, so they are limited:

- A method runs only if it is in **your own assembly** (the program's entry assembly) or one you trust with `builder.TrustAssembly(typeof(MyMonitoring).Assembly)`.
- Anywhere else, such as a plugin loaded by a hosted client, the method never runs.
- Nobody can define new owner attributes: only the library's exist, and the generator knows each one's event.
- For an assembly you load while the bot runs, use `bot.TrustAssembly(assembly)` and then `bot.AddCommands(assembly)`. `bot.RemoveCommands(assembly)` removes its owner handlers again. See [Command Registration](Command-Registration).

## Common mistakes

- **Putting the method in a plugin or another project and wondering why it never runs.** Trust the assembly first.
- **Wrong parameters.** The method takes the bot, the data, both in that order, or nothing (SDN016). `(RawGatewayEvent e, DiscordBot bot)` is the wrong order.
- **A check on the method.** `[RequireRole]` and friends make no sense here: it is error SDN035.
- **Slow work in a raw handler.** Raw handlers run one at a time, so a slow one holds the next up. Hand the work off.

## Next

- [Events](Events): the everyday events (members, messages, reactions)
- [Sharding](Sharding)
- [Command Errors](Command-Errors)
