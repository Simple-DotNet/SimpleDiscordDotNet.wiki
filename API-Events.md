# Gateway events

DiscordEvents, the events the bot raises for what happens on Discord, and the payload types for servers, channels, members, roles, messages and bans.

Part of the [API Reference](API-Reference). Guides: [Events](Events).

### DiscordEvents

`static class`

Global static event hub for Discord bot events. Consumers can subscribe from any project without holding a DiscordBot instance. Guide: [Events](Events).

**Events**

- `static EventHandler<AuditLogEvent>? AuditLogEntryCreated` - Fired when a new audit log entry is created in a guild. Requires GUILD_MODERATION intent.
- `static EventHandler<AutoModerationActionExecutionEvent>? AutoModerationActionExecution` - Fired when an auto-moderation action is executed. Requires AUTO_MODERATION_EXECUTION intent.
- `static EventHandler<AutoModerationRuleCreatedEvent>? AutoModerationRuleCreated` - Fired when an auto-moderation rule is created. Requires AUTO_MODERATION_CONFIGURATION intent.
- `static EventHandler<AutoModerationRuleDeletedEvent>? AutoModerationRuleDeleted` - Fired when an auto-moderation rule is deleted. Requires AUTO_MODERATION_CONFIGURATION intent.
- `static EventHandler<AutoModerationRuleUpdatedEvent>? AutoModerationRuleUpdated` - Fired when an auto-moderation rule is updated. Requires AUTO_MODERATION_CONFIGURATION intent.
- `static EventHandler<BanEvent>? BanAdded` - Fired when a member is banned from a guild. Requires GUILD_MODERATION intent.
- `static EventHandler<BanEvent>? BanRemoved` - Fired when a member is unbanned from a guild. Requires GUILD_MODERATION intent.
- `static EventHandler<BotUserEvent>? BotUserUpdated` - Fired when the bot's user information is updated.
- `static EventHandler<ChannelEvent>? ChannelCreated` - Fired when a channel is created in a guild.
- `static EventHandler<ChannelEvent>? ChannelDeleted` - Fired when a channel is deleted from a guild.
- `static EventHandler<ChannelPinsUpdateEvent>? ChannelPinsUpdated` - Raised when a message is pinned or unpinned.
- `static EventHandler<ChannelEvent>? ChannelUpdated` - Fired when a channel is updated in a guild.
- `static EventHandler? Connected` - Fired when the bot successfully connects to Discord's gateway.
- `static EventHandler<DirectMessageEvent>? DirectMessageReceived` - Fired when a direct message is received.
- `static EventHandler<Exception?>? Disconnected` - Fired when the bot disconnects from Discord's gateway.
- `static EventHandler<Exception>? Error` - Fired when an error occurs in the bot.
- `static EventHandler<GatewayRateLimitedEvent>? GatewayRateLimited` - Raised when Discord rejects a gateway request for being too frequent.
- `static EventHandler<GuildEvent>? GuildAdded` - Fired when the bot joins a guild or receives GUILD_CREATE from Discord.
- `static EventHandler<GuildEmojisUpdateEvent>? GuildEmojisUpdated` - Fired when a guild's emojis are updated.
- `static EventHandler<GuildIntegrationsUpdateEvent>? GuildIntegrationsUpdated` - Fired when a guild's integrations are updated.
- `static EventHandler<GuildJoinRequestCreatedEvent>? GuildJoinRequestCreated` - Fired when a guild join request is created.
- `static EventHandler<GuildJoinRequestDeletedEvent>? GuildJoinRequestDeleted` - Fired when a guild join request is deleted.
- `static EventHandler<GuildJoinRequestUpdatedEvent>? GuildJoinRequestUpdated` - Fired when a guild join request is updated.
- `static EventHandler<GuildMembersChunkEvent>? GuildMembersChunk` - Fired when a chunk of guild members is received via REQUEST_GUILD_MEMBERS. Requires GUILD_MEMBERS intent.
- `static EventHandler<GuildEvent>? GuildReady` - Fired when a guild is fully loaded with all members, channels, roles, and emojis.
- `static EventHandler<string>? GuildRemoved` - Fired when the bot leaves or is removed from a guild. Event argument is the guild ID.
- `static EventHandler<GuildScheduledEventCreatedEvent>? GuildScheduledEventCreated` - Fired when a guild scheduled event is created.
- `static EventHandler<GuildScheduledEventDeletedEvent>? GuildScheduledEventDeleted` - Fired when a guild scheduled event is deleted.
- `static EventHandler<GuildScheduledEventUpdatedEvent>? GuildScheduledEventUpdated` - Fired when a guild scheduled event is updated.
- `static EventHandler<GuildScheduledEventUserAddedEvent>? GuildScheduledEventUserAdded` - Fired when a user subscribes to a guild scheduled event.
- `static EventHandler<GuildScheduledEventUserRemovedEvent>? GuildScheduledEventUserRemoved` - Fired when a user unsubscribes from a guild scheduled event.
- `static EventHandler<GuildEvent>? GuildUpdated` - Fired when a guild's information is updated.
- `static EventHandler<IntegrationCreatedEvent>? IntegrationCreated` - Fired when a guild integration is created.
- `static EventHandler<IntegrationDeletedEvent>? IntegrationDeleted` - Fired when a guild integration is deleted.
- `static EventHandler<IntegrationUpdatedEvent>? IntegrationUpdated` - Fired when a guild integration is updated.
- `static EventHandler<InteractionCreateEvent>? InteractionCreated` - Fired when an interaction (slash command, button, select menu, etc) is created.
- `static EventHandler<InviteCreateEvent>? InviteCreated` - Fired when an invite is created. Requires GUILD_INVITES intent.
- `static EventHandler<InviteDeleteEvent>? InviteDeleted` - Fired when an invite is deleted. Requires GUILD_INVITES intent.
- `static EventHandler<LogMessage>? Log` - Fired when the bot logs a message.
- `static EventHandler<MemberEvent>? MemberJoined` - Fired when a member joins a guild. Requires GUILD_MEMBERS intent.
- `static EventHandler<MemberEvent>? MemberLeft` - Fired when a member leaves a guild (includes kicks and bans). Requires GUILD_MEMBERS intent.
- `static EventHandler<MemberEvent>? MemberUpdated` - Fired when a member's information is updated (nickname, roles, etc). Requires GUILD_MEMBERS intent.
- `static EventHandler<MessageCreateEvent>? MessageCreated` - Fired when a message is created in any channel the bot can see.
- `static EventHandler<MessageEvent>? MessageDeleted` - Fired when a message is deleted.
- `static EventHandler<MessageEvent>? MessagesBulkDeleted` - Fired when multiple messages are deleted at once (bulk delete).
- `static EventHandler<MessageUpdateEvent>? MessageUpdated` - Fired when a message is edited.
- `static EventHandler<PollVoteAddedEvent>? PollVoteAdded` - Fired when a vote is added to a poll.
- `static EventHandler<PollVoteRemovedEvent>? PollVoteRemoved` - Fired when a vote is removed from a poll.
- `static EventHandler<PresenceUpdateEvent>? PresenceUpdated` - Fired when a user's presence updates (status, activity, etc). Requires GUILD_PRESENCES intent.
- `static EventHandler<ReactionEvent>? ReactionAdded` - Fired when a reaction is added to a message.
- `static EventHandler<ReactionEvent>? ReactionRemoved` - Fired when a reaction is removed from a message.
- `static EventHandler<MessageEvent>? ReactionsCleared` - Fired when all reactions are removed from a message.
- `static EventHandler<ReactionEvent>? ReactionsClearedForEmoji` - Fired when all reactions for a specific emoji are removed from a message.
- `static EventHandler<RoleEvent>? RoleCreated` - Fired when a role is created in a guild.
- `static EventHandler<RoleEvent>? RoleDeleted` - Fired when a role is deleted from a guild.
- `static EventHandler<RoleEvent>? RoleUpdated` - Fired when a role is updated in a guild.
- `static EventHandler? SessionResumed` - Fired when the bot successfully resumes a gateway session after a disconnect.
- `static EventHandler<StageInstanceCreatedEvent>? StageInstanceCreated` - Fired when a stage instance is created.
- `static EventHandler<StageInstanceDeletedEvent>? StageInstanceDeleted` - Fired when a stage instance is deleted.
- `static EventHandler<StageInstanceUpdatedEvent>? StageInstanceUpdated` - Fired when a stage instance is updated.
- `static EventHandler<ThreadEvent>? ThreadCreated` - Fired when a thread is created in a guild.
- `static EventHandler<ThreadEvent>? ThreadDeleted` - Fired when a thread is deleted from a guild.
- `static EventHandler<ThreadListSyncEvent>? ThreadListSynced` - Raised when the bot gains access to a channel and receives its active threads.
- `static EventHandler<ThreadMembersUpdateEvent>? ThreadMembersUpdated` - Raised when people are added to or removed from a thread.
- `static EventHandler<ThreadMemberUpdateEvent>? ThreadMemberUpdated` - Raised when the bot's own membership of a thread changes.
- `static EventHandler<ThreadEvent>? ThreadUpdated` - Fired when a thread is updated in a guild.
- `static EventHandler<TypingStartEvent>? TypingStarted` - Fired when a user starts typing in a channel. Requires GUILD_MESSAGE_TYPING or DM_MESSAGE_TYPING intent.
- `static EventHandler<VoiceServerUpdateEvent>? VoiceServerUpdated` - Fired when a voice server is updated for a guild.
- `static EventHandler<VoiceStateUpdateEvent>? VoiceStateUpdated` - Fired when a user's voice state changes (joins/leaves/mutes/deafens). Requires GUILD_VOICE_STATES intent.
- `static EventHandler<WebhooksUpdateEvent>? WebhooksUpdated` - Fired when a channel's webhooks are updated.

**Methods**

- `static void UnsubscribeAll()` - Clears every subscriber from every static event on this class. Use this only during controlled shutdown or DI container disposal to break strong references that would otherwise prevent GC.

---

### EntityChange\<T>

`sealed class` : `IEquatable<EntityChange<T>>`

Represents a before/after snapshot of an entity change. Used for update events to provide both the previous and current state. Guide: [Events](Events).

**Properties**

- `T After { get; init; }` - The state of the entity after the change.
- `T? Before { get; init; }` - The state of the entity before the change. May be null if not cached.
- `bool HasBefore { get; }` - Returns true if we have the before state available.

---

### RawGatewayEvent

`sealed class` : `IEquatable<RawGatewayEvent>`

One gateway dispatch exactly as Discord sent it: its name, its data, its sequence number and the shard that received it. Guide: [Owner Events](Owner-Events).

**Properties**

- `JsonElement Data { get; init; }` - The "d" value. It is a copy, so it stays valid after the handler returns.
- `string Name { get; init; }` - The dispatch name, for example MESSAGE_CREATE.
- `long? Sequence { get; init; }` - The "s" value, Discord's sequence number for this connection. Null from HostedServer.EventReceived.
- `int ShardId { get; init; }` - The shard that received it. 0 for an unsharded bot, and always 0 from HostedServer.EventReceived.

---

### BotUserEvent

`sealed class` : `IEquatable<BotUserEvent>`

Payload for bot user update events. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordUser? BeforeUpdate { get; init; }` - The previous state of the user before the update, if available in cache. Represents a point-in-time view captured before the update occurred.
- `bool HasBeforeUpdate { get; }` - Returns true if we have the before state available.
- `DiscordUser User { get; init; }` - The user entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

---

### GuildEvent

`sealed class` : `IEquatable<GuildEvent>`

Payload for guild-related events. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordGuild? BeforeUpdate { get; init; }` - The previous state of the guild before the update. Only populated for GuildUpdated events when the guild was previously cached.
- `DiscordGuild Guild { get; init; }` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate { get; }` - Returns true if this is an update event with before state available.

---

### ChannelEvent

`sealed class` : `IEquatable<ChannelEvent>`

Payload for channel-related events, including the channel and its guild. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordChannel? BeforeUpdate { get; init; }` - The previous state of the channel before the update. Only populated for ChannelUpdated events when the channel was previously cached.
- `DiscordChannel Channel { get; init; }` - The channel entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `DiscordGuild Guild { get; init; }` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate { get; }` - Returns true if this is an update event with before state available.

---

### ChannelPinsUpdateEvent

`sealed class` : `IEquatable<ChannelPinsUpdateEvent>`

Raised when a message is pinned or unpinned. Discord doesn't send this when a pinned message is deleted. Guide: [Events](Events).

**Properties**

- `ulong ChannelId { get; init; }`
- `ulong? GuildId { get; init; }` - The guild, or null in a DM.
- `DateTimeOffset? LastPinTimestamp { get; init; }` - When the most recent pin was made, or null if the channel has no pins left.

---

### MemberEvent

`sealed class` : `IEquatable<MemberEvent>`

Payload for member-related events, including the member, user, and guild. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordMember? BeforeUpdate { get; init; }` - The previous state of the member before the update. Only populated for MemberUpdated events when the member was previously cached.
- `DiscordGuild Guild { get; init; }` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate { get; }` - Returns true if this is an update event with before state available.
- `DiscordMember Member { get; init; }` - The member entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `DiscordUser User { get; init; }` - The user entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

---

### RoleEvent

`sealed class` : `IEquatable<RoleEvent>`

Payload for role-related events. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordRole? BeforeUpdate { get; init; }` - The previous state of the role before the update. Only populated for RoleUpdated events when the role was previously cached.
- `DiscordGuild Guild { get; init; }` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate { get; }` - Returns true if this is an update event with before state available.
- `DiscordRole Role { get; init; }` - The role entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

---

### MessageEvent

`sealed class` : `IEquatable<MessageEvent>`

Payload for message delete events. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordChannel? Channel { get; init; }` - The channel entity from cache at the time of the event, if available. Represents a point-in-time view captured when the event occurred.
- `ulong ChannelId { get; init; }`
- `DiscordMessage? DeletedMessage { get; init; }` - The message that was deleted, if it was previously cached. For bulk deletes, this will be null.
- `DiscordGuild? Guild { get; init; }` - The guild entity from cache at the time of the event, if available and this was a guild message.
- `ulong? GuildId { get; init; }`
- `ulong MessageId { get; init; }`

---

### MessageUpdateEvent

`sealed class` : `IEquatable<MessageUpdateEvent>`

Payload for message update events. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordMessage? BeforeUpdate { get; init; }` - The previous state of the message before the update, if it was previously cached.
- `DiscordChannel? Channel { get; init; }` - The channel entity from cache at the time of the event, if available. Represents a point-in-time view captured when the event occurred.
- `ulong ChannelId { get; init; }`
- `string? Content { get; init; }` - Updated content, if changed. Discord sends partial updates.
- `DateTimeOffset? EditedTimestamp { get; init; }` - Edited timestamp.
- `DiscordGuild? Guild { get; init; }` - The guild entity from cache at the time of the event, if available and this is a guild message.
- `ulong? GuildId { get; init; }`
- `bool HasBeforeUpdate { get; }` - Returns true if we have the before state available.
- `ulong MessageId { get; init; }`

---

### DirectMessageEvent

`sealed class`

Event payload for direct (DM) messages. Provides the raw message and a convenient context that allows responding via REST. Guide: [Events](Events).

**Properties**

- `CommandContext Context { get; init; }`
- `MessageCreateEventRaw Message { get; init; }`

---

### BanEvent

`sealed class` : `IEquatable<BanEvent>`

Payload for ban-related events. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordGuild Guild { get; init; }` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `DiscordMember? Member { get; init; }` - The member entity from cache at the time of the event, if they were cached before the ban.
- `DiscordUser User { get; init; }` - The user entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

---
