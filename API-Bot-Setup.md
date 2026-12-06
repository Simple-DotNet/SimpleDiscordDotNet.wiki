# Bot setup: builder, options, intents and limits

The types you use to create and configure a bot: the builder, the options object for dependency injection, the gateway intents, and Discord's limits.

Part of the [API Reference](API-Reference). Guides: [Getting Started](Getting-Started), [Configuration](Configuration), [Installation](Installation).

### DiscordBot.Builder

`sealed class`

Collects the bot's settings (token, intents, sharding, hosting, command registration and more) and builds the `DiscordBot`. Get one from `DiscordBot.NewBuilder()`. Guide: [Configuration](Configuration).

**Methods**

- `DiscordBot Build()` - Builds a configured `DiscordBot` instance.
- `DiscordBot.Builder ForServer(ulong guildId)` - Says which one Discord server this bot is for, such as a bot running through a host (Nebula's, the built-in one or a developer's own) for its own server.
- `DiscordBot.Builder TrustAssembly(Assembly assembly)` - Lets owner-only handlers ([OnRawEvent], [OnShardConnected] and the rest) in another assembly run, such as a library of your own.
- `DiscordBot.Builder WithApiBaseUrl(string apiBaseUrl)` - Sends REST calls to this address instead of Discord, for example a proxy, a host (ServerHosting) or a test server that speaks Discord's API.
- `DiscordBot.Builder WithAutoLoadFullGuildData(bool enabled = true)` - Controls whether the bot automatically loads complete guild data after GUILD_CREATE.
- `DiscordBot.Builder WithCommandRegistration(CommandRegistration registration)` - Where the bot registers its attribute commands.
- `DiscordBot.Builder WithDistributedCoordinator(string listenUrl)` - Configures distributed sharding as the cluster's coordinator. Run one coordinator process; if it is lost, a worker takes over until it is back.
- `DiscordBot.Builder WithDistributedCoordinator(string listenUrl, bool isOriginalCoordinator)` - Configures distributed sharding as a coordinator. `isOriginalCoordinator` is no longer used: a coordinator process is always the original, and workers start temporary coordinators themselves. (obsolete)
- `DiscordBot.Builder WithDistributedWorker(string coordinatorUrl, string listenUrl, string? workerId = default)` - Configures distributed sharding as a worker node. The worker ID is 1 to 128 characters with no spaces, control characters or invisible formatting characters, and isn't "coordinator" (the coordinator's own ID).
- `DiscordBot.Builder WithEncryptedPlainConnections(bool enabled = true)` - Encrypts everything sent to and from a host (ServerHosting) at a plain http:// address set with WithApiBaseUrl or ws:// address set with WithGatewayUrl, with this library's own encryption: REST calls (method, path, query, headers and body) and their replies, and every gateway message both ways.
- `DiscordBot.Builder WithGatewayDebug()` - Enables logging of outgoing gateway payloads at Debug level. Identify and Resume payloads are hidden because they carry the bot token.
- `DiscordBot.Builder WithGatewayUrl(string gatewayUrl)` - Opens gateway connections to this address instead of Discord, for example a proxy, a host or a test server. ws:// or wss:// (the login carries the bot token, so prefer wss://).
- `DiscordBot.Builder WithHeavyServers(HeavyServerSettings settings)` - When a server counts as heavy and what is done about it (see bot.Traffic). Defaults apply when this isn't called.
- `DiscordBot.Builder WithHostCertificateFile(string certificatePath)` - Trusts the server at the addresses set with WithApiBaseUrl and WithGatewayUrl by a certificate file, PEM or DER (.crt, .cer, .pem): the certificates in it are the only trusted roots for those addresses, and nothing is added to the system's certificate store.
- `DiscordBot.Builder WithHostCertificatePin(string sha256Fingerprint)` - Trusts the server at the addresses set with WithApiBaseUrl and WithGatewayUrl, such as a host (ServerHosting) with a self-signed certificate, by the SHA-256 fingerprint of its certificate: 64 hex digits, any case, colons between the pairs allowed.
- `DiscordBot.Builder WithIntents(DiscordIntents intents)` - Sets the Discord gateway intents for the bot.
- `DiscordBot.Builder WithJsonOptions(JsonSerializerOptions options)` - Sets JSON serialization options used for REST and gateway payloads.
- `DiscordBot.Builder WithLogger(NativeLogger logger)` - Sets the logger instance used by the bot.
- `DiscordBot.Builder WithMessageQueueDefaults(MessageQueueSettings settings)` - Default settings for channel message queues (see bot.EnqueueMessage). A channel's own settings, from bot.ConfigureMessageQueue, win.
- `DiscordBot.Builder WithMinimumClusterSize(int members)` - For the distributed coordinator: the smallest number of members (the coordinator and its workers) the cluster has.
- `DiscordBot.Builder WithPreloadOnStart(bool guilds = true, bool channels = true, bool members = false)` - Preload caches on Start using REST. Members require the GuildMembers intent and can be heavy.
- `DiscordBot.Builder WithProxy(bool useProxy)` - Chooses whether calls to Discord (or the addresses above) go through the system proxy (HttpClient.DefaultProxy): REST, the gateway and the coordinator's shard count lookup.
- `DiscordBot.Builder WithRawMode()` - Raw mode, for a bot that forwards Discord's events rather than handling them, such as a proxy.
- `DiscordBot.Builder WithServerHosting(ServerHostingOptions options)` - Turns on the built-in host, so other bots (clients) can run through this one, each seeing only its own server.
- `DiscordBot.Builder WithServices(IServiceProvider services)` - Lets handler classes receive services through their constructors. Each bot has its own instance of each handler class, built from that bot's services the first time the bot uses the class.
- `DiscordBot.Builder WithSharding(int shardId, int totalShards)` - Configures single-process sharding with explicit shard ID and total.
- `DiscordBot.Builder WithShards(int? totalShards = default)` - Runs every shard in this process. Leave `totalShards` out to use the count Discord recommends when the bot starts, which is 1 for a small bot.
- `DiscordBot.Builder WithSynchronizationContext(SynchronizationContext? synchronizationContext)` - Sets the synchronization context for marshaling observable collection change notifications to a specific thread (typically the UI thread).
- `DiscordBot.Builder WithTimeProvider(TimeProvider provider)` - Sets the time provider used for timing and rate limiting operations.
- `DiscordBot.Builder WithToken(string token)` - Sets the bot token used for authentication.
- `DiscordBot.Builder WithWorkerShardLimit(int maxShards)` - For a distributed worker: the most shards the coordinator gives this worker. Shards no worker has room for don't run, so the workers' limits together must cover the shard count.

---

### DiscordBotOptions

`sealed class` : `IEquatable<DiscordBotOptions>`

Configuration options for constructing `DiscordBot` via DI or factories. Guide: [Configuration](Configuration).

**Properties**

- `string? ApiBaseUrl { get; init; }` - REST address to use instead of Discord, for a proxy, a host or a test server that speaks Discord's API.
- `bool AutoLoadFullGuildData { get; init; }` - When enabled (default), the bot will automatically load complete guild data after receiving GUILD_CREATE.
- `CommandRegistration CommandRegistration { get; init; }` - Where the bot registers its attribute commands: Global (the default) or PerServer.
- `string? CoordinatorUrl { get; init; }` - For Distributed sharding, the coordinator's address (e.g., "http://192.168.1.100:8443/"), which also decides this process's role: set, this process is a worker that registers there; null, this process is the coordinator.
- `bool EnableGatewayDebug { get; init; }` - Enables logging of outgoing gateway payloads at Debug level. Identify and Resume payloads are hidden because they carry the bot token.
- `bool EncryptPlainConnections { get; init; }` - Encrypts everything sent to and from a host (ServerHosting) at a plain http:// `ApiBaseUrl` or ws:// `GatewayUrl`, with this library's own encryption, so the client key, REST calls and events can't be read or changed on the way.
- `string? GatewayUrl { get; init; }` - Gateway address to use instead of Discord; ws:// or wss://. Reconnects come back here too.
- `HeavyServerSettings? HeavyServers { get; init; }` - When a server counts as heavy and what is done about it. Null uses the defaults.
- `string? HostCertificateFile { get; init; }` - Trusts the server at `ApiBaseUrl` and `GatewayUrl` by a certificate file (PEM or DER, such as .crt, .cer or .pem): the certificates in it are the only trusted roots for those addresses.
- `string? HostCertificatePin { get; init; }` - Trusts the server at `ApiBaseUrl` and `GatewayUrl` (such as a host with a self-signed certificate) by the SHA-256 fingerprint of its certificate: 64 hex digits, any case, colons allowed.
- `DiscordIntents Intents { get; init; }` - Gateway intents. Defaults to Guilds | GuildMessages | DirectMessages | MessageContent.
- `bool IsOriginalCoordinator { get; init; }` - No longer used. A coordinator process is always the cluster's original coordinator, and workers start a temporary coordinator themselves when it is lost.
- `JsonSerializerOptions JsonOptions { get; init; }` - System.Text.Json options. Defaults to source-generated DiscordJsonContext with case-insensitive props.
- `Action<LogMessage>? LogSink { get; init; }` - Optional log sink to mirror internal logs to your application (e.g., to ILogger).
- `MessageQueueSettings? MessageQueue { get; init; }` - Default settings for channel message queues (bot.EnqueueMessage). Null uses the defaults.
- `int MinimumClusterSize { get; init; }` - For the distributed coordinator: the smallest number of members (the coordinator and its workers) the cluster has.
- `LogLevel MinimumLogLevel { get; init; }` - Minimum log level to emit from the library. Messages below this level are ignored.
- `bool PreloadChannels { get; init; }` - Preload every server's channels into the cache on start with REST calls. Off by default.
- `bool PreloadGuilds { get; init; }` - Preload the server list into the cache on start with REST calls. Off by default, like the builder (WithPreloadOnStart); the cache fills from Discord's server events either way.
- `bool PreloadMembers { get; init; }` - Preload every server's members on start with REST calls. Needs the GuildMembers intent and can be heavy.
- `bool RawMode { get; init; }` - Raw mode: every dispatch arrives through bot.RawEventReceived.
- `bool RunAllShards { get; init; }` - With `ShardMode` SingleProcess, runs every shard in this process. `TotalShards` sets the count; null uses the count Discord recommends at start.
- `ulong? Server { get; init; }` - The one Discord server this bot is for (builder.ForServer); null for every server it is in. 0 is refused.
- `ServerHostingOptions? ServerHosting { get; init; }` - Turns on the built-in host for client bots (bot.Hosting). Null leaves it off.
- `IServiceProvider? Services { get; init; }` - Services for this bot's handler class constructors; each bot has its own instance of each class.
- `int? ShardId { get; init; }` - For SingleProcess sharding, the specific shard ID to run (0-based), with `TotalShards`.
- `ShardMode ShardMode { get; init; }` - Sharding mode: SingleProcess (all shards in one process) or Distributed (shards across multiple machines).
- `SynchronizationContext? SynchronizationContext { get; init; }` - Optional synchronization context for marshaling observable collection change notifications to a specific thread (typically the UI thread).
- `TimeProvider? TimeProvider { get; init; }` - Optional time provider for testing or customization.
- `string Token { get; init; }` - Bot token. Required.
- `int? TotalShards { get; init; }` - For SingleProcess sharding, the total number of shards; at least 1. With RunAllShards, null uses the count Discord recommends at start.
- `IReadOnlyList<Assembly>? TrustedAssemblies { get; init; }` - Assemblies besides the app's own (the entry assembly) whose owner-only handlers ([OnRawEvent], [OnShardConnected] and the rest) may run.
- `bool UseProxy { get; init; }` - Whether calls to Discord go through the system proxy (HttpClient.DefaultProxy). On by default.
- `string? WorkerId { get; init; }` - For a distributed worker, its unique ID: 1 to 128 characters with no spaces, control characters or invisible formatting characters, and not "coordinator" (FromOptions throws ArgumentException otherwise).
- `string? WorkerListenUrl { get; init; }` - For Distributed sharding, the address this process listens on for the cluster: a worker's (default "http://+:8080/") or, without `CoordinatorUrl`, the coordinator's (default "http://+:8443/").
- `int? WorkerMaxShards { get; init; }` - For a distributed worker: the most shards the coordinator gives this worker, or null (the default) for no limit.

**Methods**

- `string ToString()` - Returns a description of these options without the bot token, so they are safe to log.

---

### QuickStart

`static class`

Quick start helpers for beginners to create a Discord bot with minimal code. Guide: [Configuration](Configuration).

**Methods**

- `static DiscordBot CreateBot(string token, bool perServerCommands = false)` - Creates a simple Discord bot with commonly used settings for beginners. Includes: Guild messages, message content, direct messages.
- `static DiscordBot CreateFullBot(string token, bool perServerCommands = false)` - Creates a Discord bot with all commonly needed intents enabled. Includes: Guilds, messages, reactions, members (privileged), message content (privileged).
- `static DiscordBot CreateMessageBot(string token)` - Creates a simple message-only bot (no slash commands).

---

### DiscordIntents

`enum`

The gateway intents: the groups of events Discord sends to the bot. Combine them with `|`. Intents you do not ask for are never sent. Guide: [Configuration](Configuration).

Values: `Guilds`, `GuildMembers`, `GuildBans`, `GuildEmojisAndStickers`, `GuildIntegrations`, `GuildWebhooks`, `GuildInvites`, `GuildVoiceStates`, `GuildPresences`, `GuildMessages`, `GuildMessageReactions`, `GuildMessageTyping`, `DirectMessages`, `DirectMessageReactions`, `DirectMessageTyping`, `MessageContent`, `GuildScheduledEvents`, `AutoModerationConfiguration`, `AutoModerationExecution`, `GuildMessagePolls`, `DirectMessagePolls`, `All`, `AllPrivileged`, `AllUnprivileged`.

---

### DiscordLimits

`static class`

Discord's limits in one place, each with what it limits and what happens when it's reached. Guide: [Sharding](Sharding).

**Fields and constants**

- `static readonly TimeSpan BulkDeleteMaxAge` - The age past which a message can't be bulk deleted; one older message fails the whole call.
- `const int BulkDeleteMessages = 100` - Message IDs in one bulk delete call; at least 2. Messages older than `BulkDeleteMaxAge` can't be bulk deleted.
- `const int CommandChoices = 25` - Choices in one option, and choices one autocomplete reply may return.
- `const int CommandCreatesPerServerPerDay = 200` - Command creations per server per day.
- `const int CommandDescriptionLength = 100` - Characters in a slash command or option description.
- `const int CommandNameLength = 32` - Characters in a command or option name.
- `const int CommandOptions = 25` - Options in one command or subcommand, and subcommands in one group.
- `const int DailySessionStarts = 1000` - Fresh logins (IDENTIFY) a bot token may make in 24 hours, across all shards; resumes don't count.
- `const int EmbedCharacters = 6000` - Characters across all embeds of a message (titles, descriptions, field names and values, footers, author names).
- `const int EmbedsPerMessage = 10` - Embeds in one message.
- `const int GatewaySendsPerMinute = 120` - Events a bot may send per connection every 60 seconds (status changes, member requests and the like).
- `const int GatewaySendsUsedPerMinute = 110` - The most the library itself sends per connection every 60 seconds: 10 under Discord's limit, kept for heartbeats.
- `const int GlobalRequestsPerSecond = 50` - REST calls per second for one bot (one token), across all routes and every process that runs it.
- `const int GuildsPerShard = 2500` - Servers one shard can carry. A bot in 2,500 or more servers must shard; Discord closes the connection with 4011 (sharding required) otherwise.
- `static readonly TimeSpan InteractionReplyDeadline` - Time to send the first reply to a command or component; after it the user sees that the app didn't respond.
- `static readonly TimeSpan InteractionTokenLifetime` - How long an interaction token works for follow-up messages.
- `const int InvalidRequestsPerWindow = 10000` - Replies of 401, 403 or 429 an IP address may get in `InvalidRequestWindow` before Discord blocks it for a while. 429s with X-RateLimit-Scope "shared" don't count.
- `static readonly TimeSpan InvalidRequestWindow` - The window for `InvalidRequestsPerWindow`.
- `static readonly TimeSpan LoginConcurrencyWindow` - The window for max_concurrency: a bot may start that many logins every 5 seconds (one per bucket, shard_id % max_concurrency).
- `const int MaxSlowModeSeconds = 21600` - Longest slow mode, in seconds: how long a member waits between messages. 0 turns it off.
- `const int MessageLength = 2000` - Characters in a message's text. Longer is refused with 400 Bad Request.
- `const int MessageMenuCommands = 15` - Message-menu commands, globally and again for each server.
- `const int SlashCommands = 100` - Slash commands, globally and again for each server.
- `const int UserMenuCommands = 15` - User-menu commands, globally and again for each server.

---

### IndexedServer

`sealed class` : `IEquatable<IndexedServer>`

One server in the bot's server index. Guide: [Server Index](Server-Index).

**Constructors**

- `IndexedServer(ulong GuildId, string Name, int ShardId, string? Label)`

**Properties**

- `ulong GuildId { get; init; }` - The server's ID, the only thing about it that never changes.
- `string? Label { get; init; }` - The label the program gave it, or null.
- `string Name { get; init; }` - Its name as Discord last sent it; empty until Discord sends it. Names repeat and change.
- `int ShardId { get; init; }` - The shard it is on, or -1 while the bot doesn't know the shard count yet (`GetShardForGuild` then gives null).

---
