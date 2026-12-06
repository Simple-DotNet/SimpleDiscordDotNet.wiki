# Entities: audit logs, auto moderation, events and bulk results

Scheduled events, stage instances, auto moderation rules, the audit log, and the results of bulk bans and bulk deletes.

Part of the [API Reference](API-Reference). Guides: [Moderation](Moderation), [Entities](Entities).

### DiscordScheduledEvent

`sealed class` : `IEquatable<DiscordScheduledEvent>`

A scheduled event of a server. Guide: [Moderation](Moderation).

**Properties**

- `string? Channel_Id { get; init; }`
- `DiscordUser? Creator { get; init; }`
- `string? Creator_Id { get; init; }`
- `string? Description { get; init; }`
- `string? Entity_Id { get; init; }`
- `int? Entity_Type { get; init; }`
- `string Guild_Id { get; init; }`
- `string Id { get; init; }`
- `string? Image { get; init; }`
- `string Name { get; init; }`
- `int? Privacy_Level { get; init; }`
- `DateTimeOffset? Scheduled_End_Time { get; init; }`
- `DateTimeOffset? Scheduled_Start_Time { get; init; }`
- `int? Status { get; init; }`
- `int? User_Count { get; init; }`

---

### DiscordStageInstance

`sealed class` : `IEquatable<DiscordStageInstance>`

A live stage session in a stage channel. Guide: [Moderation](Moderation).

**Properties**

- `string Channel_Id { get; init; }`
- `bool? Discoverable_Disabled { get; init; }`
- `string Guild_Id { get; init; }`
- `string? Guild_Scheduled_Event_Id { get; init; }`
- `string Id { get; init; }`
- `int? Privacy_Level { get; init; }`
- `string Topic { get; init; }`

---

### DiscordAutoModerationRule

`sealed class` : `IEquatable<DiscordAutoModerationRule>`

One auto moderation rule of a server. Guide: [Moderation](Moderation).

**Properties**

- `string Creator_Id { get; init; }`
- `bool? Enabled { get; init; }`
- `int? Event_Type { get; init; }`
- `string[]? Exempt_Channels { get; init; }`
- `string[]? Exempt_Roles { get; init; }`
- `string Guild_Id { get; init; }`
- `string Id { get; init; }`
- `string Name { get; init; }`
- `int? Trigger_Type { get; init; }`

---

### DiscordAuditLog

`sealed class` : `IEquatable<DiscordAuditLog>`

Represents the full audit log response from Discord API. Contains audit log entries and associated users/resources. Guide: [Audit Logs](Audit-Logs).

**Properties**

- `DiscordAuditLogEntry[] audit_log_entries { get; init; }` - List of audit log entries
- `JsonElement[]? guild_scheduled_events { get; init; }` - List of guild scheduled events found in the audit log
- `JsonElement[]? integrations { get; init; }` - List of integrations found in the audit log
- `DiscordChannel[]? threads { get; init; }` - List of threads found in the audit log
- `DiscordUser[]? users { get; init; }` - List of users found in the audit log
- `JsonElement[]? webhooks { get; init; }` - List of webhooks found in the audit log

---

### DiscordAuditLogEntry

`sealed class` : `IEquatable<DiscordAuditLogEntry>`

Represents a Discord audit log entry. Audit logs track administrative actions in a guild. Guide: [Audit Logs](Audit-Logs).

**Properties**

- `int action_type { get; init; }` - Type of action that occurred
- `AuditLogChange[]? changes { get; init; }` - Changes made to the target
- `string id { get; init; }` - ID of the entry
- `AuditLogOptions? options { get; init; }` - Additional info for certain action types
- `string? reason { get; init; }` - Reason for the change (0-512 characters)
- `string? target_id { get; init; }` - ID of the affected entity (channel, user, role, etc.)
- `string? user_id { get; init; }` - User ID who made the changes

---

### AuditLogAction

`enum`

Discord audit log action types. Guide: [Audit Logs](Audit-Logs).

- `GuildUpdate = 1` - Server settings were updated
- `ChannelCreate = 10` - Channel was created
- `ChannelUpdate = 11` - Channel settings were updated
- `ChannelDelete = 12` - Channel was deleted
- `ChannelOverwriteCreate = 13` - Permission overwrite was created
- `ChannelOverwriteUpdate = 14` - Permission overwrite was updated
- `ChannelOverwriteDelete = 15` - Permission overwrite was deleted
- `MemberKick = 20` - Member was removed from server
- `MemberPrune = 21` - Members were pruned from server
- `MemberBanAdd = 22` - Member was banned from server
- `MemberBanRemove = 23` - Member was unbanned from server
- `MemberUpdate = 24` - Member was updated
- `MemberRoleUpdate = 25` - Member's roles were updated
- `MemberMove = 26` - Member was moved to a different voice channel
- `MemberDisconnect = 27` - Member was disconnected from voice
- `BotAdd = 28` - Bot was added to server
- `RoleCreate = 30` - Role was created
- `RoleUpdate = 31` - Role was updated
- `RoleDelete = 32` - Role was deleted
- `InviteCreate = 40` - Invite was created
- `InviteUpdate = 41` - Invite was updated
- `InviteDelete = 42` - Invite was deleted
- `WebhookCreate = 50` - Webhook was created
- `WebhookUpdate = 51` - Webhook was updated
- `WebhookDelete = 52` - Webhook was deleted
- `EmojiCreate = 60` - Emoji was created
- `EmojiUpdate = 61` - Emoji was updated
- `EmojiDelete = 62` - Emoji was deleted
- `MessageDelete = 72` - Single message was deleted
- `MessageBulkDelete = 73` - Multiple messages were deleted
- `MessagePin = 74` - Message was pinned
- `MessageUnpin = 75` - Message was unpinned
- `IntegrationCreate = 80` - Integration was created
- `IntegrationUpdate = 81` - Integration was updated
- `IntegrationDelete = 82` - Integration was deleted
- `StageInstanceCreate = 83` - Stage instance was created
- `StageInstanceUpdate = 84` - Stage instance was updated
- `StageInstanceDelete = 85` - Stage instance was deleted
- `StickerCreate = 90` - Sticker was created
- `StickerUpdate = 91` - Sticker was updated
- `StickerDelete = 92` - Sticker was deleted
- `GuildScheduledEventCreate = 100` - Scheduled event was created
- `GuildScheduledEventUpdate = 101` - Scheduled event was updated
- `GuildScheduledEventDelete = 102` - Scheduled event was deleted
- `ThreadCreate = 110` - Thread was created
- `ThreadUpdate = 111` - Thread was updated
- `ThreadDelete = 112` - Thread was deleted
- `AutoModerationRuleCreate = 140` - Auto moderation rule was created
- `AutoModerationRuleUpdate = 141` - Auto moderation rule was updated
- `AutoModerationRuleDelete = 142` - Auto moderation rule was deleted
- `AutoModerationBlockMessage = 143` - Auto moderation blocked a message
- `AutoModerationFlagToChannel = 144` - Auto moderation flagged a message
- `AutoModerationUserCommunicationDisabled = 145` - Auto moderation timed out a member

---

### AuditLogChange

`sealed class` : `IEquatable<AuditLogChange>`

Represents a change to an entity in an audit log entry. Guide: [Moderation](Moderation).

**Properties**

- `string key { get; init; }` - Name of audit log change key
- `JsonElement? new_value { get; init; }` - New value of the key
- `JsonElement? old_value { get; init; }` - Old value of the key

---

### AuditLogOptions

`sealed class` : `IEquatable<AuditLogOptions>`

Optional audit log data for certain action types. Guide: [Moderation](Moderation).

**Properties**

- `string? channel_id { get; init; }` - Channel in which the entities were targeted
- `int? count { get; init; }` - Number of entities that were targeted
- `int? delete_member_days { get; init; }` - Number of days after which inactive members were kicked
- `string? id { get; init; }` - ID of the overwritten entity
- `int? members_removed { get; init; }` - Number of members removed by the prune
- `string? message_id { get; init; }` - ID of the message that was targeted
- `string? role_name { get; init; }` - Name of the role
- `string? type { get; init; }` - Type of overwritten entity (role or member)

---

### BulkBanResult

`sealed class` : `IEquatable<BulkBanResult>`

The outcome of a bulk ban. Guide: [Moderation](Moderation).

**Properties**

- `ulong[] Banned_Users { get; init; }` - Users who were banned.
- `ulong[] Failed_Users { get; init; }` - Users who couldn't be banned.

---

### BulkDeleteResult

`sealed class` : `IEquatable<BulkDeleteResult>`

What a bulk delete did. Discord can't bulk delete messages older than 2 weeks, so those are listed here instead of deleted. Guide: [Messages](Entity-Messages).

**Properties**

- `IReadOnlyList<ulong> Deleted { get; init; }` - Messages that were deleted.
- `IReadOnlyList<ulong> TooOld { get; init; }` - Messages older than 2 weeks, which were not deleted.

---

### BulkOperationException\<TResult>

`sealed class` : `Exception`

Thrown when a bulk call sent in batches fails after earlier batches already took effect. Guide: [Messages](Entity-Messages).

**Constructors**

- `BulkOperationException(string message, TResult? completed, IReadOnlyList<ulong> notDone, Exception innerException)`

**Properties**

- `TResult? Completed { get; }` - What the batches sent before the failure did.
- `IReadOnlyList<ulong> NotDone { get; }` - IDs in the failed batch and the batches after it. None of them were sent successfully.

---
