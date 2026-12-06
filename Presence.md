# Presence

Set the bot's status (online, idle, do not disturb) and its activity ("Playing ...", "Watching ...").

## Before you start

- Set the presence after `StartAsync`, from your startup code. The calls wait until each connection's session is ready.
- A bot's presence belongs to the connection, not to a server. Every server on a connection sees the same one.
- No intent is needed to set a presence.
- Every presence change is a message the bot sends on the gateway, and the gateway has a send limit per minute ([Statistics](Statistics) shows how much of it is used). Set it when something changes, not every second.

## A simple example

```csharp
using SimpleDiscordNet;

public static class PresenceSimple
{
    public static async Task SetAsync(DiscordBot bot)
    {
        await bot.SetGameAsync("with the library");       // Playing with the library
        // await bot.SetWatchingAsync("the servers");     // Watching the servers
        // await bot.SetListeningAsync("your commands");  // Listening to your commands
        // await bot.SetCompetingAsync("a tournament");   // Competing in a tournament
        // await bot.SetStreamingAsync("Live coding", "https://twitch.tv/example"); // Streaming
    }
}
```

Each of these takes an optional second argument, the status string (`"online"` by default).

## Changing only the status

```csharp
using SimpleDiscordNet.Gateway;

await bot.SetStatusAsync(PresenceStatus.DoNotDisturb); // Online, Idle, DoNotDisturb or Invisible
await bot.SetStatusAsync("idle");                      // the same with a string: "online", "idle", "dnd", "invisible"
```

`SetStatusAsync` sets the status and clears the activity.

## A medium example: status and activity together

`SetPresenceAsync` sets everything at once. It takes an array of `BotActivity`.

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Gateway;

public static class PresenceMedium
{
    public static async Task SetAsync(DiscordBot bot)
    {
        await bot.SetPresenceAsync(
            PresenceStatus.Idle,
            [BotActivity.Watching("the moderation queue")]);
    }
}
```

Activities are made with `BotActivity.Game`, `Watching`, `Listening`, `Competing` and `Streaming(name, url)`. The `since` (when the client went idle, in Unix milliseconds) and `afk` arguments are optional.

## Set it at start

Set it once, right after the bot has started:

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Gateway;

string token = Environment.GetEnvironmentVariable("DISCORD_TOKEN")!;

await using DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds)
    .Build();

await bot.StartAsync();
await bot.SetPresenceAsync(PresenceStatus.Online, [BotActivity.Game("/help")]);

await Task.Delay(Timeout.Infinite);
```

The bot keeps the presence for fresh logins, so it comes back after a reconnect that has to start a new session.

## Several shards

- `SetPresenceAsync` and the helpers above set the presence on **all** connections of this process, together.
- The bot remembers the last one, and gives it to shards that start later (a reshard, a shard handed over by a coordinator, a shard started after the call). Each connection also keeps it for its own later fresh logins.
- To give one shard its own presence, use `bot.SetShardPresenceAsync(shardId, "online", [BotActivity.Game("Shard 0")])`. It throws `InvalidOperationException` when this process doesn't run that shard. See [Shard Info and Shared Data](Shard-Info-and-Shared-Data).
- With [distributed sharding](Distributed-Sharding) each worker sets presence for its own shards.

## Common mistakes

- Calling a presence method before the bot has started. The call waits until each connection's session is ready, so it can look stuck.
- Expecting `SetStatusAsync` to keep the activity. It replaces the whole presence.
- Looking for a "Custom status". `BotActivity` has no way to set it (its code comment says Discord assigns that type itself).
- Setting the presence in a loop. It uses the gateway send limit.

## Next steps

- [Getting Started](Getting-Started)
- [Sharding](Sharding)
