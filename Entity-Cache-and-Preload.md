# Entity Cache and Preload

What the bot keeps in memory, when a lookup uses memory or asks Discord, and how to fill the cache at start.

Part of [Entities](Entities).

## Before you start

- The cache is filled by Discord's events (the gateway) while the bot runs. It is empty before the bot connects.
- A bot that also needs the full member list must have the `GuildMembers` intent. It is privileged: turn it on in the Developer Portal as well.
- Raw mode ([Raw Mode](Raw-Mode)) has no cache at all, and a distributed coordinator keeps none either. See "Where the cache does not apply" below.

## What is cached

| Kept in memory | Notes |
|----------------|-------|
| Servers (guilds), with their roles | Added when the bot gets the server from Discord |
| Channels, including threads | Per server |
| Members | Kept up to date by member events, so reliable only for a bot with the `GuildMembers` intent (see below) |
| Users | Up to 100,000; when full, the oldest are dropped first |
| DM channels | Up to 10,000; the oldest are forgotten first and come back on the next message or lookup |

Messages are not cached.

## A simple example

Every `Get...Async` lookup on the bot has a `useCache` parameter that is `true` by default. With `true`, a cached copy is returned at once without calling Discord. With `false`, the library always asks Discord.

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Entities;

public sealed class CacheDemo(DiscordBot bot)
{
    public async Task ShowAsync(ulong guildId)
    {
        // From memory when it is there, otherwise from Discord
        DiscordGuild? guild = await bot.GetGuildAsync(guildId);

        // Always from Discord
        DiscordGuild? fresh = await bot.GetGuildAsync(guildId, useCache: false);

        Console.WriteLine($"{guild?.Name} / {fresh?.Name}");
    }
}
```

These lookups return a `ValueTask`. Await each one once. If you want to pass one to `Task.WhenAll`, call `.AsTask()` on it first.

## Reading memory directly

`DiscordContext` is a static class that reads the cache of the bot that started last. It never calls Discord.

```csharp
using SimpleDiscordNet.Context;
using SimpleDiscordNet.Entities;

DiscordGuild? guild = DiscordContext.GetGuild(guildId);
DiscordChannel? channel = DiscordContext.GetChannel(channelId);
DiscordMember? member = DiscordContext.GetMember(guildId, userId);
IReadOnlyList<DiscordMember> members = DiscordContext.GetMembersInGuild(guildId);
```

`DiscordContext.Guilds`, `Channels`, `Members`, `Roles` and `Users` return a new snapshot list on each call, so prefer the ID lookups in code that runs often. For lists that update themselves (user interfaces), see [Live Collections](Live-Collections).

## When a lookup uses memory

| Lookup | From memory when | Otherwise |
|--------|------------------|-----------|
| `GetGuildAsync`, `GetGuildChannelsAsync`, `GetGuildRolesAsync` | The server is cached and this process runs its shard | Read from Discord, and not kept |
| `GetMemberAsync` and `GetGuildMemberAsync` | The bot has the `GuildMembers` intent, the server is cached, and this process runs its shard | Read from Discord on every call, and not kept |
| `MemberHasRoleAsync` | Same as `GetMemberAsync` | Read from Discord |
| `GetChannelAsync` | The channel is cached | Read from Discord, then kept (when nothing changed in the cache while the read ran) |
| `GetUserAsync` | The user is cached | Read from Discord, then kept |

The reason for the member rule: a cached member stays correct only if Discord sends the member events (join, leave, role change) to this process. Without the intent or the shard, nothing would update the copy, so the library never trusts one. A removed role or a member who left therefore shows at once.

A cached user is refreshed only by messages and member events the bot sees, so it can be out of date. Pass `useCache: false` for the current one.

`MemberHasRoleAsync` answers `false` for someone who is not in the server (Discord's 404).

## A medium example: preload at start

By default the cache fills only from Discord's server events. To also list servers, channels and members with REST calls at start, use `WithPreloadOnStart`:

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Context;

string token = Environment.GetEnvironmentVariable("DISCORD_TOKEN")!;

DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMembers)
    .WithPreloadOnStart(guilds: true, channels: true, members: true)
    .Build();

await bot.StartAsync();

// Later, anywhere in your app:
int total = DiscordContext.Members.Count;
```

The three flags are independent: `guilds` lists the bot's servers, `channels` reads each server's channels, `members` reads each server's whole member list in pages of 1,000 (needs the `GuildMembers` intent and can be slow and heavy for big servers). The preload runs in the background while the bot starts, and one server that Discord refuses does not stop the ones after it.

With `DiscordBotOptions` (for example from a configuration file) the same switches are `PreloadGuilds`, `PreloadChannels` and `PreloadMembers`. All are off by default. See [Bot Options Reference](Bot-Options-Reference).

## Full member loading when a server arrives

Separate from the preload, `AutoLoadFullGuildData` is on by default. When a server arrives, the bot reads its channels if Discord did not send them, and with the `GuildMembers` intent it requests the whole member list over the gateway. The `GuildReady` event ([Events](Events)) fires when that is done, or after 30 seconds if the answer does not finish.

Turn it off if you do not need members or want to control loading yourself:

```csharp
DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds)
    .WithAutoLoadFullGuildData(false)
    .Build();
```

## Where the cache does not apply

- **Raw mode**: nothing is cached, preloads are off, and `DiscordContext` is not set. Entities come back without their `Guild`.
- **Distributed coordinator**: it runs no shard, so no server's events reach it. It keeps no server, channel or role, and the preload options are ignored (with a log line at Information level).
- **Distributed worker**: it keeps the servers of the shards it runs. It preloads once, when its first shard starts, for the servers of the shards it has by then. Servers of shards it is given later arrive through their own events, and their members are not preloaded.
- **A server another process runs** (another worker, or another `WithSharding(id, total)` process): reads about it always go to Discord and are never kept.

See [Sharding](Sharding) for how shards are split.

## Common mistakes

- Reading `DiscordContext.Members` right after `StartAsync` and finding it empty. The cache fills as servers arrive; wait for `GuildReady`, or preload.
- Turning on `members: true` without the `GuildMembers` intent. The members preload needs it.
- Calling `GetMemberAsync` in a loop for many members on a bot without the intent: each call is a REST call to Discord. See [Rate Limit Monitoring](Rate-Limit-Monitoring) and [Traffic Control](Traffic-Control).
- Assuming a cached `DiscordUser` is current.

## Next steps

- [Live Collections](Live-Collections) for user interfaces
- [Entities](Entities) for the entity pages
- [Statistics](Statistics) to see how many servers and calls the bot has
