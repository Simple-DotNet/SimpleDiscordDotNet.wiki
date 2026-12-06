# Event payloads: scheduled events, stages, polls and auto moderation

The payload types for events about scheduled events, stage instances, poll votes, auto moderation, the audit log and join requests, plus the gateway rate limit event.

Part of the [API Reference](API-Reference). Guides: [Events](Events), [Moderation](Moderation).

### GuildScheduledEventCreatedEvent

`sealed class` : `IEquatable<GuildScheduledEventCreatedEvent>`

Gateway payload for GUILD_SCHEDULED_EVENT_CREATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong? ChannelId { get; init; }` - The channel ID where the event will take place (if applicable).
- `string? Description { get; init; }` - The description of the scheduled event.
- `DateTimeOffset? EndTime { get; init; }` - The end time of the scheduled event (if applicable).
- `ulong EventId { get; init; }` - The ID of the scheduled event.
- `ulong GuildId { get; init; }` - The guild ID where the scheduled event was created.
- `string Name { get; init; }` - The name of the scheduled event.
- `DateTimeOffset StartTime { get; init; }` - The start time of the scheduled event.

---

### GuildScheduledEventUpdatedEvent

`sealed class` : `IEquatable<GuildScheduledEventUpdatedEvent>`

Gateway payload for GUILD_SCHEDULED_EVENT_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong? ChannelId { get; init; }` - The updated channel ID where the event will take place (if applicable).
- `string? Description { get; init; }` - The updated description of the scheduled event.
- `DateTimeOffset? EndTime { get; init; }` - The updated end time of the scheduled event (if applicable).
- `ulong EventId { get; init; }` - The ID of the scheduled event.
- `ulong GuildId { get; init; }` - The guild ID where the scheduled event was updated.
- `string Name { get; init; }` - The updated name of the scheduled event.
- `DateTimeOffset StartTime { get; init; }` - The updated start time of the scheduled event.

---

### GuildScheduledEventDeletedEvent

`sealed class` : `IEquatable<GuildScheduledEventDeletedEvent>`

Gateway payload for GUILD_SCHEDULED_EVENT_DELETE dispatch. Guide: [Events](Events).

**Properties**

- `ulong? ChannelId { get; init; }` - The channel ID where the event was scheduled (if applicable).
- `string? Description { get; init; }` - The description of the scheduled event before deletion.
- `ulong EventId { get; init; }` - The ID of the scheduled event.
- `ulong GuildId { get; init; }` - The guild ID where the scheduled event was deleted.
- `string Name { get; init; }` - The name of the scheduled event before deletion.

---

### GuildScheduledEventUserAddedEvent

`sealed class` : `IEquatable<GuildScheduledEventUserAddedEvent>`

Gateway payload for GUILD_SCHEDULED_EVENT_USER_ADD dispatch. Guide: [Events](Events).

**Properties**

- `ulong EventId { get; init; }` - The ID of the scheduled event.
- `ulong GuildId { get; init; }` - The guild ID where the scheduled event is located.
- `ulong UserId { get; init; }` - The ID of the user who was added to the event.

---

### GuildScheduledEventUserRemovedEvent

`sealed class` : `IEquatable<GuildScheduledEventUserRemovedEvent>`

Gateway payload for GUILD_SCHEDULED_EVENT_USER_REMOVE dispatch. Guide: [Events](Events).

**Properties**

- `ulong EventId { get; init; }` - The ID of the scheduled event.
- `ulong GuildId { get; init; }` - The guild ID where the scheduled event is located.
- `ulong UserId { get; init; }` - The ID of the user who was removed from the event.

---

### StageInstanceCreatedEvent

`sealed class` : `IEquatable<StageInstanceCreatedEvent>`

Gateway payload for STAGE_INSTANCE_CREATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong ChannelId { get; init; }` - The channel ID where the stage instance is located.
- `ulong GuildId { get; init; }` - The guild ID where the stage instance was created.
- `int PrivacyLevel { get; init; }` - The privacy level of the stage instance.
- `ulong StageInstanceId { get; init; }` - The ID of the stage instance.
- `string? Topic { get; init; }` - The topic of the stage instance.

---

### StageInstanceUpdatedEvent

`sealed class` : `IEquatable<StageInstanceUpdatedEvent>`

Gateway payload for STAGE_INSTANCE_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong ChannelId { get; init; }` - The channel ID where the stage instance is located.
- `ulong GuildId { get; init; }` - The guild ID where the stage instance was updated.
- `int PrivacyLevel { get; init; }` - The updated privacy level of the stage instance.
- `ulong StageInstanceId { get; init; }` - The ID of the stage instance.
- `string? Topic { get; init; }` - The updated topic of the stage instance.

---

### StageInstanceDeletedEvent

`sealed class` : `IEquatable<StageInstanceDeletedEvent>`

Gateway payload for STAGE_INSTANCE_DELETE dispatch. Guide: [Events](Events).

**Properties**

- `ulong ChannelId { get; init; }` - The channel ID where the stage instance was located.
- `ulong GuildId { get; init; }` - The guild ID where the stage instance was deleted.
- `int PrivacyLevel { get; init; }` - The privacy level of the stage instance before deletion.
- `ulong StageInstanceId { get; init; }` - The ID of the stage instance.
- `string? Topic { get; init; }` - The topic of the stage instance before deletion.

---

### PollVoteAddedEvent

`sealed class` : `IEquatable<PollVoteAddedEvent>`

Gateway payload for MESSAGE_POLL_VOTE_ADD dispatch. Guide: [Events](Events).

**Properties**

- `ulong AnswerId { get; init; }` - The ID of the poll answer that was voted for.
- `ulong ChannelId { get; init; }` - The channel ID where the vote was added.
- `ulong? GuildId { get; init; }` - The guild ID where the vote was added (if any).
- `ulong MessageId { get; init; }` - The message ID containing the poll.
- `ulong UserId { get; init; }` - The ID of the user who voted.

---

### PollVoteRemovedEvent

`sealed class` : `IEquatable<PollVoteRemovedEvent>`

Gateway payload for MESSAGE_POLL_VOTE_REMOVE dispatch. Guide: [Events](Events).

**Properties**

- `ulong AnswerId { get; init; }` - The ID of the poll answer that was removed.
- `ulong ChannelId { get; init; }` - The channel ID where the vote was removed.
- `ulong? GuildId { get; init; }` - The guild ID where the vote was removed (if any).
- `ulong MessageId { get; init; }` - The message ID containing the poll.
- `ulong UserId { get; init; }` - The ID of the user who removed their vote.

---

### AutoModerationAction

`sealed class` : `IEquatable<AutoModerationAction>`

An auto moderation action as Discord sends it in AUTO_MODERATION_ACTION_EXECUTION. Guide: [Events](Events).

**Properties**

- `ulong? ChannelId { get; init; }` - For a send-alert-message action, the channel the alert goes to. Null for the other types.
- `string? CustomMessage { get; init; }` - For a block-message action, the text shown to the member when a message is blocked, if the rule has one.
- `int? DurationSeconds { get; init; }` - For a timeout action, the length of the timeout in seconds. Null for the other types.
- `int Type { get; init; }` - Discord's action type: 1 block message, 2 send alert message, 3 timeout, 4 block member interaction.

---

### AutoModerationActionExecutionEvent

`sealed class` : `IEquatable<AutoModerationActionExecutionEvent>`

Gateway payload for AUTO_MODERATION_ACTION_EXECUTION dispatch. Guide: [Events](Events).

**Properties**

- `AutoModerationAction? Action { get; init; }` - The action that was executed. Null when Discord sent none.
- `ulong? AlertSystemMessageId { get; init; }` - The ID of the system alert message posted by the action. Null unless the action sent an alert message.
- `ulong? ChannelId { get; init; }` - The ID of the channel where the content was posted. Null when Discord sent none (it is optional in the payload).
- `string? Content { get; init; }` - The user-generated text that triggered the rule. Discord documents that it requires the message content intent.
- `ulong GuildId { get; init; }` - The guild ID where the action was executed.
- `string? MatchedContent { get; init; }` - The part of `Content` that matched. Discord documents that it requires the message content intent.
- `string? MatchedKeyword { get; init; }` - The word or phrase from the rule that matched, or null when none did.
- `ulong? MessageId { get; init; }` - The ID of the message that triggered the action. Null when the message was blocked or the content was not part of a message.
- `ulong RuleId { get; init; }` - The ID of the auto moderation rule that triggered the action.
- `int? RuleTriggerType { get; init; }` - The trigger type of the rule that fired (Discord's trigger_type number), or null when Discord sent none.
- `ulong UserId { get; init; }` - The ID of the user who triggered the action.

---

### AutoModerationRuleCreatedEvent

`sealed class` : `IEquatable<AutoModerationRuleCreatedEvent>`

Gateway payload for AUTO_MODERATION_RULE_CREATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong GuildId { get; init; }` - The guild ID where the rule was created.
- `DiscordAutoModerationRule? Rule { get; init; }` - The rule as Discord sent it. The rule's name, ID, guild, creator, event and trigger types, enabled flag and exempt roles and channels are filled; its actions and trigger settings are not part of `DiscordAutoModerationRule`.
- `ulong RuleId { get; init; }` - The ID of the auto moderation rule.

---

### AutoModerationRuleUpdatedEvent

`sealed class` : `IEquatable<AutoModerationRuleUpdatedEvent>`

Gateway payload for AUTO_MODERATION_RULE_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong GuildId { get; init; }` - The guild ID where the rule was updated.
- `DiscordAutoModerationRule? Rule { get; init; }` - The rule after the change, as Discord sent it (see `Rule` for what is filled). Null when the payload could not be read as a rule.
- `ulong RuleId { get; init; }` - The ID of the auto moderation rule.

---

### AutoModerationRuleDeletedEvent

`sealed class` : `IEquatable<AutoModerationRuleDeletedEvent>`

Gateway payload for AUTO_MODERATION_RULE_DELETE dispatch. Guide: [Events](Events).

**Properties**

- `ulong GuildId { get; init; }` - The guild ID where the rule was deleted.
- `DiscordAutoModerationRule? Rule { get; init; }` - The rule that was deleted, as Discord sent it (see `Rule` for what is filled). Null when the payload could not be read as a rule.
- `ulong RuleId { get; init; }` - The ID of the auto moderation rule.

---

### AuditLogEvent

`sealed class` : `IEquatable<AuditLogEvent>`

Event payload for audit log entries. Fired when a new audit log entry is created (requires GUILD_MODERATION intent). Guide: [Audit Logs](Audit-Logs).

**Properties**

- `AuditLogAction Action { get; }` - Convenience property for the action type as an enum.
- `DiscordAuditLogEntry Entry { get; init; }` - The audit log entry that was created.
- `DiscordGuild Guild { get; init; }` - The guild where this audit log entry was created.
- `bool HasReason { get; }` - Returns true if this action has a reason provided.
- `DiscordUser? TargetUser { get; init; }` - The target user, if the action was performed on a user and available in cache.
- `DiscordUser? User { get; init; }` - The user who performed the action, if available in cache.

---

### GuildJoinRequestCreatedEvent

`sealed class` : `IEquatable<GuildJoinRequestCreatedEvent>`

Gateway payload for GUILD_JOIN_REQUEST_CREATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong GuildId { get; init; }` - The guild ID where the join request was created.
- `string Status { get; init; }` - The status of the join request.
- `ulong UserId { get; init; }` - The ID of the user who created the join request.

---

### GuildJoinRequestUpdatedEvent

`sealed class` : `IEquatable<GuildJoinRequestUpdatedEvent>`

Gateway payload for GUILD_JOIN_REQUEST_UPDATE dispatch. Guide: [Events](Events).

**Properties**

- `ulong GuildId { get; init; }` - The guild ID where the join request was updated.
- `string Status { get; init; }` - The updated status of the join request.
- `ulong UserId { get; init; }` - The ID of the user whose join request was updated.

---

### GuildJoinRequestDeletedEvent

`sealed class` : `IEquatable<GuildJoinRequestDeletedEvent>`

Gateway payload for GUILD_JOIN_REQUEST_DELETE dispatch. Guide: [Events](Events).

**Properties**

- `ulong GuildId { get; init; }` - The guild ID where the join request was deleted.
- `ulong UserId { get; init; }` - The ID of the user whose join request was deleted.

---

### GatewayRateLimitedEvent

`sealed class` : `IEquatable<GatewayRateLimitedEvent>`

Raised when Discord rejects a gateway request for being too frequent. The library sends its own member request again (the full member list it asks for when a guild arrives); a member request sent with SendRawAsync or by a hosted client is only reported here. Guide: [Events](Events).

**Properties**

- `ulong? GuildId { get; init; }` - The guild, for member requests.
- `int Opcode { get; init; }` - The gateway opcode that was limited. 8 is a member request.
- `TimeSpan RetryAfter { get; init; }` - How long Discord asked to wait before trying again, between zero and an hour. Zero when Discord's value is missing, negative or not a number; a longer value is cut to an hour.

---
