# Event payloads: emojis, integrations, invites, voice, reactions and threads

The payload types for events about emojis, integrations, invites, webhooks, voice, typing, presence, reactions and threads.

Part of the [API Reference](API-Reference). Guides: [Events](Events).

### GuildEmojisUpdateEvent

`sealed class` : `IEquatable<GuildEmojisUpdateEvent>`

Public event payload for GUILD_EMOJIS_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `DiscordEmoji[] Emojis { get; init; }`
- `ulong GuildId { get; init; }`

---

### GuildMembersChunkEvent

`sealed class` : `IEquatable<GuildMembersChunkEvent>`

Gateway payload for GUILD_MEMBERS_CHUNK dispatch. Contains a chunk of members from REQUEST_GUILD_MEMBERS. Guide: [Events](Events).

**Properties**

- `int ChunkCount { get; init; }`
- `int ChunkIndex { get; init; }`
- `DiscordGuild? Guild { get; init; }` - The server this chunk is for.
- `ulong GuildId { get; init; }`
- `DiscordMember[] Members { get; init; }`
- `string? Nonce { get; init; }` - The nonce of the member request this chunk answers, or null when the request had none (or Discord ignored it).

---

### GuildIntegrationsUpdateEvent

`sealed class` : `IEquatable<GuildIntegrationsUpdateEvent>`

Gateway payload for GUILD_INTEGRATIONS_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong GuildId { get; init; }` - The guild ID where integrations were updated.

---

### IntegrationCreatedEvent

`sealed class` : `IEquatable<IntegrationCreatedEvent>`

Gateway payload for INTEGRATION_CREATE dispatch. Guide: [Events](Events).

**Properties**

- `bool Enabled { get; init; }` - Whether the integration is enabled.
- `ulong GuildId { get; init; }` - The guild ID where the integration was created.
- `ulong IntegrationId { get; init; }` - The ID of the integration.
- `string Name { get; init; }` - The name of the integration.
- `string Type { get; init; }` - The type of the integration (e.g., twitch, youtube).

---

### IntegrationUpdatedEvent

`sealed class` : `IEquatable<IntegrationUpdatedEvent>`

Gateway payload for INTEGRATION_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `bool Enabled { get; init; }` - Whether the integration is enabled.
- `ulong GuildId { get; init; }` - The guild ID where the integration was updated.
- `ulong IntegrationId { get; init; }` - The ID of the integration.
- `string Name { get; init; }` - The updated name of the integration.
- `string Type { get; init; }` - The updated type of the integration.

---

### IntegrationDeletedEvent

`sealed class` : `IEquatable<IntegrationDeletedEvent>`

Gateway payload for INTEGRATION_DELETE dispatch. Guide: [Events](Events).

**Properties**

- `ulong? ApplicationId { get; init; }` - The application ID associated with the integration (if any).
- `ulong GuildId { get; init; }` - The guild ID where the integration was deleted.
- `ulong IntegrationId { get; init; }` - The ID of the integration.

---

### InviteCreateEvent

`sealed class` : `IEquatable<InviteCreateEvent>`

Gateway payload for INVITE_CREATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong ChannelId { get; init; }` - The channel ID where the invite was created.
- `string Code { get; init; }` - The invite code.
- `DateTimeOffset CreatedAt { get; init; }` - When the invite was created.
- `ulong GuildId { get; init; }` - The guild ID where the invite was created.
- `DiscordUser Inviter { get; init; }` - The user who created the invite.
- `int? MaxAge { get; init; }` - Duration in seconds after which the invite expires.
- `int? MaxUses { get; init; }` - Number of times the invite can be used.
- `bool Temporary { get; init; }` - Whether the invite is temporary (invited users kicked after disconnect).

---

### InviteDeleteEvent

`sealed class` : `IEquatable<InviteDeleteEvent>`

Gateway payload for INVITE_DELETE dispatch. Guide: [Events](Events).

**Properties**

- `ulong ChannelId { get; init; }` - The channel ID where the invite was deleted.
- `string Code { get; init; }` - The invite code.
- `ulong GuildId { get; init; }` - The guild ID where the invite was deleted.

---

### WebhooksUpdateEvent

`sealed class` : `IEquatable<WebhooksUpdateEvent>`

Gateway payload for WEBHOOKS_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong ChannelId { get; init; }` - The channel ID where webhooks were updated.
- `ulong GuildId { get; init; }` - The guild ID where webhooks were updated.

---

### VoiceStateUpdateEvent

`sealed class` : `IEquatable<VoiceStateUpdateEvent>`

Gateway payload for VOICE_STATE_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong? ChannelId { get; init; }` - The channel ID where the user is connected (null if disconnected).
- `bool Deaf { get; init; }` - Whether the user is server deafened.
- `ulong GuildId { get; init; }` - The guild ID where the voice state was updated.
- `bool Mute { get; init; }` - Whether the user is server muted.
- `DateTimeOffset? RequestToSpeakTimestamp { get; init; }` - When the user requested to speak (nullable).
- `bool SelfDeaf { get; init; }` - Whether the user is self deafened.
- `bool SelfMute { get; init; }` - Whether the user is self muted.
- `string SessionId { get; init; }` - Session ID for the voice connection.
- `bool Suppress { get; init; }` - Whether the user is suppressed (priority speaker).
- `ulong UserId { get; init; }` - The user ID whose voice state changed.

---

### VoiceServerUpdateEvent

`sealed class` : `IEquatable<VoiceServerUpdateEvent>`

Gateway payload for VOICE_SERVER_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `string Endpoint { get; init; }` - The voice server endpoint URL.
- `ulong GuildId { get; init; }` - The guild ID where the voice server was updated.
- `string Token { get; init; }` - The authentication token for the voice server.

---

### TypingStartEvent

`sealed class` : `IEquatable<TypingStartEvent>`

Gateway payload for TYPING_START dispatch. Guide: [Events](Events).

**Properties**

- `ulong ChannelId { get; init; }` - The channel ID where the user started typing.
- `ulong? GuildId { get; init; }` - The guild ID if typing occurred in a guild channel.
- `DiscordMember? Member { get; init; }` - Member object if typing occurred in a guild.
- `int Timestamp { get; init; }` - Unix timestamp (in seconds) when the user started typing.
- `ulong UserId { get; init; }` - The user ID who started typing.

---

### PresenceUpdateEvent

`sealed class` : `IEquatable<PresenceUpdateEvent>`

Gateway payload for PRESENCE_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `Activity[] Activities { get; init; }` - The user's current activities.
- `ulong GuildId { get; init; }` - The guild ID where the presence was updated.
- `string Status { get; init; }` - The user's new status (online, idle, dnd, offline).
- `DiscordUser User { get; init; }` - The user whose presence changed.

---

### Activity

`sealed class` : `IEquatable<Activity>`

Represents a Discord activity. Guide: [Events](Events).

**Properties**

- `DateTimeOffset? CreatedAt { get; init; }` - When the activity was added to the user's session (Discord's `created_at`).
- `string Name { get; init; }` - Activity name.
- `int Type { get; init; }` - Activity type (0-5).
- `string? Url { get; init; }` - Stream URL, if type is streaming.

---

### ReactionEvent

`sealed class` : `IEquatable<ReactionEvent>`

Payload for reaction events. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordChannel? Channel { get; init; }` - The channel entity from cache at the time of the event, if available. Represents a point-in-time view captured when the event occurred.
- `ulong ChannelId { get; init; }`
- `DiscordEmoji Emoji { get; init; }`
- `DiscordGuild? Guild { get; init; }` - The guild entity from cache at the time of the event, if available and this is a guild message.
- `ulong? GuildId { get; init; }`
- `ulong MessageId { get; init; }`
- `ulong UserId { get; init; }`

---

### ThreadEvent

`sealed class` : `IEquatable<ThreadEvent>`

Payload for thread-related events. Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordChannel? BeforeUpdate { get; init; }` - The previous state of the thread before the update. Only populated for ThreadUpdated events when the thread was previously cached.
- `DiscordGuild Guild { get; init; }` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate { get; }` - Returns true if this is an update event with before state available.
- `DiscordChannel Thread { get; init; }` - The thread (channel) entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

---

### ThreadListSyncEvent

`sealed class` : `IEquatable<ThreadListSyncEvent>`

Raised when the bot gains access to a channel and receives its active threads. Guide: [Events](Events).

**Properties**

- `ulong[]? ChannelIds { get; init; }` - The parent channels that were synced. Null means the entire guild.
- `ulong GuildId { get; init; }`
- `DiscordChannel[] Threads { get; init; }`

---

### ThreadMembersUpdateEvent

`sealed class` : `IEquatable<ThreadMembersUpdateEvent>`

Raised when people are added to or removed from a thread. Without the GuildMembers intent, this only fires when the bot itself was added or removed. Guide: [Events](Events).

**Properties**

- `ulong[] AddedUserIds { get; init; }`
- `ulong GuildId { get; init; }`
- `int MemberCount { get; init; }` - Approximate member count, capped at 50 by Discord.
- `ulong[] RemovedUserIds { get; init; }`
- `ulong ThreadId { get; init; }`

---

### ThreadMemberUpdateEvent

`sealed class` : `IEquatable<ThreadMemberUpdateEvent>`

Raised when the bot's own membership of a thread changes. Guide: [Events](Events).

**Properties**

- `ulong GuildId { get; init; }`
- `ulong ThreadId { get; init; }`
- `ulong UserId { get; init; }`

---
