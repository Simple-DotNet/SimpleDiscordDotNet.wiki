# Sharding

Shards, the login budget and the helper types for sharding and shard-aware handlers.

Part of the [API Reference](API-Reference). Guides: [Sharding](Sharding).

### ShardInfo

`sealed class`

Provides information about a single shard connection. The bot's owner gets all of it from bot.Shards and bot.GetShard. Guide: [Shard Info And Shared Data](Shard-Info-and-Shared-Data).

**Properties**

- `int? CommandsPerSecond { get; init; }` - Interactions (slash commands, buttons, menus, modals) this shard received per second, measured over the last second.
- `int? EventsPerSecond { get; init; }` - Gateway events (dispatches) this shard received per second, measured over the last second.
- `int? GuildCount { get; init; }` - Number of guilds (servers) this shard currently handles.
- `IReadOnlyList<ulong>? GuildIds { get; init; }` - IDs of the guilds Discord has placed on this shard. For bot.Shards and bot.GetShard they are copied from the shard the first time this is read, and kept from then on, so a lookup that doesn't need them doesn't copy them.
- `string? HostUrl { get; init; }` - URL of the process/machine hosting this shard (distributed mode only). Null in single-process mode.
- `int? Id { get; init; }` - This shard's unique ID (0-indexed).
- `int? Latency { get; init; }` - Discord gateway latency in milliseconds: the time between the last heartbeat and Discord's acknowledgement. -1 until the first acknowledgement arrives.
- `ShardStatus? Status { get; init; }` - Current connection status of this shard.
- `int? Total { get; init; }` - Total number of shards across all processes.

---

### ShardStatus

`enum`

Current connection status of a shard. Guide: [Statistics](Statistics).

- `Disconnected = 0` - Shard is not connected to Discord gateway.
- `Connecting = 1` - Shard is attempting to connect to Discord gateway.
- `Connected = 2` - Shard is connected and performing handshake.
- `Ready = 3` - Shard is fully ready and operational (received READY event).
- `Reconnecting = 4` - Shard is reconnecting after a disconnect.
- `Failed = 5` - Shard failed to connect and is not retrying.

---

### ShardMode

`enum`

Sharding mode for the Discord bot. Guide: [Cluster Settings](Cluster-Settings).

- `SingleProcess = 0` - All shards run in a single process with shared memory. No network coordination needed.
- `Distributed = 1` - Shards distributed across multiple processes or machines with automatic coordination.

---

### ShardCalculator

`static class`

Utility for calculating which shard a guild belongs to using Discord's formula. Uses span-based operations for zero-allocation calculations. Guide: [Shard Info And Shared Data](Shard-Info-and-Shared-Data).

**Methods**

- `static int CalculateShardId(ReadOnlySpan<char> guildId, int totalShards)` - Calculates which shard a guild belongs to, parsing the ID from text without allocating.
- `static int CalculateShardId(string guildId, int totalShards)` - Calculates which shard a guild belongs to (string overload).
- `static int CalculateShardId(ulong guildId, int totalShards)` - Calculates which shard a guild belongs to using Discord's formula: (guild_id >> 22) % num_shards.

---

### ShardConnectionEvent

`sealed class` : `IEquatable<ShardConnectionEvent>`

A shard's connection changed. Raised on the bot object (bot.ShardConnected and the like) and to owner-only handlers ([OnShardConnected] and the like) in the app's own or trusted assemblies, never to others. Guide: [Owner Events](Owner-Events).

**Properties**

- `Exception? Error { get; init; }` - Why it disconnected, if known. Null for connects and resumes.
- `int ShardId { get; init; }` - The shard.

---

### SessionStartLimit

`sealed class` : `IEquatable<SessionStartLimit>`

How many fresh gateway logins the bot token has left. Every shard that logs in fresh (not a resume) uses one. Guide: [Statistics](Statistics).

**Properties**

- `int MaxConcurrency { get; init; }` - How many shards may log in at the same time, every 5 seconds.
- `DateTimeOffset ReadAt { get; init; }` - When this process last read the figures from Discord.
- `int Remaining { get; init; }` - Logins left: Discord's last figure minus the fresh logins this process made since.
- `DateTimeOffset ResetsAt { get; init; }` - When Discord resets the count, worked out from its reset_after (at most 7 days from when it was read, whatever the figure).
- `int Total { get; init; }` - Logins allowed per period, as Discord last reported.

---

### SessionStartsLowEvent

`sealed class` : `IEquatable<SessionStartsLowEvent>`

Raised when the bot token's fresh logins run low. Guide: [Owner Events](Owner-Events).

**Properties**

- `SessionStartLimit Limit { get; init; }`

---

### ShardSharePermission

`enum`

Which shard data handler code may see for a server, through a [ShardContext] parameter. Guide: [Shard Info And Shared Data](Shard-Info-and-Shared-Data).

- `None = 0` - Nothing: [ShardContext] parameters get null. The default.
- `Id = 1` - The shard's ID and the total number of shards.
- `Status = 2` - Whether the shard is connected.
- `Latency = 4` - The shard's gateway latency.
- `GuildCount = 8` - How many servers the shard carries (not which).
- `EventRates = 16` - The shard's events and commands per second.
- `All = 31` - All of the above.

---

### ShardContextAttribute

`sealed class` : `Attribute`. Goes on: parameter.

Fills a `ShardInfo`? parameter of an interaction handler (slash command, menu command, button, select menu, modal or autocomplete) with what the bot's owner shares about the receiving shard for this server. Guide: [Shard Info And Shared Data](Shard-Info-and-Shared-Data).

---

### ShardContextBinder

`static class`

Fills [ShardContext] parameters for the code the source generator writes. It returns only what the bot's owner shares for the interaction's server (see bot.ShareShardData), or null, so calling it directly reveals nothing more. Guide: [Sharding](Sharding).

**Methods**

- `static ShardInfo? Get(InteractionContext ctx)` - The shared shard data for this interaction's server, or null.

---
