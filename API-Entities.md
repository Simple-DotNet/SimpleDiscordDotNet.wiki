# Entities: servers, channels, members and roles

The cached Discord objects for servers (guilds), channels, members, roles and users.

Part of the [API Reference](API-Reference). Guides: [Entities](Entities).

### DiscordGuild

`sealed class`

A Discord server (called a guild in the API), with its channels, roles, members and settings. Guide: [Entity Cache and Preload](Entity-Cache-and-Preload).

**Properties**

- `ulong? Afk_Channel_Id { get; }` - ID of AFK channel
- `int? Afk_Timeout { get; }` - AFK timeout in seconds
- `string? Banner { get; }` - Banner hash
- `IReadOnlyList<DiscordChannel> Channels { get; }` - Gets all channels in this guild from the cache of the bot that produced it (DiscordContext's for a guild the app built itself).
- `int? Default_Message_Notifications { get; }` - Default message notification level
- `string? Description { get; }` - Description of the guild
- `string? Discovery_Splash { get; }` - Discovery splash hash
- `DiscordEmoji[]? Emojis { get; }` - Custom guild emojis
- `int? Explicit_Content_Filter { get; }` - Explicit content filter level
- `string[]? Features { get; }` - Enabled guild features
- `string? Icon { get; }` - Icon hash
- `ulong Id { get; init; }`
- `bool IsCommunity { get; }` - Returns true if this is a Community guild.
- `bool IsPartnered { get; }` - Returns true if this guild is partnered.
- `bool IsVerified { get; }` - Returns true if this guild is verified.
- `int? Max_Members { get; }` - Maximum number of members for the guild
- `int? Max_Presences { get; }` - Maximum number of presences for the guild
- `int? Member_Count { get; }` - Total number of members in the guild
- `IReadOnlyList<DiscordMember> Members { get; }` - Gets all members in this guild from the cache of the bot that produced it (DiscordContext's for a guild the app built itself).
- `int? Mfa_Level { get; }` - Required MFA level for the guild
- `string Name { get; init; }`
- `int? Nsfw_Level { get; }` - NSFW level
- `ulong? Owner_Id { get; }` - ID of owner
- `string? Preferred_Locale { get; }` - Preferred locale of the guild
- `bool? Premium_Progress_Bar_Enabled { get; }` - Whether the guild has the boost progress bar enabled
- `int? Premium_Subscription_Count { get; }` - Number of boosts this guild has
- `int? Premium_Tier { get; }` - Premium tier (Server Boost level)
- `ulong? Public_Updates_Channel_Id { get; }` - Public updates channel ID
- `DiscordRole[]? Roles { get; }` - Roles in the guild
- `ulong? Rules_Channel_Id { get; }` - Rules channel ID
- `string? Splash { get; }` - Splash hash
- `int? System_Channel_Flags { get; }` - System channel flags
- `ulong? System_Channel_Id { get; }` - System channel ID
- `string? Vanity_Url_Code { get; }` - Vanity URL code
- `int? Verification_Level { get; }` - Verification level required for the guild

**Methods**

- `Task<BulkBanResult?> BulkBanAsync(IEnumerable<ulong> userIds, int? deleteMessageSeconds = default, CancellationToken ct = default, string? reason = default)` - Bans many users with as few requests as possible, in batches of 200. Requires the Ban Members and Manage Guild permissions.
- `Task<DiscordChannel?> CreateCategoryAsync(string name, CancellationToken ct = default)` - Creates a new category in this guild.
- `Task<DiscordChannel?> CreateChannelAsync(string name, ChannelType type, DiscordChannel? parent = default, ChannelPermissionOverwrite[]? permissionOverwrites = default, CancellationToken ct = default)` - Creates a new channel in this guild.
- `Task<IEnumerable<DiscordChannel>> GetActiveThreadsAsync(CancellationToken ct = default)` - Gets this guild's active threads.
- `string? GetBannerUrl(int size = 1024, string format = "png")` - Gets the guild's banner URL. Returns null if no banner.
- `string? GetIconUrl(int size = 256, string format = "png")` - Gets the guild's icon URL. Returns null if no icon.
- `string? GetSplashUrl(int size = 1024, string format = "png")` - Gets the guild's splash URL. Returns null if no splash.
- `bool HasFeature(string feature)` - Checks if the guild has a specific feature enabled. Example features: "COMMUNITY", "VERIFIED", "PARTNERED", "ANIMATED_ICON", "BANNER", etc.
- `Task<IEnumerable<DiscordMember>> SearchMembersAsync(string query, int limit = 100, CancellationToken ct = default)` - Finds members whose username or nickname starts with the query.
- `Task<IEnumerable<DiscordMessage>> SearchMessagesAsync(string content, int limit = 25, CancellationToken ct = default)` - Searches this guild's messages. Needs the Read Message History permission and the Message Content intent.

---

### DiscordChannel

`sealed class`

A channel of a server (text, voice, category, thread, forum) or a DM channel. Guide: [Command Options](Command-Options).

**Properties**

- `ulong[]? Applied_Tags { get; }` - The IDs of the tags applied to a forum post.
- `ForumTag[]? Available_Tags { get; }` - The tags available in a forum or media channel.
- `ChannelType ChannelType { get; }` - Gets the channel type as an enum
- `int? Flags { get; }` - Discord's channel flags as a bitfield.
- `DiscordGuild? Guild { get; }` - The guild this channel belongs to. Null for DM channels.
- `ulong? Guild_Id { get; }`
- `bool HasParent { get; }` - Returns true if this channel is in a category (has Parent_Id)
- `ulong Id { get; init; }`
- `bool IsCategory { get; }` - Returns true if this channel is a category (Type = 4)
- `bool IsForum { get; }` - Returns true for forum and media channels, where messages are posted as threads
- `bool IsObfuscated { get; }` - True when the bot can't view this channel, so Discord hid its details. Only the ID, type, position and parent are reliable, and the name is a placeholder.
- `bool IsTextChannel { get; }` - Returns true if this channel is a text channel (Type = 0)
- `bool IsThread { get; }` - Returns true if this channel is a thread (Types 10, 11, 12)
- `bool IsVoiceChannel { get; }` - Returns true if this channel is a voice channel (Type = 2)
- `string Name { get; init; }`
- `ulong? Owner_Id { get; }` - The user who created this thread. Null for other channels.
- `ulong? Parent_Id { get; }`
- `ChannelPermissionOverwrite[]? Permission_Overwrites { get; }`
- `int? Rate_Limit_Per_User { get; }` - Slow mode: seconds a member must wait between messages. 0 or null means off.
- `ThreadMetadata? Thread_Metadata { get; }` - Thread-specific details such as whether it's archived. Null for other channels.
- `int Type { get; init; }`

**Methods**

- `Task AddPermissionAsync(ulong targetId, PermissionFlags permission, bool isRole = true, CancellationToken ct = default)` - Adds a single permission for a specific role or member. This adds the permission to the allow list without affecting other permissions.
- `Task<BulkDeleteResult> BulkDeleteMessagesAsync(int count, CancellationToken ct = default)` - Bulk deletes the most recent messages in this channel (2-100). Messages older than 2 weeks can't be bulk deleted: they are left alone and listed in the result's TooOld.
- `Task<DiscordMessage?> CreateForumPostAsync(string title, MessageBuilder message, int? autoArchiveMinutes = default, CancellationToken ct = default)` - Creates a post in this forum or media channel. The returned message's ChannelId is the new post's thread.
- `Task<DiscordChannel?> CreateThreadAsync(string name, bool isPrivate = false, int? autoArchiveMinutes = default, CancellationToken ct = default)` - Creates a thread in this channel without a starting message.
- `Task DeleteAsync(CancellationToken ct = default)` - Deletes this channel.
- `Task DeletePermissionOverwriteAsync(ulong targetId, CancellationToken ct = default)` - Deletes all permission overwrites for a specific role or member. This resets the target to use default/inherited permissions.
- `Task DenyPermissionAsync(ulong targetId, PermissionFlags permission, bool isRole = true, CancellationToken ct = default)` - Denies a single permission for a specific role or member. This explicitly denies the permission, overriding any role-based allows.
- `Task<IEnumerable<DiscordChannel>> GetArchivedThreadsAsync(bool isPrivate = false, CancellationToken ct = default)` - Gets this channel's archived threads.
- `IEnumerable<ChannelPermissionOverwrite> GetMemberOverwrites()` - Gets all member permission overwrites
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(int limit, string? before = default, string? after = default, CancellationToken ct = default)` - Gets recent messages from this channel (up to 100).
- `ChannelPermissionOverwrite? GetOverwrite(ulong id)` - Gets the permission overwrite for a specific role or member ID, or null if not found
- `IEnumerable<ChannelPermissionOverwrite> GetRoleOverwrites()` - Gets all role permission overwrites
- `Task ModifyPermissionsAsync(ulong targetId, PermissionFlags? allow = default, PermissionFlags? deny = default, bool isRole = true, CancellationToken ct = default)` - Modifies channel permissions for a specific role or member. This sets explicit allow and deny permissions.
- `Task<DiscordChannel?> MoveAsync(string? parentId = default, int? position = default, CancellationToken ct = default)` - Moves this channel to a different category or changes its position.
- `Task RemovePermissionAsync(ulong targetId, PermissionFlags permission, bool isRole = true, CancellationToken ct = default)` - Removes a single permission for a specific role or member. This removes the permission from both allow and deny lists, returning it to the default/inherited state.
- `Task<DiscordMessage?> ReplyAsync(string messageId, string content, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a reply to a message in this channel.
- `Task<DiscordMessage?> SendMessageAsync(MessageBuilder builder, CancellationToken ct = default)` - Sends a message to this channel using a MessageBuilder.
- `Task<DiscordMessage?> SendMessageAsync(string content, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a message to this channel.
- `Task<DiscordChannel?> SetBitrateAsync(int bitrate, CancellationToken ct = default)` - Sets the bitrate for voice channels (in bits per second, min 8000).
- `Task<DiscordChannel?> SetNameAsync(string name, CancellationToken ct = default)` - Sets the channel name.
- `Task<DiscordChannel?> SetNsfwAsync(bool nsfw, CancellationToken ct = default)` - Sets the NSFW flag for this channel.
- `Task<DiscordChannel?> SetSlowmodeAsync(int rateLimitPerUser, CancellationToken ct = default)` - Sets the slowmode rate limit (seconds between messages, 0-21600).
- `Task<DiscordChannel?> SetTopicAsync(string topic, CancellationToken ct = default)` - Sets the channel topic (text channels only).
- `Task<DiscordChannel?> SetUserLimitAsync(int userLimit, CancellationToken ct = default)` - Sets the user limit for voice channels (0 = unlimited).

---

### DiscordMember

`sealed class`

A user as a member of one server: nickname, roles, join date and permissions. Guide: [Command Options](Command-Options).

**Properties**

- `string? Avatar { get; }` - Guild-specific avatar hash
- `string? Communication_Disabled_Until { get; }` - When the user's timeout will expire (ISO8601 timestamp). Null if not timed out.
- `bool? Deaf { get; }` - Whether the user is deafened in voice channels
- `string DisplayName { get; }` - Gets the member's display name (nickname if set, otherwise user's display name).
- `int? Flags { get; }` - Member flags (bit set)
- `DiscordGuild Guild { get; }` - The guild this member belongs to. Note: Populated after deserialization as Discord's member API doesn't include guild in JSON.
- `bool IsBot { get; }` - Returns true if this member's user is a bot account.
- `bool IsCurrentBot { get; }` - Returns true if this member is the bot that produced it (the same check as `IsCurrentBot` on its user: for a member the app built itself, the bot in DiscordContext.BotUser).
- `bool IsTimedOut { get; }` - Checks if the member is currently timed out.
- `string? Joined_At { get; }` - When the user joined the guild (ISO8601 timestamp)
- `bool? Mute { get; }` - Whether the user is muted in voice channels
- `string? Nick { get; }`
- `bool? Pending { get; }` - Whether the user has not yet passed the guild's Membership Screening requirements
- `ulong? Permissions { get; }` - Total permissions of the member in the channel (for interaction contexts)
- `string? Premium_Since { get; }` - When the user started boosting the guild (ISO8601 timestamp)
- `ulong[] Roles { get; }`
- `DiscordUser User { get; init; }`

**Methods**

- `Task AddChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Adds a channel permission for this member.
- `Task AddRoleAsync(ulong roleId, CancellationToken ct = default)` - Adds a role to this member.
- `Task BanAsync(int? deleteMessageDays = default, CancellationToken ct = default, string? reason = default)` - Bans this member from the guild.
- `Task DeleteChannelPermissionOverwriteAsync(DiscordChannel channel, CancellationToken ct = default)` - Deletes all channel permission overwrites for this member.
- `Task DenyChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Denies a channel permission for this member.
- `string? GetEffectiveAvatarUrl(int size = 256, string format = "png")` - Gets the effective avatar URL (guild avatar if available, otherwise user avatar).
- `string? GetGuildAvatarUrl(int size = 256, string format = "png")` - Gets the member's guild-specific avatar URL. Returns null if no guild avatar.
- `bool HasPermission(PermissionFlags permission)` - Checks if the member has a specific permission (for interaction contexts).
- `bool HasRole(ulong roleId)` - Checks if this member has a specific role.
- `Task KickAsync(CancellationToken ct = default, string? reason = default)` - Kicks this member from the guild.
- `Task ModifyChannelPermissionsAsync(DiscordChannel channel, PermissionFlags? allow = default, PermissionFlags? deny = default, CancellationToken ct = default)` - Modifies channel permissions for this member.
- `Task MuteAsync(CancellationToken ct = default)` - Mutes this member in voice channels.
- `Task RemoveChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Removes a channel permission for this member.
- `Task RemoveRoleAsync(ulong roleId, CancellationToken ct = default)` - Removes a role from this member.
- `Task RemoveTimeoutAsync(CancellationToken ct = default)` - Removes the timeout from this member.
- `Task TimeoutAsync(TimeSpan duration, CancellationToken ct = default)` - Times out this member for a duration.
- `Task UnmuteAsync(CancellationToken ct = default)` - Unmutes this member in voice channels.

---

### DiscordRole

`sealed class`

A role of a server: name, color, permissions and position. Guide: [Command Options](Command-Options).

**Properties**

- `int Color { get; }`
- `DiscordGuild Guild { get; }` - The guild this role belongs to. Note: Populated after deserialization as Discord's role API doesn't include guild in JSON.
- `ulong Id { get; init; }`
- `bool IsAdministrator { get; }` - Returns true if this role has Administrator permission (grants all permissions)
- `string Name { get; init; }`
- `ulong Permissions { get; }` - Manage custom per-guild command permissions at runtime.
- `int Position { get; }`

**Methods**

- `Task AddChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Adds a channel permission for this role.
- `Task DeleteChannelPermissionOverwriteAsync(DiscordChannel channel, CancellationToken ct = default)` - Deletes all channel permission overwrites for this role.
- `Task DenyChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Denies a channel permission for this role.
- `bool HasPermission(PermissionFlags permission)` - Checks if this role has a specific permission
- `Task ModifyChannelPermissionsAsync(DiscordChannel channel, PermissionFlags? allow = default, PermissionFlags? deny = default, CancellationToken ct = default)` - Modifies channel permissions for this role.
- `Task RemoveChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Removes a channel permission for this role.

---

### DiscordUser

`sealed class`

A Discord user or bot account: ID, username and avatar. Guide: [Command Options](Command-Options).

**Properties**

- `int? Accent_Color { get; }` - User's banner color (as integer)
- `string? Avatar { get; }` - User's avatar hash
- `string? Banner { get; }` - User's banner hash
- `bool? Bot { get; }` - Whether the user is a bot
- `DateTimeOffset CreatedAt { get; }` - When this account was created, read from the timestamp inside its ID.
- `ushort Discriminator { get; }` - User's 4-digit discriminator (deprecated by Discord, may be 0 for new usernames)
- `string DisplayName { get; }` - Gets the display name to show for this user (global_name if available, otherwise username).
- `string FullUsername { get; }` - Gets the full username with discriminator if available (e.g., "Username#1234" or just "Username").
- `string? Global_Name { get; }` - User's display name (new username system)
- `DiscordGuild[] Guilds { get; }` - All guilds the bot shares with this user. Useful for checking mutual servers. Updated when members are cached.
- `ulong Id { get; init; }`
- `bool IsBot { get; }` - Returns true if this user is a bot account.
- `bool IsCurrentBot { get; }` - Returns true if this user is the bot that produced it (for a user the app built itself, the bot in DiscordContext.BotUser).
- `int? Public_Flags { get; }` - User's public flags
- `bool? System { get; }` - Whether the user is an Official Discord System user
- `string Username { get; init; }`

**Methods**

- `string? GetAvatarUrl(int size = 256, string format = "png")` - Gets the user's avatar URL. Returns null if no custom avatar.
- `string GetDefaultAvatarUrl()` - Gets the default avatar URL (for users without custom avatars).
- `Task<DiscordMessage?> SendDMAsync(string content, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a direct message to this user by creating a DM channel and sending a message, through the bot that produced this user (DiscordContext.Operations for a user the app built itself).

---

### ChannelType

`enum`

Discord channel types. Guide: [Channels](Entity-Channels).

Values: `GuildText`, `DM`, `GuildVoice`, `GroupDM`, `GuildCategory`, `GuildAnnouncement`, `AnnouncementThread`, `PublicThread`, `PrivateThread`, `GuildStageVoice`, `GuildDirectory`, `GuildForum`, `GuildMedia`.

---

### ChannelPermissionOverwrite

`sealed class` : `IEquatable<ChannelPermissionOverwrite>`

One permission overwrite of a channel: a role or a member, with the permission bits allowed and denied. Guide: [Entities](Entities).

**Properties**

- `ulong Allow { get; init; }` - Permission bitset for allowed permissions
- `ulong Deny { get; init; }` - Permission bitset for denied permissions
- `ulong Id { get; init; }`
- `bool IsMember { get; }` - Returns true if this overwriting is for a member (Type = 1)
- `bool IsRole { get; }` - Returns true if this overwriting is for a role (Type = 0)
- `int Type { get; init; }` - 0 = role, 1 = member

**Methods**

- `bool HasAllow(PermissionFlags permission)` - Checks if a specific permission is explicitly allowed
- `bool HasDeny(PermissionFlags permission)` - Checks if a specific permission is explicitly denied

---

### ChannelPosition

`sealed class` : `IEquatable<ChannelPosition>`

One channel's new place, for ModifyChannelPositionsAsync. Leave a value null to keep it. Guide: [Entities](Entities).

**Constructors**

- `ChannelPosition(ulong ChannelId, int? Position = default, bool? LockPermissions = default, ulong? ParentId = default)`

**Fields and constants**

- `const ulong NoCategory = 0` - A `ParentId` that takes the channel out of its category (Discord's parent_id null).

**Properties**

- `ulong ChannelId { get; init; }` - The channel to move.
- `bool? LockPermissions { get; init; }` - True to copy the permissions of the category it moves into.
- `ulong? ParentId { get; init; }` - The category to move it into, or `NoCategory` (0) to take it out of its category.
- `int? Position { get; init; }` - Its new position, sorted from 0 within its category.

---

### RolePosition

`sealed class` : `IEquatable<RolePosition>`

One role's new position, for ModifyRolePositionsAsync. Higher positions are shown above lower ones. Guide: [Entities](Entities).

**Constructors**

- `RolePosition(ulong RoleId, int Position)`

**Properties**

- `int Position { get; init; }` - Its new position.
- `ulong RoleId { get; init; }` - The role to move.

---

### ThreadMetadata

`sealed class` : `IEquatable<ThreadMetadata>`

Thread-specific details of a thread channel. Guide: [Entities](Entities).

**Properties**

- `DateTimeOffset? Archive_Timestamp { get; init; }`
- `bool Archived { get; init; }`
- `int Auto_Archive_Duration { get; init; }`
- `bool? Invitable { get; init; }`
- `bool Locked { get; init; }`

---

### ForumTag

`sealed class` : `IEquatable<ForumTag>`

A tag that can be applied to posts in a forum or media channel. Guide: [Entities](Entities).

**Properties**

- `ulong? Emoji_Id { get; init; }`
- `string? Emoji_Name { get; init; }`
- `ulong Id { get; init; }`
- `bool Moderated { get; init; }` - True if only members with Manage Threads can apply this tag.
- `string Name { get; init; }`

---
