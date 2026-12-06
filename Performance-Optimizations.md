# Performance

How SimpleDiscordDotNet keeps a busy bot responsive, and what you can do to help.

## Before you start

- Most bots need none of this. Read it if your bot is in many servers, answers slowly or uses a lot of memory.
- Measure first: [Statistics](Statistics) shows events per second, REST calls and how long command replies take.

## What the Library Does

### Gateway

- User-facing command and component handlers, and event-attribute methods (`[OnMemberJoined]` and so on), run off the receive loop, so a slow handler can't stall the connection. Handlers you subscribe on `DiscordEvents` yourself do run on the receive loop (see [Events](Events#keep-handlers-quick)).

### Cache

- Looking up a guild, channel, role or member by ID is a dictionary lookup. The per-message path doesn't scan or copy the cache.
- The user cache is capped at 100,000 entries and evicts the oldest first.

The cache has its own page: [Entity Cache and Preload](Entity-Cache-and-Preload). Properties that return whole collections, such as `DiscordContext.Members`, build a new snapshot on each call. Prefer `GetMember`, `GetChannel` and similar lookups in frequently run code, and `GetMembersInGuild(guildId)` over filtering `DiscordContext.Members`.

### REST

- A call that is refused with a 429 waits as Discord asks, and is sent again.
- Rate limits are tracked per bucket and per channel, guild or webhook, so a busy channel doesn't slow down the others.

### Source Generator

Commands and components are discovered at compile time, so startup needs no reflection. This also makes the library work with Native AOT. See [Command Registration](Command-Registration).

## Tips

### Reuse Message Builders

```csharp
var builder = new MessageBuilder();

for (int i = 0; i < 10; i++)
{
    builder.Clear()
           .WithContent($"Message {i}")
           .WithEmbed(new EmbedBuilder().WithTitle($"Embed {i}"));

    await channel.SendMessageAsync(builder);
}
```

### Keep Event Handlers Quick

`DiscordEvents` handlers you subscribe yourself run on the gateway's receive loop. See [Events](Events#keep-handlers-quick).

### Ask for the Intents You Need

Each intent adds gateway traffic. `GuildPresences` and `GuildMessageTyping` are especially busy, so leave them off unless you use them.

### Limit Member Loading

With the `GuildMembers` intent, the library requests every guild's full member list when the guild arrives (`AutoLoadFullGuildData`, on by default). If you don't need it, turn this off:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .WithAutoLoadFullGuildData(false)
    .Build();
```

### Send many short lines through a queue

A bot that posts one message per event can hit the limits in a busy moment. [Message Queues](Message-Queues) join the lines that arrive close together. For a bot in many servers, [Traffic Control](Traffic-Control) shares the limit fairly.

## Monitoring

Use the built-in rate limit monitoring to track API usage:

```csharp
RateLimitEventManager.BucketUpdated += (sender, e) =>
{
    Console.WriteLine($"Bucket {e.BucketId}: {e.Remaining}/{e.Limit} remaining");
};
```

See [Rate Limit Monitoring](Rate-Limit-Monitoring) and [Statistics](Statistics) for more.

## Native AOT

The library is marked AOT and trim compatible (`IsAotCompatible` and the trim analyzers are on in its project). Commands are discovered by the source generator, and JSON uses source-generated metadata.

One thing to watch: `CreateAutoModerationRuleAsync`, `ModifyAutoModerationRuleAsync`, `CreateScheduledEventAsync` and `ModifyScheduledEventAsync` take the request body as a `JsonElement`, because the library writes JSON without reflection and can't write an anonymous type or a dictionary (it would throw `NotSupportedException`). Build the body with `JsonDocument.Parse`:

```csharp
using System.Text.Json;
using SimpleDiscordNet;

public static class AutoModRule
{
    public static async Task CreateAsync(DiscordBot bot, string guildId)
    {
        using JsonDocument body = JsonDocument.Parse("""{"name":"No spam","event_type":1,"trigger_type":3,"actions":[{"type":1}],"enabled":true}""");
        await bot.CreateAutoModerationRuleAsync(guildId, body.RootElement);
    }
}
```

## Next steps

- [Rate Limit Monitoring](Rate-Limit-Monitoring)
- [Message Queues](Message-Queues)
- [Traffic Control](Traffic-Control)
- [Entity Cache and Preload](Entity-Cache-and-Preload)
