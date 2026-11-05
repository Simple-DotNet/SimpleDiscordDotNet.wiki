# Performance

How SimpleDiscordDotNet keeps a busy bot responsive, and what you can do to help.

## What the Library Does

### Gateway

- Frames are assembled in a reusable buffer and parsed directly from UTF-8, with no intermediate strings.
- Outgoing payloads are written straight to UTF-8 buffers.
- User-facing command and component handlers run off the receive loop, so a slow handler can't stall the connection.

### Cache

- Looking up a guild, channel, role or member by ID is a dictionary lookup. The per-message path doesn't scan or copy the cache.
- Member chunks are added in batches, so loading a large guild takes time proportional to its size.
- The user cache is capped at 100,000 entries and evicts the oldest first.

Properties that return whole collections, such as `DiscordContext.Members`, build a new snapshot on each call. Prefer `GetMember`, `GetChannel` and similar lookups in frequently run code, and `GetMembersInGuild(guildId)` over filtering `DiscordContext.Members`.

### REST

- Requests are written directly to UTF-8 buffers, and a retry reuses the serialized payload.
- File uploads wrap your buffer rather than copying it.
- Rate limits are tracked per bucket and per channel, guild or webhook, so a busy channel doesn't slow down the others.

### Source Generator

Commands and components are discovered at compile time, so startup needs no reflection. This also makes the library work with Native AOT.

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

`DiscordEvents` handlers run on the gateway's receive loop. See [Events](Events#keep-handlers-quick).

### Ask for the Intents You Need

Each intent adds gateway traffic. `GuildPresences` and `GuildMessageTyping` are especially busy, so leave them off unless you use them.

### Limit Member Loading

With the `GuildMembers` intent, the library requests every guild's full member list at startup. If you don't need it, turn this off:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .WithAutoLoadFullGuildData(false)
    .Build();
```

## Monitoring

Use the built-in rate limit monitoring to track API usage:

```csharp
RateLimitEventManager.BucketUpdated += (sender, e) =>
{
    Console.WriteLine($"Bucket {e.BucketId}: {e.Remaining}/{e.Limit} remaining");
};
```

See [Rate Limit Monitoring](Rate-Limit-Monitoring) for more.

## Native AOT

The library publishes with Native AOT, and CI builds and runs a native smoke test. Commands are discovered by the source generator, and JSON uses source-generated metadata.

One thing to watch: `CreateAutoModerationRuleAsync`, `ModifyAutoModerationRuleAsync`, `CreateScheduledEventAsync` and `ModifyScheduledEventAsync` take `object` payloads, and these only serialize types the library knows about. Your own classes and anonymous types will throw `NotSupportedException`.

---

**Next:** Learn about [Rate Limit Monitoring](Rate-Limit-Monitoring).
