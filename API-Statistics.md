# Statistics

Figures about the bot, its servers and its shards, and the warnings raised from them.

Part of the [API Reference](API-Reference). Guides: [Sharding](Sharding), [Rate Limit Monitoring](Rate-Limit-Monitoring).

### BotStatistics

`sealed class` : `IEquatable<BotStatistics>`

Figures for the whole bot and its token. Read with bot.GetStatistics(). Guide: [Statistics](Statistics).

**Properties**

- `int InvalidRequestsLast10Minutes { get; init; }` - Replies of 401, 403 or 429 in the last 10 minutes. Discord blocks an IP address for a while after 10,000 of these in 10 minutes, so this should stay far below that.
- `IReadOnlyList<RateLimitBucketInfo> RateLimitedBuckets { get; init; }` - REST rate-limit groups that are used up right now.
- `long Rest429s { get; init; }` - Of those, how many Discord answered with 429.
- `long RestCalls { get; init; }` - REST calls since the bot started.
- `int ServerCount { get; init; }` - Servers the statistics are kept for. A server that no connection in this process has, with nothing counted for it for 10 minutes, is dropped (checked once a minute).
- `SessionStartLimit? SessionStarts { get; init; }` - Fresh logins left today, from Discord, or null if not read yet.
- `IReadOnlyList<ShardStatistics> Shards { get; init; }` - The shards this process runs.
- `DateTimeOffset Timestamp { get; init; }` - When these figures were read.

---

### ServerStatistics

`sealed class` : `IEquatable<ServerStatistics>`

Figures for one server. Read with bot.GetServerStatistics(guildId). Counts run from when the bot first saw the server. Guide: [Statistics](Statistics).

**Properties**

- `double EventDelayMs { get; init; }` - Recent time in milliseconds from Discord creating a message or command to the bot receiving it; 0 before the first.
- `long Events { get; init; }` - Events from this server in all.
- `int EventsPerSecond { get; init; }` - Events from this server in the last second.
- `long GatewaySends { get; init; }` - Gateway messages the bot sent for this server, such as member requests.
- `ulong GuildId { get; init; }` - The server's ID.
- `double InteractionReplyMs { get; init; }` - Recent time in milliseconds from receiving a command to Discord's answer to the bot's first reply that Discord accepted.
- `long InteractionsAnswered { get; init; }` - Commands and other interactions whose first reply Discord accepted (a 2xx answer).
- `int MemberRequestsWaiting { get; init; }` - Member list requests for this server still waiting for Discord's answer.
- `long MissedInteractions { get; init; }` - Interactions with no reply Discord accepted within 3 seconds: none was sent, or each one was refused (for example 404 once the token expired), so the user saw "The application did not respond".
- `long Rest429s { get; init; }` - Of those, how many Discord answered with 429, too many requests.
- `long RestCalls { get; init; }` - REST calls about this server: its channels, members, roles, and replies to its commands.
- `long RestErrors { get; init; }` - Of those, how many failed with another error, or got no answer.
- `double RestResponseMs { get; init; }` - Recent REST response time in milliseconds, including waits for rate limits; 0 before the first call.
- `int ShardId { get; init; }` - The shard the server is on, or -1 while the bot doesn't know the shard count yet (GetShardForGuild then gives null).
- `long SlowReplies { get; init; }` - Of those, replies that took more than 2.5 seconds, close to Discord's 3-second limit.

---

### ShardStatistics

`sealed class` : `IEquatable<ShardStatistics>`

Figures for one shard that this process runs. Read with bot.GetStatistics(). Guide: [Statistics](Statistics).

**Properties**

- `int CommandsPerSecond { get; init; }` - Commands and other interactions received in the last second.
- `IReadOnlyDictionary<string, long> EventsByType { get; init; }` - Events received since the shard started, by Discord's event name, such as MESSAGE_CREATE.
- `int EventsPerSecond { get; init; }` - Events received in the last second.
- `int GatewaySendLimit { get; init; }` - The most the library sends per 60 seconds on one connection. Discord allows 120; the library keeps 10 spare for heartbeats.
- `int GatewaySendsLastMinute { get; init; }` - Messages the bot sent on this connection in the last 60 seconds, such as status changes and member requests, counting sends given room that are waiting for the connection to log in.
- `int GuildCount { get; init; }` - Servers on this shard.
- `int Id { get; init; }` - The shard's ID.
- `DateTimeOffset? LastCloseAt { get; init; }` - When the last close code came, or null if none.
- `int LastCloseCode { get; init; }` - The last close code Discord sent, or 0 if none. Codes are listed in Discord's gateway documentation.
- `int LatencyMs { get; init; }` - Time for Discord to answer a heartbeat, in milliseconds; -1 until the first answer on the current connection (also right after a reconnect).
- `long Reconnects { get; init; }` - Times the connection was opened again after it dropped. Failed attempts aren't counted.
- `long Rest429s { get; init; }` - Of those, how many Discord answered with 429, too many requests.
- `long RestCalls { get; init; }` - REST calls about this shard's servers since the bot started. A running total: it doesn't fall when a server's own statistics are dropped.
- `long Resumes { get; init; }` - Times Discord let the shard pick up its old session after a drop, without a new login.
- `int SendsWaiting { get; init; }` - Sends waiting because the limit above was reached.
- `ShardStatus Status { get; init; }` - Whether the shard is connected.
- `int Total { get; init; }` - How many shards the bot runs in all.

---

### StatisticsWarning

`sealed class` : `IEquatable<StatisticsWarning>`

A warning from the statistics. Each kind is raised at most once a minute for the same shard or server. Guide: [Owner Events](Owner-Events).

**Properties**

- `ulong? GuildId { get; init; }` - The server, when it is about one.
- `StatisticsWarningKind Kind { get; init; }` - What it is about.
- `double Limit { get; init; }` - The level it is compared with.
- `string Message { get; init; }` - A sentence to log.
- `int? ShardId { get; init; }` - The shard, when it is about one.
- `DateTimeOffset Timestamp { get; init; }` - When it happened.
- `double Value { get; init; }` - The figure that set it off, such as milliseconds or a count.

---

### StatisticsWarningKind

`enum`

What a statistics warning is about. Guide: [Statistics](Statistics).

- `GatewaySendsNearLimit = 0` - A shard used 90% of its gateway sends for the minute; more sends will wait.
- `SlowInteractionReply = 1` - A reply to a command took more than 2.5 seconds; Discord allows 3.
- `MissedInteraction = 2` - A command got no reply within 3 seconds.
- `RestRateLimited = 3` - Discord answered a REST call with 429, too many requests.
- `InvalidRequestsHigh = 4` - 401, 403 and 429 replies passed 5,000 in 10 minutes, half of the 10,000 at which Discord blocks the IP address.

---

### HostedGuildCacheInfo

`sealed record`

A diagnostic snapshot of one hosted guild store, from `ServerHosting.GuildCaches`. It reports store state, stored area counts and answer counters; it is intended for tests, status tools and raw-mode development, not as a hot-path or production monitoring API. See [API: Hosting](API-Hosting#hostedguildcacheinfo) and [Cache diagnostics](Server-Hosting#cache-diagnostics).

---
