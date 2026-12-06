# Polls and permission helpers

Builders for polls and for channel permission overwrites, and the permission flags and helpers.

Part of the [API Reference](API-Reference). Guides: [Permissions](Permissions), [Feature Examples](Feature-Examples).

### PollBuilder

`sealed class`

Builds a poll for a message. Guide: [Messages](Entity-Messages).

**Constructors**

- `PollBuilder(string question)`

**Methods**

- `PollBuilder AddAnswer(string text, string? emoji = default)` - Adds an answer, optionally with a standard emoji such as "🍕".
- `PollBuilder AllowMultipleAnswers(bool allow = true)` - Lets people pick more than one answer.
- `PollBuilder WithDuration(int hours)` - Sets how many hours the poll stays open, up to 32 days. Discord defaults to 24 hours.

---

### PollRequest

`sealed class`

The poll to create with a message. `PollBuilder` builds it. Guide: [Permissions](Permissions).

**Properties**

- `bool? allow_multiselect { get; init; }`
- `PollAnswerRequest[] answers { get; init; }`
- `int? duration { get; init; }`
- `PollMediaRequest question { get; init; }`

---

### PollAnswerRequest

`sealed class`

One answer when creating a poll. `PollBuilder` fills these in. Guide: [Permissions](Permissions).

**Properties**

- `PollMediaRequest poll_media { get; init; }`

---

### PollMediaRequest

`sealed class`

The text and optional emoji of a poll question or answer. `PollBuilder` fills these in. Guide: [Permissions](Permissions).

**Properties**

- `EmojiReference? emoji { get; init; }`
- `string? text { get; init; }`

---

### PermissionBuilder

`sealed class`

Builder for creating Discord permission overwrite objects for channel management. Guide: [Permissions](Permissions).

**Methods**

- `PermissionBuilder Allow(PermissionFlags permissions)` - Allows specific permissions.
- `object Build()` - Builds the permission overwrite object for Discord API.
- `PermissionBuilder Clear(PermissionFlags permissions)` - Clears specific permissions (neutral).
- `PermissionBuilder Deny(PermissionFlags permissions)` - Denies specific permissions.
- `static PermissionBuilder DenyAllRole(string roleId)` - Quick builder to deny all channel access.
- `static PermissionBuilder DenyAllRole(ulong roleId)` - Quick builder to deny all channel access.
- `static PermissionBuilder ForMember(string memberId)` - Creates a permission builder for a member.
- `static PermissionBuilder ForMember(ulong memberId)` - Creates a permission builder for a member.
- `static PermissionBuilder ForRole(string roleId)` - Creates a permission builder for a role.
- `static PermissionBuilder ForRole(ulong roleId)` - Creates a permission builder for a role.
- `ulong GetAllowBits()` - Gets the allow permissions as ulong.
- `ulong GetDenyBits()` - Gets the deny permissions as ulong.
- `string GetId()` - Gets the target ID (role or member).
- `int GetPermissionType()` - Gets the type (0 = role, 1 = member).
- `static PermissionBuilder ModeratorRole(string roleId)` - Quick builder for common "moderator" channel permissions.
- `static PermissionBuilder ModeratorRole(ulong roleId)` - Quick builder for common "moderator" channel permissions.
- `static PermissionBuilder ReadOnlyRole(string roleId)` - Quick builder for common "read-only" channel permissions.
- `static PermissionBuilder ReadOnlyRole(ulong roleId)` - Quick builder for common "read-only" channel permissions.

---

### PermissionFlags

`enum`

Discord permission bit flags. Use as a bitfield (ulong). Reference: https://discord.com/developers/docs/topics/permissions. Guide: [Channel Permission Overwrites](Channel-Permission-Overwrites).

Values: `CreateInstantInvite`, `KickMembers`, `BanMembers`, `Administrator`, `ManageChannels`, `ManageGuild`, `AddReactions`, `ViewAuditLog`, `PrioritySpeaker`, `Stream`, `ViewChannel`, `SendMessages`, `SendTTSMessages`, `ManageMessages`, `EmbedLinks`, `AttachFiles`, `ReadMessageHistory`, `MentionEveryone`, `UseExternalEmojis`, `ViewGuildInsights`, `Connect`, `Speak`, `MuteMembers`, `DeafenMembers`, `MoveMembers`, `UseVAD`, `ChangeNickname`, `ManageNicknames`, `ManageRoles`, `ManageWebhooks`, `ManageEmojisAndStickers`, `UseApplicationCommands`, `RequestToSpeak`, `ManageEvents`, `ManageThreads`, `CreatePublicThreads`, `CreatePrivateThreads`, `UseExternalStickers`, `SendMessagesInThreads`, `UseEmbeddedActivities`, `ModerateMembers`, `ViewCreatorMonetizationAnalytics`, `UseSoundboard`, `CreateGuildExpressions`, `CreateEvents`, `UseExternalSounds`, `SendVoiceMessages`, `SetVoiceChannelStatus`, `SendPolls`, `UseExternalApps`, `PinMessages`, `BypassSlowmode`.

---

### PermissionExtensions

`static class`

Extension methods for working with Discord permissions. Makes it easier for beginners to check permissions. Guide: [Permissions](Permissions).

**Extension members** (call them on the object, for example `role.IsAdmin()`)

- `DiscordRole.HasPermission(PermissionFlags permission)` - Checks if a role has a specific permission.
- `DiscordRole.IsAdmin()` - Checks if a role has the Administrator permission.
- `DiscordRole.CanManageMessages()` - Checks if a role can manage messages.
- `DiscordRole.CanKickMembers()` - Checks if a role can kick members.
- `DiscordRole.CanBanMembers()` - Checks if a role can ban members.
- `DiscordMember.GetPermissions()` - Gets the permission bits for a member from their interaction permissions (0 when there are none).
- `DiscordMember.HasPermission(PermissionFlags permission)` - Checks if a member has a specific permission, from the interaction context.
- `DiscordMember.IsAdmin()` - Checks if a member is an administrator.

---
