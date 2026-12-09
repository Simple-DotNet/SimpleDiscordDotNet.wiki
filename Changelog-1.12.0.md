# Changelog 1.12.0

This is an older release. The latest is described in [Changelog 1.13.0](Changelog-1.13.0); this page describes what changed in 1.12.0.

What is new in SimpleDiscordDotNet 1.12.0 compared with 1.11.0, what changed, and what you must change in your code when you update. Breaking changes are allowed in this release, so read the next two sections first. Updating from an older version than 1.11.0? Read [Changelog 1.11.0](Changelog-1.11.0) too.

## Before you update

1. **Re-sync your commands.** The first start after the update sends your command list again. Commands now work in servers only unless you allow DMs (see [Breaking changes](#commands-and-handlers)).
2. **Running a cluster (distributed sharding)? Update every node together.** Cluster traffic is now encrypted between the nodes, and the cluster was rebuilt. See [Distributed Sharding](Distributed-Sharding).
3. **Do you implement `IDiscordBot` or `IDiscordContextOperations` yourself** (for tests, for example)? They changed. See the list below.
4. Look through [Breaking changes](#breaking-changes) for the names you use.

## Breaking changes

Each entry says what changed and what to do.

### Commands and handlers

- **`[GuildOnly]` and `[AllowInDMs]` are removed.** Commands are server-only unless you say otherwise (before, a command with no attribute left this to Discord's default). To allow DMs put `[Global(AllowDMs = true)]` on the command; `[UserInstallable]` makes it global too. See [Command Registration](Command-Registration).
- **Command, option and group names are only lowercased.** Before, the generator rewrote a name Discord would refuse (it removed characters, cut it to 32 characters, or used `cmd`). Now such a name is compile error `SDN022`. Rename it.
- **More mistakes are compile errors** instead of failing later: a required option after an optional one (`SDN023`), text over a limit (`SDN024`), too many options, choices or commands (`SDN025`), choices together with autocomplete (`SDN026`), duplicate option names (`SDN027`), a command over Discord's 8000 characters (`SDN028`), an invalid component handler ID (`SDN030`) and duplicate component handlers (`SDN031`). See [Generator Errors](Generator-Errors).
- **`CheckAttribute` cannot be derived from your own code.** A check of your own never ran, because the generator only reads the library's checks. Use `[RequireUserList]` with a list you fill, or `ICommandPermissions` rules (`bot.Permissions`).
- **`[ButtonHandler]` and the other typed handler attributes match only their own component type**, and `[ModalHandler]` matches only submitted modals. Before, a handler took any interaction with its custom ID. `[ComponentHandler]` still matches every component type.
- **Custom IDs starting with `sdn~` are reserved** for the library's own buttons (`ConfirmAsync`, `ChooseAsync`, `PaginateAsync`). The generator refuses a handler ID that starts with it, and `MapComponent` throws `ArgumentException`.
- **`InteractionContext.ShardId` is gone** (and `InteractionCreateEvent.ShardId` is no longer public). Add a `[ShardContext] ShardInfo?` parameter to the handler instead. It gives only what the bot's owner shares with `bot.ShareShardData`. See [Shard Info and Shared Data](Shard-Info-and-Shared-Data).
- **`OnEventAttribute` is sealed.** The shortcut attributes such as `[OnMemberJoined]` derive from `EventAttribute`.

### Bot methods and interfaces

- **Cached lookups return `ValueTask`:** `GetGuildAsync`, `GetGuildChannelsAsync`, `GetGuildRolesAsync`, `GetMemberAsync`, `GetGuildMemberAsync`, `GetUserAsync` and `GetChannelAsync` (on the bot, and on `IDiscordBot` and `IDiscordContextOperations` where they exist). A normal `await` works as before. Await each result once, and call `.AsTask()` before you pass one to `Task.WhenAll` or store it as a `Task`.
- **`IDiscordBot` gained** `Shards`, `GetShard(int)`, `ModifyChannelPositionsAsync` and `ModifyRolePositionsAsync`. **`BulkDeleteMessagesAsync` now returns `Task<BulkDeleteResult>`** on `IDiscordBot` and `IDiscordContextOperations`. Custom implementations need updating.
- **`CreateStickerAsync`** takes the file as `byte[] file, string fileName` (it was a `string fileData`) and uploads it as multipart form data, as Discord requires.
- **`CreateWebhookAsync` and `ModifyWebhookAsync`:** `avatarUrl` is now `avatarImage`. Discord wants the image itself, not a URL. Pass base64 (PNG, JPEG or GIF) or a `data:image/...;base64,...` text.
- **`CreateAutoModerationRuleAsync`, `ModifyAutoModerationRuleAsync`, `CreateScheduledEventAsync` and `ModifyScheduledEventAsync`** take the request body as a `JsonElement` (the JSON Discord documents) instead of `object`. The library writes JSON without reflection, so an anonymous type threw before.
- **`CreateWebhookAsync` returns `DiscordWebhook?`** (not `DiscordChannel?`).

### Events and entities

- **`PresenceUpdateEvent.Since` is removed.** Discord's PRESENCE_UPDATE has no such field, so it was always null.
- **`AutoModerationActionExecutionEvent`:** `ChannelId` is `ulong?`, and `Action` is `AutoModerationAction?` (it was `object?`). It gained `RuleTriggerType`, `AlertSystemMessageId`, `Content`, `MatchedKeyword` and `MatchedContent`.
- **`AutoModerationRuleCreatedEvent`, `...UpdatedEvent` and `...DeletedEvent`:** `Rule` is a `DiscordAutoModerationRule?` filled from the payload (it was `object?`).
- **`RateLimitEventManager.RequestQueued` and `RateLimitRequestQueuedEvent` are removed.** They were never raised. Waits for the global limit are reported by `PreEmptiveWait` with the bucket ID `global`. See [Rate Limit Monitoring](Rate-Limit-Monitoring).

### Setup and sharding

- **The development-mode settings are gone:** `WithDevelopmentMode`, `WithDevelopmentGuild`, `WithDevelopmentGuilds` and the options `DevelopmentMode` and `DevelopmentGuildIds`. To see command changes at once, use `builder.WithCommandRegistration(CommandRegistration.PerServer)`. See [Command Registration](Command-Registration).
- **Distributed sharding was rebuilt.** `WithDistributedCoordinator(listenUrl, isOriginalCoordinator)` is obsolete: use `WithDistributedCoordinator(listenUrl)`. A worker now starts a temporary coordinator itself when the coordinator is lost. Cluster traffic is encrypted by the cluster itself. See [Distributed Sharding](Distributed-Sharding), [Distributed Failover](Distributed-Failover) and [Cluster Settings](Cluster-Settings).
- **`FromOptions` is stricter.** It refuses `ShardId` and `TotalShards` together with `ShardMode.Distributed`, an undefined `ShardMode`, a negative `MinimumClusterSize`, and a bad `WorkerId`. The last shard-mode builder call wins completely.

## New features

### Sharding and clusters

- Run shards in one process with `WithShards()` (every shard), or one shard per process with `WithSharding(shardId, totalShards)`. Change the count while running with `RestartWithShardCountAsync`. See [Sharding](Sharding) and [Sharding In One Process](Sharding-In-One-Process).
- `bot.Shards` and `bot.GetShard(id)` give each shard's status, guild count, latency and event rates (`ShardInfo`), and `bot.GetShardForGuild(guildId)` finds the shard of a server. Handlers see shard data only through a `[ShardContext] ShardInfo?` parameter, and only what `bot.ShareShardData` shares. See [Shard Info and Shared Data](Shard-Info-and-Shared-Data).
- `bot.SessionStarts` shows how many fresh logins the token has left, and `SessionStartsLow` warns when they run low.
- Distributed sharding: a coordinator hands out shards to workers with leases, a worker takes over when the coordinator is lost, and `WithMinimumClusterSize` and `WithWorkerShardLimit` tune the cluster. Before each fresh login, a worker asks the coordinator for a permit, so logins are spaced across the whole cluster. See [Cluster Login Permit](Cluster-Login-Permit).
- Shard events: `ShardConnected`, `ShardResumed`, `ShardDisconnected` on the bot, and the owner-only attributes `[OnShardConnected]`, `[OnShardResumed]`, `[OnShardDisconnected]` and `[OnSessionStartsLow]`. See [Sharding Troubleshooting](Sharding-Troubleshooting).

### Raw mode, hosting and custom addresses

- **Raw mode** (`WithRawMode()`): for a bot that forwards Discord's events. Every event arrives through `RawEventReceived`, and `[OnRawEvent]` handlers run. Send with `SendRawAsync`, `SendRawToShardAsync`, `SendRawToAllShardsAsync` and `SendRawRestAsync`. See [Raw Mode](Raw-Mode) and [Raw REST Calls](Raw-REST-Calls).
- **Server hosting** (`WithServerHosting`): one real bot serves other bots (clients), each seeing only its own server. See [Server Hosting](Server-Hosting), [Hosting Clients](Hosting-Clients), [Hosting What Clients Can Do](Hosting-What-Clients-Can-Do), [Hosting Limits](Hosting-Limits) and [Hosting Encryption and Certificates](Hosting-Encryption-and-Certificates).
- **Custom addresses:** `WithApiBaseUrl`, `WithGatewayUrl`, `WithProxy`, `WithHostCertificateFile`, `WithHostCertificatePin` and `WithEncryptedPlainConnections`. See [Custom Addresses and Proxy](Custom-Addresses-and-Proxy).
- **Application info:** `ApplicationInfo.Flags` (`ApplicationFlags`) shows the bot's privileged-intent flags. See [Application Info](Application-Info).

### Commands and handlers

- **Event attributes:** 45 shortcut attributes such as `[OnMemberJoined]`, `[OnMessageCreated]` and `[OnBanAdded]` (1.11.0 had 12), plus `[OnEvent]` for the rest. See [Events](Events) and [API: Event Attributes](API-Event-Attributes).
- **Checks:** `[RequireUserId]` and `[RequireUserList]` (a list your app fills while running, with `bot.AddToUserList`). See [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).
- **Registration:** `WithCommandRegistration` (`Global` or `PerServer`), `ForServer(guildId)` for a bot that belongs to one server, `[Global]`, and named server lists with `[ServerList]` and `bot.SetServerList`. `bot.AddCommands(assembly)` and `bot.RemoveCommands(assembly)` add and remove the handlers of a plugin loaded while the bot runs. See [Command Registration](Command-Registration).
- **Run-time commands:** `MapCommand`, `MapComponent`, `MapMenuCommand` and `CommandBuilder`. See [Runtime Commands](Runtime-Commands).

### Rate limits, traffic and statistics

- **Traffic control:** `bot.Traffic` sets rules and priorities per server and channel, and holds back heavy servers. See [Traffic Control](Traffic-Control).
- **Statistics:** `bot.GetStatistics()`, `GetServerStatistics` and `GetAllServerStatistics`, with `StatisticsWarning` events. See [Statistics](Statistics).
- **Message queues:** `bot.EnqueueMessage` joins short lines into fewer messages. See [Message Queues](Message-Queues).
- **Server index:** `FindServersByName`, `FindServerByLabel` and `SetServerLabel` find servers by name or by a label of your own, also in raw mode. See [Server Index](Server-Index).
- **`DiscordLimits`** lists Discord's limits in one place.

### Messages, entities and Discord features

- **More actions:** `SetServerProfileAsync` (the bot's nickname, avatar, banner and bio in one server), `ModifyChannelPositionsAsync` and `ModifyRolePositionsAsync`, and `ChannelPosition.NoCategory` to take a channel out of its category.
- **Bulk calls in batches:** `BulkBanAsync` and `BulkDeleteMessagesAsync` send in batches. If a later batch fails, `BulkOperationException<TResult>` says what the earlier batches did and which IDs were not sent. `BulkDeleteResult` lists the messages too old to delete.
- **Events:** `GuildMembersChunkEvent` has a `Nonce`.
- **Safer logging:** the bot token is kept encrypted in memory, `DiscordWebhook.ToString()` leaves out the token and URL, and log text from outside has token-like text hidden and control characters turned into spaces.

## Changed behavior

- **`GetMemberAsync`, `GetGuildMemberAsync` and `MemberHasRoleAsync`** use the cache only when this process gets that server's member events (the `GuildMembers` intent, a cached server and the server's shard run here). Otherwise they read from Discord on every call, and a server another worker runs is not kept in the cache by these reads. `GetUserAsync` can be out of date: pass `useCache: false` for the current user. See [Entity Cache and Preload](Entity-Cache-and-Preload).
- **`EditMessageAsync` with a `MessageBuilder`** now sends the builder's mention settings and flags (such as Components V2). Before, an edit used Discord's default mentions.
- **`TimeoutMemberAsync`** needs a duration above 0 and at most 28 days (`ArgumentOutOfRangeException` otherwise).
- **`StartAsync`** called while another call is starting waits for that start. `StopAsync` or `DisposeAsync` during a start cancels the start (`StartAsync` throws `ObjectDisposedException`).
- **Gateway:** a connection that gets no heartbeat answer is closed at the next heartbeat. An invalid session opens a new connection. A connection that cannot finish the WebSocket upgrade within 30 seconds is dropped.
- **A presence set with `SetPresenceAsync`** is kept per connection and sent at every later login.

## Fixed

- **`ReactionsCleared`** was never raised, because the library read the wrong fields of Discord's message. It now arrives.
- **`PruneMembersAsync`** returns the number of members pruned.
- **Rate limits:** the last 429 of a call that ran out of retries is counted, and the next call waits for it.
- **Commands:** cooldowns are kept per bot, so hosted clients of one host do not share them. A permission rule from `bot.Permissions` for a slash command matches the name Discord sends (lowercase and trimmed).
- **Cache:** a read from Discord that was still on the way no longer overwrites a change a gateway event made in the meantime.

## See also

- [Changelog 1.11.0](Changelog-1.11.0), for the changes before this release.
- [API Reference](API-Reference), with a page for each area and a link from each type to its guide.
