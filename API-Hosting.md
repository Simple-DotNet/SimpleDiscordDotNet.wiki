# Hosting and message queues

The built-in host that lets other bots (clients) run through this bot, and the per-channel message queue.

Part of the [API Reference](API-Reference). Guides: [Server Hosting](Server-Hosting), [Configuration](Configuration).

### ServerHosting

`sealed class` : `IAsyncDisposable`

The built-in host: other bots (clients) connect to it as if it were Discord and run through this bot, each seeing and acting on only its own server, with at most one client per server. Guide: [Server Hosting](Server-Hosting).

**Fields and constants**

- `const int MaxApplicationEmojis = 2000` - The most emojis an application holds, the owner's and every client's together (Discord's limit, as this library knows it).

**Properties**

- `string? CertificateFingerprint { get; }` - The SHA-256 fingerprint of the certificate the host serves now, as colon-separated hex pairs (as openssl prints it), such as "3A:F1:...".
- `IReadOnlyList<HostedClientInfo> Clients { get; }` - The clients, without their keys.
- `IReadOnlyList<HostedGuildCacheInfo> GuildCaches { get; }` - Diagnostic snapshots of the guild stores the host currently keeps, one per server. See [HostedGuildCacheInfo](#hostedguildcacheinfo); intended for tests, status tools and raw-mode development, not frequent polling.
- `string GatewayAddress { get; }` - The gateway address clients connect to, such as wss://bots.example.com:9443/gateway.
- `ServerHostingOptions Options { get; }` - The host's settings.
- `string RestAddress { get; }` - The REST address clients use, such as https://bots.example.com:9443/api/v10.

**Events**

- `EventHandler<HostedClientEvent>? ClientConnected` - A client connected (logged in or resumed).
- `EventHandler<HostedClientEvent>? ClientDisconnected` - A client's connection ended. It may resume within the resume window.

**Methods**

- `void AddClient(string clientKey, ulong guildId, string? name = default, HostedClientOwner? owner = default, HostedClientEmojis? emojis = default)` - Lets a client run in one server. The client logs in with `clientKey` as its bot token and sees only that server.
- `ValueTask DisposeAsync()` - Stops listening and closes every client connection with a close frame (1001), waiting a few seconds for them to go.
- `string ExportCertificatePem()` - The certificate the host serves now, without its private key, as PEM text. Save it to a .crt or .pem file and give it to clients, which trust the host with builder.WithHostCertificateFile(path).
- `static string NewClientKey()` - A new random client key: give it to a client as its bot token.
- `bool RemoveClient(string clientKey)` - Removes a client and closes its connections; its commands leave its server, and what the host kept for it there (its interactions' tokens, its hold on the bot's voice connection) is dropped, so a client added to the server later starts with none of it. A client added later can edit the messages it made, and gets the clicks on them unless the bot handles that custom ID.
- `HostedServer Server(ulong guildId)` - One server, scoped: its events, and REST calls with the same checks clients get.

---

### HostedGuildCacheInfo

`sealed record`

A diagnostic snapshot of one hosted server's guild cache, from `ServerHosting.GuildCaches`. It is intended for tests, status tools and raw-mode development; it is not a hot-path or production monitoring API. It contains counts only, never member identities or credentials. Each read snapshots the stores and decodes their area blobs, so do not poll it in a tight loop.

**Properties**

- `ulong GuildId` - The served server.
- `bool StorePresent` - True while the host keeps data for it.
- `bool Unavailable` - True while Discord says the server is unavailable; its data is kept but not served as current.
- `bool MembersComplete` - True when every member page has been read.
- `int MemberCount` - Members in the stored blocks.
- `int Channels`, `Threads`, `Roles`, `Emojis`, `Stickers`, `ScheduledEvents`, `SoundboardSounds`, `StageInstances` - Rows in each stored area.
- `long Generation` - Changes when a new `GUILD_CREATE` rebuilds the store.
- `long LoginStoreHits` - Logins whose `GUILD_CREATE` came from the store.
- `long LoginRestBuilds` - Logins that had to build the guild with Discord REST calls.
- `long Op8Requests` - Op-8 member requests the host saw.
- `long Op8StoreAnswers` - Op-8 requests answered from the store.
- `long Op8Forwarded` - Op-8 requests passed to Discord instead.
- `long MemberReadAttempts` - Full member reads started to complete the store.
- `long MemberReadFailures` - Full member reads that failed and left the store incomplete.
- `long EventsApplied` - Dispatches applied to the stored guild data.
- `DateTimeOffset? LastMemberReadUtc` - When the last full member read finished successfully.
- `DateTimeOffset? LastEventUtc` - When the last dispatch was applied to the stored guild data.

Counters live for the host process; a guild's entry is removed with its client/store.

---

### ServerHostingOptions

`sealed class` : `IEquatable<ServerHostingOptions>`

Settings for the built-in host, which lets other bots (clients) run through this bot, each seeing only its own server. Guide: [Hosting Encryption and Certificates](Hosting-Encryption-and-Certificates).

**Fields and constants**

- `const int MaxRequestBytesLimit = 1073741824` - The largest `MaxRequestBytes` allowed: 1 GiB, far above any upload Discord takes.

**Properties**

- `X509Certificate2? Certificate { get; init; }` - A certificate the app loaded itself, with its private key, instead of `CertificatePath`.
- `string? CertificateKeyPath { get; init; }` - The PEM private key file, when it isn't in `CertificatePath`.
- `string? CertificatePassword { get; init; }` - The password of a PFX file or an encrypted PEM key; null when there is none. With `SelfSignedCertificatePath`, the password the host encrypts its certificate file with.
- `string? CertificatePath { get; init; }` - The certificate file: PEM (.pem, .crt, such as Let's Encrypt's fullchain.pem) or PFX (.pfx, .p12).
- `TimeSpan ClaimWindow { get; init; }` - After the host starts, how long clients have to send their command lists again.
- `int ClientGatewayRequestsPerMinute { get; init; }` - Voice state, member and soundboard requests (gateway opcodes 4, 8 and 31) one client may send a minute.
- `int ClientInvalidRequestLimit { get; init; }` - Replies of 401, 403 or 429 from Discord that a hosted server's client's calls may get in 10 minutes.
- `TimeSpan ClientLoginInterval { get; init; }` - The shortest time between two logins (IDENTIFY) of one client, across its connections.
- `TimeSpan HeartbeatInterval { get; init; }` - How often clients must heartbeat. Discord uses about 41 seconds. At least 1 second and at most 1 hour.
- `string ListenAddress { get; init; }` - Where the host listens, for example https://+:9443/: scheme, host and port only, no path. + or * (or 0.0.0.0, [::]) listens on every address of the machine, and then `PublicAddress` is required, so clients are told where to reach the host; localhost listens on this machine only, an IP address on that address.
- `int MaxConnections { get; init; }` - Connections open at once: gateway connections plus REST connections. Further ones are closed when accepted.
- `int MaxConnectionsPerAddress { get; init; }` - Connections one IP address may have open at once; further ones are closed when accepted, so one address can't take every place in `MaxConnections`.
- `int MaxJsonBodyBytes { get; init; }` - Largest JSON body (application/json, or the payload_json part of an upload) a client may send for the host to read, in bytes; a larger one is refused with 413 before any of it is read.
- `int MaxRequestBytes { get; init; }` - Largest REST body a client may send, attachments included. Default 26 MiB; at least 1 KiB and at most `MaxRequestBytesLimit` (1 GiB).
- `int MaxWaitingBytes { get; init; }` - Bytes of events that may wait to be sent to one connection (or to one `HostedServer`'s handlers).
- `string? PublicAddress { get; init; }` - The address clients reach the host at, given to them as their gateway and REST addresses.
- `bool RequireEncryption { get; init; }` - On an http:// `ListenAddress`: take only clients using this library's encryption (builder.WithEncryptedPlainConnections()).
- `int ResumeBufferBytes { get; init; }` - Bytes of events kept per session so a client can resume. Only events the client hasn't confirmed with a heartbeat are kept, so in steady use this holds the events of one heartbeat interval.
- `TimeSpan ResumeWindow { get; init; }` - How long a client's session is kept after it disconnects, so it can resume without missing events.
- `string? SelfSignedCertificatePath { get; init; }` - For a host without a certificate from a public authority: the host makes its own self-signed certificate and keeps it in this PFX file, which it creates (folders included) when missing.
- `bool CacheGuildData { get; init; }` - Keep a live copy of each hosted server's data (guild, channels, threads, roles, emojis, stickers, scheduled events, soundboard sounds, stage instances and members) built from the bot's gateway events, and answer the client's login and whole-server member request from it. Small servers whose member list is complete are sent in `GUILD_CREATE`; otherwise the client gets the bot's member and its op 8 is answered from the store. A client of this library that asked for the member codec gets the members as binary columnar chunks; other clients get JSON chunks. The bot needs the Server Members intent. Default false.
- `int MaxMemberAnswerBytes { get; init; }` - With `CacheGuildData`, the bytes of a stored member answer that may wait for one connection. A slow client isn't disconnected just because the roster is large; a larger answer goes to Discord instead. 0 turns store answers off. Default 64 MiB.
- `IReadOnlyList<ulong> SharedEmojiIds { get; init; }` - Application emojis every client sees (read-only for them), by ID. A client sees these, the ones assigned to it (`AssignedIds`) and its own uploads; nothing else of the application's emojis.

---

### HostedServer

`sealed class`

One server, scoped, from bot.Hosting.Server(guildId): only its events, and REST calls checked the same way as a hosted client's, so code given this object can't reach another server through it. Guide: [Hosting Clients](Hosting-Clients).

**Properties**

- `long DroppedEvents { get; }` - Events dropped because the handlers fell more than ServerHostingOptions.MaxWaitingBytes behind.
- `ulong GuildId { get; }` - The server.

**Events**

- `EventHandler<RawGatewayEvent>? EventReceived` - This server's events, as Discord sent them. Handlers run one at a time, in order, off the receive loop.

**Methods**

- `Task<RawRestResponse> SendAsync(HttpMethod method, string route, ReadOnlyMemory<byte> jsonBody = default, string? auditReason = default, CancellationToken ct = default)` - A REST call for this server, checked like a hosted client's: calls aimed at another server are refused with 403.

---

### HostedClientInfo

`sealed class` : `IEquatable<HostedClientInfo>`

A client of the host, as the owner sees it. The key is never shown. Guide: [Hosting Clients](Hosting-Clients).

**Constructors**

- `HostedClientInfo(string Name, ulong GuildId, int ConnectedSessions)`

**Properties**

- `int ConnectedSessions { get; init; }` - Its gateway connections open now.
- `ulong GuildId { get; init; }` - The one server it runs in.
- `string Name { get; init; }` - The name the owner gave it.

---

### HostedClientOwner

`sealed class` : `IEquatable<HostedClientOwner>`

Who owns a hosted client's bot, as the client is told when it reads its application (GET /applications/@me or /oauth2/applications/@me). Guide: [What Hosted Clients Can Do](Hosting-What-Clients-Can-Do).

**Constructors**

- `HostedClientOwner(ulong UserId, IReadOnlyList<ulong>? TeamMemberIds = default)`

**Fields and constants**

- `const int MaxTeamMembers = 25` - The most team members, as Discord allows in a team.

**Properties**

- `IReadOnlyList<ulong>? TeamMemberIds { get; init; }` - Optional: more users who count as owners, given to the client as a team (owned by `UserId`, every member an admin), as Discord describes a team-owned application.
- `ulong UserId { get; init; }` - The Discord user who owns the client: the application's owner as the client sees it.

---

### HostedClientEmojis

`sealed class` : `IEquatable<HostedClientEmojis>`

A hosted client's application emojis. The host answers a client's emoji calls itself: the client sees the emojis assigned to it here, the host's `SharedEmojiIds` and its own uploads, and nothing else. Guide: [What Hosted Clients Can Do](Hosting-What-Clients-Can-Do).

**Constructors**

- `HostedClientEmojis(string? Prefix = default, IReadOnlyList<ulong>? AssignedIds = default, int MaxUploads = 10)`

**Fields and constants**

- `const int DefaultMaxUploads = 10` - Uploads per client unless set: 10, so a few hundred clients with uploads still fit in the application's emojis with room left for the owner's.
- `const int MaxPrefixLength = 6` - The longest prefix: short, so the name a client picks keeps most of Discord's 32 characters.

**Properties**

- `IReadOnlyList<ulong>? AssignedIds { get; init; }` - Application emojis the client sees, read-only for it, by ID.
- `int MaxUploads { get; init; }` - The most uploads the client may have at once; `DefaultMaxUploads` unless set. The application holds at most `MaxApplicationEmojis` emojis for the owner and every client together.
- `string? Prefix { get; init; }` - What the client's uploads are named with: 1 to `MaxPrefixLength` letters and digits, different for each client (compared without regard to case).

---

### HostedClientEvent

`sealed class` : `IEquatable<HostedClientEvent>`

A client connected to or disconnected from the host. Raised on bot.Hosting. Guide: [Server Hosting](Server-Hosting).

**Properties**

- `ulong GuildId { get; init; }` - Its server.
- `string Name { get; init; }` - The client's name.
- `string? Reason { get; init; }` - Why it disconnected, if it did.

---

### MessageQueueSettings

`sealed class` : `IEquatable<MessageQueueSettings>`

How a channel's message queue joins lines into messages. A message is sent when the first of these happens: MaxLines lines are waiting, FlushAfter has passed since the queue took up the first line of the message, or the next line would pass Discord's 2,000 characters. Guide: [Message Queues](Message-Queues).

**Properties**

- `bool AllowMentions { get; init; }` - Whether @mentions in the text ping anyone. Off by default, so queued text (often from users or logs) can't ping @everyone.
- `TimeSpan FlushAfter { get; init; }` - The longest the queue waits for more lines after it takes up the first line of a message, before it sends.
- `double HeldBackSlowdown { get; init; }` - While the channel's server is held back as heavy (see bot.Traffic), FlushAfter is multiplied by this, so more lines share a message.
- `TimeSpan IdleRemoveAfter { get; init; }` - A queue with nothing to send for this long is removed; the next line creates it again.
- `int MaxLines { get; init; }` - Send as soon as this many lines are waiting, without waiting for the timer.
- `int MaxWaitingLines { get; init; }` - Most lines that may wait; see WhenFull.
- `string Separator { get; init; }` - Put between lines in one message.
- `QueueFullAction WhenFull { get; init; }` - What to do with a new line when MaxWaitingLines are waiting.

---

### MessageQueueStoppedEvent

`sealed class` : `IEquatable<MessageQueueStoppedEvent>`

A channel's message queue stopped: Discord refused its messages, or an unexpected error stopped it. Guide: [Owner Events](Owner-Events).

**Properties**

- `ulong ChannelId { get; init; }` - The channel.
- `int LinesDropped { get; init; }` - Lines that will not be sent: those in the message Discord refused, the ones after it, and every line waiting.
- `string Message { get; init; }` - A sentence to log.
- `int StatusCode { get; init; }` - Discord's reply: 403 when the bot may not post there, 404 when the channel is gone. 0 after an unexpected error.

---

### QueueFullAction

`enum`

What happens to a new line when a channel's queue already holds MaxWaitingLines. Guide: [Message Queues](Message-Queues).

- `Refuse = 0` - The new line is refused: EnqueueMessage returns false. The default.
- `DropOldest = 1` - The oldest waiting line is dropped to make room.

---
