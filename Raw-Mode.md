# Raw Mode

> **For hosting and special setups only.** You need this when one bot serves other bots, or your program passes Discord's events on. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

Raw mode is for a bot that **passes Discord's events on** instead of handling them: a proxy, a logger, a bridge to another program. The bot gives you every event exactly as Discord sent it, and keeps no cache of servers, channels or members.

**Before you start:**
- Choose your [intents](Configuration#gateway-intents). Raw mode doesn't change which events Discord sends, only what the library does with them.
- Raw mode is switched on when you build the bot. You can't change it afterwards.
- Slash commands, buttons and modals still work (see [What still works](#what-still-works)).

## A simple example

Print the name of every event:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMessages)
    .WithRawMode()
    .Build();

bot.RawEventReceived += (_, e) => Console.WriteLine($"shard {e.ShardId}: {e.Name}");

await bot.StartAsync();
```

With `DiscordBotOptions` it is `RawMode = true`.

`RawEventReceived` hands you a `RawGatewayEvent`:

| Property | Meaning |
|---|---|
| `Name` | The event name, such as `MESSAGE_CREATE`. |
| `Data` | The event's data (Discord's `d` value) as a `JsonElement`. It is a copy, so it stays valid after your handler returns. |
| `Sequence` | Discord's sequence number for the connection. |
| `ShardId` | The shard that received it, `0` for a bot with one connection. |

## A medium example

A proxy-style bot: it runs every shard, forwards messages to another program, answers a slash command itself, and posts a message through REST.

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMessages)
    .WithShards()   // every shard in this process
    .WithRawMode()
    .Build();

// 1. Forward what you care about. Keep the handler quick: events wait in a queue behind it.
bot.RawEventReceived += (_, e) =>
{
    if (e.Name != "MESSAGE_CREATE") return;
    string? content = e.Data.TryGetProperty("content", out JsonElement c) ? c.GetString() : null;
    outgoing.Writer.TryWrite($"{e.ShardId}: {content}"); // hand the work to another task
};

// 2. Send a message with a raw REST call.
RawRestResponse reply = await bot.SendRawRestAsync(
    HttpMethod.Post,
    $"/channels/{channelId}/messages",
    """{"content":"Hello from raw mode"}"""u8.ToArray(),
    guildId: guildId); // counts the call toward that server's statistics

if (reply.StatusCode != 200)
    Console.WriteLine($"Discord said {reply.StatusCode}: {Encoding.UTF8.GetString(reply.Body)}");

// 3. Set the presence on every connection (gateway opcode 3).
await bot.SendRawToAllShardsAsync(3, """{"since":null,"activities":[],"status":"idle","afk":false}"""u8.ToArray());

await bot.StartAsync();
```

An attribute handler runs in raw mode too. It can live in any class of your own app:

```csharp
public static class Forwarder
{
    // Runs for every MESSAGE_CREATE. Only your own app (or an assembly you trust) may use [OnRawEvent].
    [OnRawEvent("MESSAGE_CREATE")]
    public static void Seen(RawGatewayEvent e) => Console.WriteLine(e.Data);
}
```

`[OnRawEvent]` is an owner-only attribute: it runs only in your app's own assembly, or in one you named with `builder.TrustAssembly(...)`. The method may take the bot, the event, both (in that order), or nothing.

## What still works

Raw mode keeps what the connection and your handlers need:

- **Interactions are still parsed.** Your slash commands, mapped commands, autocomplete, buttons and modals run as usual, and `DiscordEvents.InteractionCreated` is raised.
- **The connection events** still fire: `Connected`, `Disconnected`, `SessionResumed`, `Error`, and the shard events (`[OnShardConnected]` and the rest).
- **The bot's own user** (`bot.BotUser`) is read from the login, so `IsCurrentBot` works.
- **Raw events** come through `RawEventReceived` and `[OnRawEvent]`. These two also work in normal mode.
- **Sending** works: `SendRawAsync`, `SendRawToShardAsync`, `SendRawToAllShardsAsync` and `SendRawRestAsync`.
- **Statistics** still count traffic. A command with no reply within 3 seconds is not counted as a missed interaction in raw mode, because another program may answer it.

## What is off

- **Every other typed event** (message created, member joined and so on) is not raised. Use the raw event instead.
- **The cache is off**, including writes from REST calls. Looking up a server, channel or member finds nothing, and `DiscordContext` is not set up.
- **Preloading is ignored** (see [Bot Options Reference](Bot-Options-Reference#cache)).

## What is null or empty

Because there is no cache and no server entity, some properties are not what they are in a normal bot:

| Where | In raw mode |
|---|---|
| `DiscordRole.Guild` of a role an interaction names | `null`. Use the role's ID. |
| `DiscordMember.Guild` of the interaction's member and its resolved members | An empty server with only its `Id` set, not bound to any bot. A member's helper methods still act through the bot that received the interaction. |
| A cache lookup (server, channel, member) | Finds nothing. |

A permission check that needs a role **name** can't work either: `[RequireRole("Moderator")]` never matches in raw mode (a warning says so once per server and name), so everyone is refused. Give role IDs: `[RequireRole("123456789012345678")]`.

## Sending

All four send methods are on the bot:

| Method | What it does |
|---|---|
| `SendRawAsync(guildId, opcode, data)` | Sends a gateway message on the connection that serves a server (the library picks the shard). |
| `SendRawToShardAsync(shardId, opcode, data)` | The same on one shard's connection. |
| `SendRawToAllShardsAsync(opcode, data)` | The same on every connection this process runs. |
| `SendRawRestAsync(method, route, jsonBody, guildId, auditReason)` | A REST call you built. Returns Discord's reply as it came, error statuses included. |

Rules the library enforces:

- The gateway methods accept only the opcodes a bot may send: `3` (presence), `4` (voice state), `8` (member request), `31` (soundboard sounds) and `43`. Login, resume and heartbeat are the library's. Any other opcode throws `ArgumentException`, as does data that isn't one JSON value in UTF-8, or a whole message over 4096 bytes.
- Gateway sends wait for a place in Discord's limit of 120 sends per connection per minute.
- `SendRawRestAsync` takes the part after the base address, such as `/channels/123/messages`. It must start with `/`, and may not have `\`, `#`, empty segments (`//`), `.` or `..` segments. Error statuses are returned, not thrown, so a proxy can pass them on.
- A `429` is waited out and retried up to 5 times, and then `RestRateLimitedException` is thrown. A reply larger than 16 MiB throws `HttpRequestException`.

## Slow handlers

`RawEventReceived` handlers run one at a time, in order, **off** the connection's receive loop. A slow handler delays the next events but not the connection. Up to 100,000 events wait; past that, new events are dropped (a warning is logged once) so the connection keeps its heartbeat. `bot.RawEventsDropped` counts them. If it is above 0, your handler is too slow: hand the work to another task, as in the example.

## Common mistakes

- **Waiting for a typed event.** `DiscordEvents.MessageCreated` and its relatives are not raised in raw mode. Read `MESSAGE_CREATE` from `RawEventReceived`.
- **Reading the cache.** There is none. Keep what you need from the raw events.
- **Slow work inside the handler.** Queue it to another task and return.
- **`[RequireRole]` by name.** Use the role ID.

## Next steps

- [Server Hosting](Server-Hosting) - the built-in host for client bots (its example runs in raw mode)
- [Events](Events) - the typed events normal mode gives you
- [Bot Options Reference: Advanced](Bot-Options-Reference-Advanced)
