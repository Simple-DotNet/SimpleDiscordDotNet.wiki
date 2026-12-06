# REST: rate limits and traffic control

How the bot's REST calls share Discord's limits: rate limit events and buckets, traffic rules per server and channel, and heavy-server handling.

Part of the [API Reference](API-Reference). Guides: [Rate Limit Monitoring](Rate-Limit-Monitoring), [Performance Optimizations](Performance-Optimizations).

### IRateLimitMonitor

`interface`

Provides access to rate limit monitoring and statistics. Guide: [Rate Limit Monitoring Examples](Rate-Limit-Monitoring).

**Methods**

- `IReadOnlyList<RateLimitBucketInfo> GetAllBuckets()` - Get rate limit statistics for all buckets.
- `RateLimitBucketInfo? GetBucket(string bucketId)` - Get rate limit statistics for a specific bucket by ID.
- `RateLimitBucketInfo? GetMostUtilizedBucket()` - Get the bucket with the highest utilization (lowest remaining percentage).
- `IReadOnlyList<RateLimitBucketInfo> GetRateLimitedBuckets()` - Get buckets that are currently rate limited.
- `long GetTotal429Count()` - Get total number of 429 responses received across all buckets.
- `long GetTotalPreEmptiveWaits()` - Get total number of pre-emptive waits across all buckets.

---

### RateLimitEventManager

`static class`

Global event manager for rate limit events. Provides events for monitoring and responding to rate limit activity. Guide: [Rate Limit Monitoring Examples](Rate-Limit-Monitoring).

**Events**

- `static EventHandler<RateLimitBucketUpdateEvent>? BucketUpdated` - Raised when a rate limit bucket is updated with fresh data from Discord.
- `static EventHandler<RateLimitPreEmptiveWaitEvent>? PreEmptiveWait` - Raised when the limiter proactively waits to avoid hitting rate limits, for a bucket or, with BucketId "global", when a call is queued for the bot's global limit.
- `static EventHandler<RateLimitHitEvent>? RateLimitHit` - Raised when a 429 (Too Many Requests) response is received.

---

### RateLimitBucketInfo

`sealed class`

Snapshot of a rate limit bucket's current state. Guide: [Rate Limit Monitoring](Rate-Limit-Monitoring).

**Properties**

- `string BucketId { get; init; }`
- `bool IsGlobal { get; init; }`
- `bool IsRateLimited { get; }` - Whether this bucket is currently rate limited.
- `int Limit { get; init; }`
- `int Remaining { get; init; }`
- `double RemainingPercentage { get; }` - Calculate the percentage of rate limit remaining.
- `DateTimeOffset ResetAt { get; init; }`
- `string Route { get; init; }`
- `DateTimeOffset Timestamp { get; init; }`
- `TimeSpan TimeUntilReset { get; }` - Time until the rate limit resets.
- `long Total429s { get; init; }`
- `long TotalRequests { get; init; }`
- `long TotalWaits { get; init; }`

---

### RateLimitBucketUpdateEvent

`sealed class`

Event raised when a rate limit bucket is updated with new information from Discord. Guide: [Rate Limit Monitoring Examples](Rate-Limit-Monitoring).

**Properties**

- `string BucketId { get; init; }`
- `bool IsGlobal { get; init; }`
- `int Limit { get; init; }`
- `int Remaining { get; init; }`
- `DateTimeOffset ResetAt { get; init; }`
- `string Route { get; init; }`
- `DateTimeOffset Timestamp { get; init; }`

---

### RateLimitHitEvent

`sealed class`

Event raised when a rate limit is hit (429 response received). Guide: [Rate Limit Monitoring Examples](Rate-Limit-Monitoring).

**Properties**

- `string BucketId { get; init; }`
- `bool IsGlobal { get; init; }`
- `int Limit { get; init; }`
- `DateTimeOffset ResetAt { get; init; }`
- `TimeSpan RetryAfter { get; init; }`
- `string Route { get; init; }`
- `DateTimeOffset Timestamp { get; init; }`
- `long Total429Count { get; init; }`

---

### RateLimitPreEmptiveWaitEvent

`sealed class`

Event raised when the rate limiter proactively waits before making a request. This prevents 429 responses by respecting the rate limit window. Guide: [Rate Limit Monitoring Examples](Rate-Limit-Monitoring).

**Properties**

- `string BucketId { get; init; }`
- `bool IsGlobal { get; init; }`
- `int Limit { get; init; }`
- `int Remaining { get; init; }`
- `DateTimeOffset ResetAt { get; init; }`
- `string Route { get; init; }`
- `DateTimeOffset Timestamp { get; init; }`
- `TimeSpan WaitDuration { get; init; }`

---

### TrafficControl

`sealed class` : `ITrafficPolicy`

Controls how the bot's REST calls share Discord's limits: rules per server and channel, priorities, and heavy servers that are held back. Guide: [Rate Limit Monitoring](Rate-Limit-Monitoring).

**Properties**

- `HeavyServerSettings HeavyServers { get; set; }` - When a server counts as heavy, and what is done about it. Change it at any time; the next check, within a second, uses it.

**Events**

- `EventHandler<ServerStageChangedEvent>? StageChanged` - Raised when a server moves to another stage, with the figures that caused it.

**Methods**

- `TrafficRule? GetChannelRule(ulong channelId)` - The rule for a channel when one is set.
- `IReadOnlyDictionary<ulong, ServerStage> GetHeavyServers()` - Every server that isn't Normal, with its stage.
- `TrafficRule? GetServerRule(ulong guildId)` - The rule for a server when one is set.
- `ServerStage GetStage(ulong guildId)` - The stage a server is in.
- `bool RemoveChannelRule(ulong channelId)` - Removes a channel's rule. Returns false if it had none.
- `bool RemoveServerRule(ulong guildId)` - Removes a server's rule. Returns false if it had none.
- `void ResetStage(ulong guildId)` - Moves a server back to Normal at once, putting back any slow mode the library turned on.
- `void SetChannelRule(ulong channelId, TrafficRule rule)` - Sets the limits and priority for one channel's calls, replacing any earlier rule.
- `void SetServerRule(ulong guildId, TrafficRule rule)` - Sets the limits and priority for one server's calls, replacing any earlier rule.
- `IDisposable UsePriority(RestPriority priority)` - Gives the REST calls made in this flow of code a priority, until the returned handle is disposed.

---

### TrafficRule

`sealed class` : `IEquatable<TrafficRule>`

Limits and priority for one server's or one channel's REST calls. A channel's rule wins over its server's. Guide: [Traffic Control](Traffic-Control).

**Properties**

- `bool AlwaysHeldBack { get; init; }` - Always treat this server as held back, as if it were heavy.
- `AtCapAction AtCap { get; init; }` - What to do with a call over the cap.
- `int? CallsPerMinute { get; init; }` - Most calls a minute, or null for no cap. Command replies (interaction replies and their follow-ups) are never capped, so users always get an answer.
- `bool Exempt { get; init; }` - Never treat this server as heavy. Its own cap still applies.
- `RestPriority? Priority { get; init; }` - The priority for calls that aren't command replies, or null to keep the default.

---

### HeavyServerSettings

`sealed class` : `IEquatable<HeavyServerSettings>`

When a server counts as heavy, and what is done about it. Set at start in DiscordBotOptions.HeavyServers or with the builder, and change it any time with bot.Traffic.HeavyServers. Guide: [Bot Options Reference](Bot-Options-Reference).

**Properties**

- `TimeSpan CalmPeriod { get; init; }` - Time below the Watched level before a server moves down one stage.
- `bool Enabled { get; init; }` - False turns the tracking off; every server stays Normal unless its rule says AlwaysHeldBack.
- `int HeldBackCallsPerMinute { get; init; }` - Calls a minute a held-back server may make, not counting command replies.
- `double HoldBackAt { get; init; }` - Held back at this many times the fair share, averaged over about 1 minute.
- `double MinimumCallsPerSecond { get; init; }` - A server below this many calls a second is never heavy, however small the fair share is.
- `int SlowModeChannels { get; init; }` - How many of the server's busiest channels get slow mode.
- `bool SlowModeEnabled { get; init; }` - Turn on Discord's slow mode in a held-back server's busiest channels while its members flood messages.
- `double SlowModeMessagesPerSecond { get; init; }` - Messages a second from a held-back server's members that turn slow mode on.
- `int SlowModeSeconds { get; init; }` - Seconds each member must wait between messages while slow mode is on. Discord allows 0 to 21600.
- `double WatchAt { get; init; }` - Watched at this many times the fair share, averaged over about 10 seconds.

---

### RestPriority

`enum`

How urgent a REST call is. When the global limit is reached (Discord's 50 calls a second per bot, or this process's part of it with distributed sharding), waiting calls go out in this order, and within one level the servers take turns. Guide: [Traffic Control](Traffic-Control).

- `High = 0` - Things a person is waiting for, such as replies to commands. Command replies get this by default.
- `Normal = 1` - Everything else, by default.
- `Low = 2` - Background work that can wait, such as bulk jobs and member lists.

---

### AtCapAction

`enum`

What happens to a call when its server's or channel's cap is reached. Guide: [Traffic Control](Traffic-Control).

- `Wait = 0` - Wait until the cap allows another call. The default.
- `Merge = 1` - For messages sent through a channel's message queue: the message waits at the cap, and the lines that came in meanwhile are joined as soon as it goes out, as many as fit in 2,000 characters per message, ignoring MaxLines.
- `Drop = 2` - Don't send it: the call throws `RestCallDroppedException`.

---

### ServerStage

`enum`

How heavy a server's use is, from its REST calls compared with its fair share. Guide: [Traffic Control](Traffic-Control).

- `Normal = 0` - Within its share.
- `Watched = 1` - Well over its share for a short while. Only reported.
- `HeldBack = 2` - Over its share for a longer while. Its calls (not command replies) get low priority and a cap.
- `SlowMode = 3` - Held back, and its members flood messages: Discord's slow mode is on in its busiest channels.

---

### ServerStageChangedEvent

`sealed class` : `IEquatable<ServerStageChangedEvent>`

A server moved to another stage. Raised on bot.Traffic.StageChanged. Guide: [Owner Events](Owner-Events).

**Properties**

- `double CallsPerSecond { get; init; }` - Its REST calls a second, averaged over about 10 seconds.
- `double CallsPerSecondLong { get; init; }` - Its REST calls a second, averaged over about 1 minute.
- `double FairShare { get; init; }` - Each server's fair share at the time, in calls a second.
- `ServerStage From { get; init; }` - The stage it left.
- `ulong GuildId { get; init; }` - The server.
- `string Message { get; init; }` - A sentence to log.
- `double MessagesPerSecond { get; init; }` - Messages a second from its members.
- `IReadOnlyList<ulong> SlowModeChannels { get; init; }` - Channels whose slow mode was turned on or put back, if any.
- `ServerStage To { get; init; }` - The stage it is in now.

---

### RestRateLimitedException

`sealed class` : `HttpRequestException`

Discord kept answering 429 (rate limited) until the REST client's retries ran out. Guide: [Raw REST Calls](Raw-REST-Calls).

**Constructors**

- `RestRateLimitedException(string message, TimeSpan retryAfter)`

**Properties**

- `TimeSpan RetryAfter { get; }` - The wait Discord gave in its last 429.

---

### RestCallDroppedException

`sealed class` : `Exception`

A REST call was not sent because its server's or channel's cap was reached and its rule says Drop. Guide: [Raw REST Calls](Raw-REST-Calls).

**Constructors**

- `RestCallDroppedException(string message, TimeSpan? retryAfter = default)`

**Properties**

- `TimeSpan? RetryAfter { get; }` - How long until the cap has room again, when known.

---

### GatewaySendDroppedException

`sealed class` : `InvalidOperationException`

A gateway send was not queued, because its server already has the most sends waiting for the connection's send limit. Guide: [Rate Limit Monitoring](Rate-Limit-Monitoring).

**Constructors**

- `GatewaySendDroppedException(string message)`

---
