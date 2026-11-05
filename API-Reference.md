# API Reference

Every public type in SimpleDiscordDotNet 1.11.0 and its members. For walkthroughs and samples, start with [Getting Started](Getting-Started), [Commands](Commands), [Components](Components) and [Events](Events).

## Namespaces

- [`SimpleDiscordNet`](#simplediscordnet)
- [`SimpleDiscordNet.Core`](#simplediscordnetcore)
- [`SimpleDiscordNet.Commands`](#simplediscordnetcommands)
- [`SimpleDiscordNet.Context`](#simplediscordnetcontext)
- [`SimpleDiscordNet.Entities`](#simplediscordnetentities)
- [`SimpleDiscordNet.Primitives`](#simplediscordnetprimitives)
- [`SimpleDiscordNet.Events`](#simplediscordnetevents)
- [`SimpleDiscordNet.Models`](#simplediscordnetmodels)
- [`SimpleDiscordNet.Extensions`](#simplediscordnetextensions)
- [`SimpleDiscordNet.Rest`](#simplediscordnetrest)
- [`SimpleDiscordNet.Gateway`](#simplediscordnetgateway)
- [`SimpleDiscordNet.Collections`](#simplediscordnetcollections)
- [`SimpleDiscordNet.Logging`](#simplediscordnetlogging)
- [`SimpleDiscordNet.Sharding`](#simplediscordnetsharding)
- [`SimpleDiscordNet.Models.Requests`](#simplediscordnetmodelsrequests)

---

## SimpleDiscordNet

### DiscordBot.Builder

`class`

**Methods**

- `DiscordBot Build()` - Builds a configured DiscordBot instance.
- `DiscordBot.Builder WithAutoLoadFullGuildData(bool enabled = true)` - Controls whether the bot automatically loads complete guild data after GUILD_CREATE. When enabled (default), fires GuildReady event when guild is fully loaded with all members, channels, roles, etc.
- `DiscordBot.Builder WithDevelopmentGuild(string guildId)` - Adds a single development guild id for immediate slash command synchronization.
- `DiscordBot.Builder WithDevelopmentGuilds(IEnumerable<string> guildIds)` - Adds multiple development guild ids for immediate slash command synchronization.
- `DiscordBot.Builder WithDevelopmentMode(bool enabled = true)` - Enables or disables development mode. When enabled, all registered slash commands are synchronized immediately to the configured development guilds on Start.
- `DiscordBot.Builder WithDistributedCoordinator(string listenUrl, bool isOriginalCoordinator = true)` - Configures distributed sharding as a coordinator.
- `DiscordBot.Builder WithDistributedWorker(string coordinatorUrl, string listenUrl, string? workerId = null)` - Configures distributed sharding as a worker node.
- `DiscordBot.Builder WithGatewayDebug()` - Enables logging of outgoing gateway payloads at Debug level. Identify and Resume payloads are hidden because they carry the bot token. Default is false. Useful for diagnosing Discord 4002 or other gateway issues.
- `DiscordBot.Builder WithIntents(DiscordIntents intents)` - Sets the Discord gateway intents for the bot.
- `DiscordBot.Builder WithJsonOptions(JsonSerializerOptions options)` - Sets JSON serialization options used for REST and gateway payloads.
- `DiscordBot.Builder WithLogger(NativeLogger logger)` - Sets the logger instance used by the bot.
- `DiscordBot.Builder WithPreloadOnStart(bool guilds = true, bool channels = true, bool members = false)` - Preload caches on Start using REST. Members require the GuildMembers intent and can be heavy.
- `DiscordBot.Builder WithServices(IServiceProvider services)` - Lets handler classes receive services through their constructors. The bot itself is always available as DiscordBot or IDiscordBot, without this.
- `DiscordBot.Builder WithSharding(int shardId, int totalShards)` - Configures single-process sharding with explicit shard ID and total.
- `DiscordBot.Builder WithSynchronizationContext(SynchronizationContext? synchronizationContext)` - Sets the synchronization context for marshaling observable collection change notifications to a specific thread (typically the UI thread). This is essential for UI frameworks like WPF, MAUI, and Avalonia that require collection changes to occur on the UI thread.
- `DiscordBot.Builder WithTimeProvider(TimeProvider provider)` - Sets the time provider used for timing and rate limiting operations.
- `DiscordBot.Builder WithToken(string token)` - Sets the bot token used for authentication.

### DiscordBot

`class`

Entry point for creating and running a Discord bot. Use Builder to configure.

**Properties**

- `DiscordUser? BotUser` - The bot's own user object. Available after connection. Use this to identify if a message/event was triggered by the bot itself.
- `ICommandPermissions Permissions` - Manage custom per-guild command permissions at runtime. Allows registering permission checks that are evaluated before command execution.
- `IRateLimitMonitor RateLimitMonitor` - Current rate limit state and totals, for monitoring and dashboards.

**Methods**

- `Task AddReactionAsync(string channelId, string messageId, string emoji, CancellationToken ct = default)` - Adds a reaction to a message. Example (Unicode emoji): await bot.AddReactionAsync(channelId, messageId, "👍"); Example (custom emoji): await bot.AddReactionAsync(channelId, messageId, "custom_emoji:123456789");
- `Task AddReactionAsync(ulong channelId, ulong messageId, string emoji, CancellationToken ct = default)` - Adds a reaction to a message.
- `Task AddReactionAsync(string channelId, string messageId, DiscordEmoji emoji, CancellationToken ct = default)` - Adds a reaction to a message using an Emoji object.
- `Task AddReactionAsync(ulong channelId, ulong messageId, DiscordEmoji emoji, CancellationToken ct = default)` - Adds a reaction to a message using an Emoji object.
- `Task AddRoleToMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)` - Adds a role to a guild member. Requires MANAGE_ROLES permission.
- `Task AddRoleToMemberAsync(ulong guildId, ulong userId, ulong roleId, CancellationToken ct = default)` - Adds a role to a guild member. Requires MANAGE_ROLES permission.
- `Task AddThreadMemberAsync(string threadId, string userId, CancellationToken ct = default)` - Adds a member to a thread. Requires MANAGE_THREADS permission.
- `Task BanMemberAsync(string guildId, string userId, int? deleteMessageDays = null, CancellationToken ct = default, string? reason = null)` - Bans a member from the guild. Requires BAN_MEMBERS permission.
- `Task<BulkBanResult?> BulkBanAsync(string guildId, IEnumerable<ulong> userIds, int? deleteMessageSeconds = null, CancellationToken ct = default, string? reason = null)` - Bans up to 200 users at once. Requires the Ban Members and Manage Guild permissions.
- `Task<BulkBanResult?> BulkBanAsync(ulong guildId, IEnumerable<ulong> userIds, int? deleteMessageSeconds = null, CancellationToken ct = default, string? reason = null)`
- `Task BulkDeleteMessagesAsync(string channelId, string[] messageIds, CancellationToken ct = default)` - Bulk deletes multiple messages (2-100 messages, must be less than 14 days old).
- `Task<DiscordEmoji?> CreateApplicationEmojiAsync(string name, string imageBase64, CancellationToken ct = default)` - Creates an emoji owned by your application.
- `Task<DiscordAutoModerationRule?> CreateAutoModerationRuleAsync(string guildId, object rulePayload, CancellationToken ct = default)` - Creates an auto moderation rule.
- `Task<DiscordChannel?> CreateCategoryAsync(string guildId, string name, CancellationToken ct = default)` - Creates a new category channel in a guild.
- `Task<DiscordChannel?> CreateChannelAsync(string guildId, string name, ChannelType type, string? parentId = null, ChannelPermissionOverwrite[]? permissionOverwrites = null, CancellationToken ct = default)` - Creates a new channel in a guild.
- `Task<DiscordChannel?> CreateChannelAsync(ulong guildId, string name, ChannelType type, ulong? parentId = null, ChannelPermissionOverwrite[]? permissionOverwrites = null, CancellationToken ct = default)` - Creates a new channel in a guild.
- `Task<DiscordEmoji?> CreateEmojiAsync(string guildId, string name, string imageBase64, string[]? roles = null, CancellationToken ct = default)` - Creates a new emoji in a guild.
- `Task<DiscordMessage?> CreateForumPostAsync(string channelId, string title, MessageBuilder message, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Creates a post in a forum or media channel. The returned message's ChannelId is the new post's thread. To apply tags, use MessageBuilder.WithAppliedTags.
- `Task<DiscordMessage?> CreateForumPostAsync(ulong channelId, string title, MessageBuilder message, int? autoArchiveMinutes = null, CancellationToken ct = default)`
- `Task<DiscordInvite?> CreateInviteAsync(string channelId, int? maxAge = null, int? maxUses = null, bool? temporary = null, bool? unique = null, CancellationToken ct = default)` - Creates an invite for a channel.
- `Task<DiscordRole?> CreateRoleAsync(string guildId, string? name = null, ulong? permissions = null, int? color = null, bool? hoist = null, bool? mentionable = null, CancellationToken ct = default)` - Creates a new role in a guild.
- `Task<DiscordRole?> CreateRoleAsync(ulong guildId, string? name = null, ulong? permissions = null, int? color = null, bool? hoist = null, bool? mentionable = null, CancellationToken ct = default)` - Creates a new role in a guild.
- `Task<DiscordScheduledEvent?> CreateScheduledEventAsync(string guildId, object eventPayload, CancellationToken ct = default)` - Creates a guild scheduled event.
- `Task<DiscordStageInstance?> CreateStageInstanceAsync(string channelId, string topic, int? privacyLevel = null, CancellationToken ct = default)` - Creates a stage instance.
- `Task<DiscordSticker?> CreateStickerAsync(string guildId, string name, string description, string tags, string fileData, CancellationToken ct = default)` - Creates a sticker in a guild.
- `Task<DiscordChannel?> CreateTextChannelAsync(string guildId, string name, string? parentId = null, CancellationToken ct = default)` - Creates a new text channel in a guild.
- `Task<DiscordChannel?> CreateThreadAsync(string channelId, string name, bool isPrivate = false, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Creates a thread in a channel without a starting message.
- `Task<DiscordChannel?> CreateThreadAsync(ulong channelId, string name, bool isPrivate = false, int? autoArchiveMinutes = null, CancellationToken ct = default)`
- `Task<DiscordChannel?> CreateThreadFromMessageAsync(string channelId, string messageId, string name, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Starts a thread from an existing message.
- `Task<DiscordChannel?> CreateThreadFromMessageAsync(ulong channelId, ulong messageId, string name, int? autoArchiveMinutes = null, CancellationToken ct = default)`
- `Task<DiscordChannel?> CreateVoiceChannelAsync(string guildId, string name, string? parentId = null, CancellationToken ct = default)` - Creates a new voice channel in a guild.
- `Task<DiscordChannel?> CreateWebhookAsync(string channelId, string name, string? avatarUrl = null, CancellationToken ct = default)` - Creates a webhook in a channel.
- `Task<DiscordMember?> DeafenMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Deafens a guild member in voice channels (prevents them from hearing audio).
- `Task<DiscordMember?> DeafenMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Deafens a guild member in voice channels (prevents them from hearing audio).
- `Task DeleteApplicationEmojiAsync(string emojiId, CancellationToken ct = default)` - Deletes an emoji owned by your application.
- `Task DeleteAutoModerationRuleAsync(string guildId, string ruleId, CancellationToken ct = default)` - Deletes an auto moderation rule.
- `Task DeleteChannelAsync(string channelId, CancellationToken ct = default)` - Deletes a channel.
- `Task DeleteChannelAsync(ulong channelId, CancellationToken ct = default)` - Deletes a channel.
- `Task DeleteChannelPermissionAsync(string channelId, string overwriteId, CancellationToken ct = default)` - Deletes a channel permission overwrite.
- `Task DeleteEmojiAsync(string guildId, string emojiId, CancellationToken ct = default)` - Deletes a guild emoji.
- `Task DeleteMessageAsync(string channelId, string messageId, CancellationToken ct = default)` - Deletes a message. Requires appropriate permissions.
- `Task DeleteMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Deletes a message from a channel.
- `Task DeleteRoleAsync(string guildId, string roleId, CancellationToken ct = default)` - Deletes a role from a guild.
- `Task DeleteRoleAsync(ulong guildId, ulong roleId, CancellationToken ct = default)` - Deletes a role from a guild.
- `Task DeleteScheduledEventAsync(string guildId, string eventId, CancellationToken ct = default)` - Deletes a guild scheduled event.
- `Task DeleteStageInstanceAsync(string channelId, CancellationToken ct = default)` - Deletes a stage instance.
- `Task DeleteStickerAsync(string guildId, string stickerId, CancellationToken ct = default)` - Deletes a guild sticker.
- `Task DeleteWebhookAsync(string webhookId, CancellationToken ct = default)` - Deletes a webhook.
- `Task<DiscordMember?> DisconnectMemberFromVoiceAsync(string guildId, string userId, CancellationToken ct = default)` - Disconnects a guild member from voice channels by moving them to null channel.
- `Task<DiscordMember?> DisconnectMemberFromVoiceAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Disconnects a guild member from voice channels by moving them to null channel.
- `void Dispose()` - Disposes of managed resources. Prefer DisposeAsync when possible.
- `ValueTask DisposeAsync()` - Disposes managed resources asynchronously.
- `Task<DiscordMessage?> EditMessageAsync(ulong channelId, ulong messageId, MessageBuilder builder, CancellationToken ct = default)` - Edits a message using a MessageBuilder. Supports file attachments, embeds, and components. Only works on messages sent by the bot.
- `Task<DiscordMessage?> EditMessageAsync(string channelId, string messageId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Edits a message. Only works on messages sent by the bot.
- `Task<DiscordMessage?> EditMessageAsync(ulong channelId, ulong messageId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Edits a message. Only works on messages sent by the bot.
- `Task<DiscordMessage?> EndPollAsync(string channelId, string messageId, CancellationToken ct = default)` - Ends a poll early and returns the updated message.
- `Task<DiscordMessage?> EndPollAsync(ulong channelId, ulong messageId, CancellationToken ct = default)`
- `Task<DiscordMessage?> ForwardMessageAsync(string toChannelId, string fromChannelId, string messageId, CancellationToken ct = default)` - Forwards a message to another channel. The bot must be able to read the message.
- `Task<DiscordMessage?> ForwardMessageAsync(ulong toChannelId, ulong fromChannelId, ulong messageId, CancellationToken ct = default)`
- `static DiscordBot FromOptions(DiscordBotOptions options)` - Factory method for DI scenarios to create a bot instance from DiscordBotOptions. No external DI packages are required; you can register this factory with your container of choice.
- `Task<IEnumerable<DiscordChannel>> GetActiveThreadsAsync(string guildId, CancellationToken ct = default)` - Gets a guild's active threads.
- `Task<IEnumerable<DiscordChannel>> GetActiveThreadsAsync(ulong guildId, CancellationToken ct = default)`
- `Task<IEnumerable<DiscordEmoji>> GetApplicationEmojisAsync(CancellationToken ct = default)` - Gets the emojis owned by your application, which work in every guild the bot is in.
- `Task<ApplicationInfo?> GetApplicationInfoAsync(CancellationToken ct = default)` - Gets information about the bot's application.
- `Task<IEnumerable<DiscordChannel>> GetArchivedThreadsAsync(string channelId, bool isPrivate = false, CancellationToken ct = default)` - Gets a channel's archived threads.
- `Task<IEnumerable<DiscordChannel>> GetArchivedThreadsAsync(ulong channelId, bool isPrivate = false, CancellationToken ct = default)`
- `Task<DiscordAuditLog?> GetAuditLogAsync(string guildId, ulong? userId = null, int? actionType = null, ulong? before = null, ulong? after = null, int limit = 50, CancellationToken ct = default)` - Gets the audit log for a guild. Requires VIEW_AUDIT_LOG permission.
- `Task<DiscordAuditLog?> GetAuditLogAsync(ulong guildId, ulong? userId = null, int? actionType = null, ulong? before = null, ulong? after = null, int limit = 50, CancellationToken ct = default)` - Gets the audit log for a guild. Requires VIEW_AUDIT_LOG permission.
- `Task<IEnumerable<DiscordAutoModerationRule>> GetAutoModerationRulesAsync(string guildId, CancellationToken ct = default)` - Gets all auto moderation rules for a guild.
- `Task<DiscordChannel?> GetChannelAsync(string channelId, CancellationToken ct = default, bool useCache = true)` - Gets a channel by ID.
- `Task<DiscordChannel?> GetChannelAsync(ulong channelId, CancellationToken ct = default, bool useCache = true)` - Gets a channel by ID.
- `Task<IEnumerable<DiscordInvite>> GetChannelInvitesAsync(string channelId, CancellationToken ct = default)` - Gets all invites for a channel.
- `Task<IEnumerable<DiscordWebhook>> GetChannelWebhooksAsync(string channelId, CancellationToken ct = default)` - Gets all webhooks for a channel.
- `Task<DiscordRole?> GetEveryoneRoleAsync(string guildId, CancellationToken ct = default)` - Gets the @everyone role for a guild.
- `Task<DiscordGuild?> GetGuildAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Gets a guild by id.
- `Task<DiscordGuild?> GetGuildAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)` - Gets a guild by id.
- `Task<DiscordBan?> GetGuildBanAsync(string guildId, string userId, CancellationToken ct = default)` - Gets a specific ban by user ID. Requires BAN_MEMBERS permission.
- `Task<DiscordBan?> GetGuildBanAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Gets a specific ban by user ID. Requires BAN_MEMBERS permission.
- `Task<IEnumerable<DiscordBan>> GetGuildBansAsync(string guildId, CancellationToken ct = default)` - Gets a list of banned users in the guild. Requires BAN_MEMBERS permission.
- `Task<IEnumerable<DiscordBan>> GetGuildBansAsync(ulong guildId, CancellationToken ct = default)` - Gets a list of banned users in the guild. Requires BAN_MEMBERS permission.
- `Task<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Gets channels of a guild.
- `Task<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)` - Gets channels of a guild.
- `Task<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(DiscordGuild guild, CancellationToken ct = default, bool useCache = true)` - Gets channels of a guild.
- `Task<IEnumerable<DiscordInvite>> GetGuildInvitesAsync(string guildId, CancellationToken ct = default)` - Gets all invites for a guild.
- `Task<DiscordMember?> GetGuildMemberAsync(string guildId, string userId, CancellationToken ct = default, bool useCache = true)` - Gets a guild member by ID.
- `Task<DiscordMember?> GetGuildMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default, bool useCache = true)` - Gets a guild member by ID.
- `Task<IEnumerable<DiscordRole>> GetGuildRolesAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Gets roles of a guild.
- `Task<IEnumerable<DiscordRole>> GetGuildRolesAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)` - Gets roles of a guild.
- `Task<IEnumerable<DiscordRole>> GetGuildRolesAsync(DiscordGuild guild, CancellationToken ct = default, bool useCache = true)` - Gets roles of a guild.
- `Task<IEnumerable<DiscordSticker>> GetGuildStickersAsync(string guildId, CancellationToken ct = default)` - Gets all stickers for a guild.
- `Task<IEnumerable<DiscordWebhook>> GetGuildWebhooksAsync(string guildId, CancellationToken ct = default)` - Gets all webhooks for a guild.
- `Task<DiscordMember?> GetMemberAsync(string guildId, string userId, CancellationToken ct = default, bool useCache = true)` - Gets a member from a guild by user ID.
- `Task<DiscordMessage?> GetMessageAsync(string channelId, string messageId, CancellationToken ct = default)` - Gets a specific message from a channel.
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(string channelId, int limit = 50, string? before = null, string? after = null, CancellationToken ct = default)` - Gets recent messages from a channel (up to 100).
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(ulong channelId, int limit = 50, ulong? before = null, ulong? after = null, CancellationToken ct = default)` - Gets recent messages from a channel (up to 100).
- `Task<IEnumerable<DiscordMessage>> GetPinnedMessagesAsync(string channelId, CancellationToken ct = default)` - Gets all pinned messages in a channel.
- `Task<IEnumerable<DiscordUser>> GetPollVotersAsync(string channelId, string messageId, int answerId, CancellationToken ct = default)` - Gets everyone who voted for a poll answer.
- `Task<IEnumerable<DiscordUser>> GetPollVotersAsync(ulong channelId, ulong messageId, int answerId, CancellationToken ct = default)`
- `Task<int?> GetPruneCountAsync(string guildId, int days = 7, string[]? includeRoles = null, CancellationToken ct = default)` - Gets the number of members that would be pruned.
- `Task<IEnumerable<DiscordUser>> GetReactionsAsync(string channelId, string messageId, string emoji, int limit = 25, CancellationToken ct = default)` - Gets users who reacted with a specific emoji (up to 100).
- `Task<IEnumerable<DiscordUser>> GetReactionsAsync(ulong channelId, ulong messageId, string emoji, int limit = 25, CancellationToken ct = default)` - Gets users who reacted with a specific emoji (up to 100).
- `Task<DiscordUser?> GetUserAsync(string userId, CancellationToken ct = default, bool useCache = true)` - Gets a user by ID.
- `Task<DiscordUser?> GetUserAsync(ulong userId, CancellationToken ct = default, bool useCache = true)` - Gets a user by ID.
- `Task JoinThreadAsync(string threadId, CancellationToken ct = default)` - Joins a thread channel.
- `Task KickMemberAsync(string guildId, string userId, CancellationToken ct = default, string? reason = null)` - Kicks a member from the guild. Requires KICK_MEMBERS permission.
- `Task LeaveGuildAsync(string guildId, CancellationToken ct = default)` - Makes the bot leave a guild.
- `Task LeaveGuildAsync(ulong guildId, CancellationToken ct = default)` - Makes the bot leave a guild.
- `Task LeaveThreadAsync(string threadId, CancellationToken ct = default)` - Leaves a thread channel.
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(string guildId, int limit = 1000, string? after = null, CancellationToken ct = default)` - Lists members of a guild with pagination support.
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(ulong guildId, int limit = 1000, string? after = null, CancellationToken ct = default)`
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(DiscordGuild guild, int limit = 1000, string? after = null, CancellationToken ct = default)`
- `Task<bool> MemberHasRoleAsync(string guildId, string userId, string roleId, CancellationToken ct = default)` - Checks if a member has a specific role.
- `Task<DiscordEmoji?> ModifyApplicationEmojiAsync(string emojiId, string name, CancellationToken ct = default)` - Renames an emoji owned by your application.
- `Task<DiscordAutoModerationRule?> ModifyAutoModerationRuleAsync(string guildId, string ruleId, object rulePayload, CancellationToken ct = default)` - Modifies an auto moderation rule.
- `Task<DiscordChannel?> ModifyChannelAsync(string channelId, string? name = null, int? type = null, string? parentId = null, int? position = null, string? topic = null, bool? nsfw = null, int? bitrate = null, int? userLimit = null, int? rateLimitPerUser = null, CancellationToken ct = default)` - Modifies a channel.
- `Task<DiscordChannel?> ModifyChannelAsync(ulong channelId, string? name = null, int? type = null, ulong? parentId = null, int? position = null, string? topic = null, bool? nsfw = null, int? bitrate = null, int? userLimit = null, int? rateLimitPerUser = null, CancellationToken ct = default)` - Modifies a channel.
- `Task<DiscordUser?> ModifyCurrentUserAsync(string? username = null, string? avatarBase64 = null, CancellationToken ct = default)` - Modifies the bot's own username and/or avatar.
- `Task<DiscordEmoji?> ModifyEmojiAsync(string guildId, string emojiId, string? name = null, string[]? roles = null, CancellationToken ct = default)` - Modifies a guild emoji.
- `Task<DiscordGuild?> ModifyGuildAsync(string guildId, string? name = null, int? verificationLevel = null, int? defaultMessageNotifications = null, int? explicitContentFilter = null, string? afkChannelId = null, int? afkTimeout = null, string? ownerId = null, string? description = null, string? preferredLocale = null, CancellationToken ct = default)` - Modifies a guild's settings.
- `Task<DiscordGuild?> ModifyGuildAsync(ulong guildId, string? name = null, int? verificationLevel = null, int? defaultMessageNotifications = null, int? explicitContentFilter = null, ulong? afkChannelId = null, int? afkTimeout = null, ulong? ownerId = null, string? description = null, string? preferredLocale = null, CancellationToken ct = default)` - Modifies a guild's settings.
- `Task ModifyGuildMemberAsync(string guildId, string userId, ModifyGuildMemberRequest request, CancellationToken ct = default)` - Modifies a guild member.
- `Task<DiscordMember?> ModifyGuildMemberAsync(string guildId, string userId, string? nick = null, IEnumerable<string>? roles = null, bool? mute = null, bool? deaf = null, DateTimeOffset? communicationDisabledUntil = null, string? channelId = null, CancellationToken ct = default)`
- `Task<DiscordMember?> ModifyGuildMemberAsync(ulong guildId, ulong userId, string? nick = null, IEnumerable<string>? roles = null, bool? mute = null, bool? deaf = null, DateTimeOffset? communicationDisabledUntil = null, ulong? channelId = null, CancellationToken ct = default)`
- `Task<DiscordRole?> ModifyRoleAsync(string guildId, string roleId, string? name = null, ulong? permissions = null, int? color = null, bool? hoist = null, bool? mentionable = null, CancellationToken ct = default)` - Modifies a role in a guild.
- `Task<DiscordRole?> ModifyRoleAsync(ulong guildId, ulong roleId, string? name = null, ulong? permissions = null, int? color = null, bool? hoist = null, bool? mentionable = null, CancellationToken ct = default)` - Modifies a role in a guild.
- `Task<DiscordScheduledEvent?> ModifyScheduledEventAsync(string guildId, string eventId, object eventPayload, CancellationToken ct = default)` - Modifies a guild scheduled event.
- `Task<DiscordStageInstance?> ModifyStageInstanceAsync(string channelId, string? topic = null, int? privacyLevel = null, CancellationToken ct = default)` - Modifies a stage instance.
- `Task<DiscordSticker?> ModifyStickerAsync(string guildId, string stickerId, string? name = null, string? description = null, string? tags = null, CancellationToken ct = default)` - Modifies a guild sticker.
- `Task ModifyWebhookAsync(string webhookId, string? name = null, string? avatarUrl = null, CancellationToken ct = default)` - Modifies a webhook.
- `Task<DiscordMember?> MoveMemberToVoiceChannelAsync(string guildId, string userId, string channelId, CancellationToken ct = default)` - Moves a guild member to a different voice channel. Member must be connected to voice.
- `Task<DiscordMember?> MoveMemberToVoiceChannelAsync(ulong guildId, ulong userId, ulong channelId, CancellationToken ct = default)` - Moves a guild member to a different voice channel. Member must be connected to voice.
- `Task<DiscordMember?> MuteMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Mutes a guild member in voice channels.
- `Task<DiscordMember?> MuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Mutes a guild member in voice channels.
- `static DiscordBot.Builder NewBuilder()` - Create a new builder instance for configuring the bot.
- `Task PinMessageAsync(string channelId, string messageId, CancellationToken ct = default)` - Pins a message in a channel. Requires the PinMessages permission.
- `Task PinMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Pins a message in a channel.
- `Task<int?> PruneMembersAsync(string guildId, int days = 7, string[]? includeRoles = null, CancellationToken ct = default)` - Prunes inactive members from a guild.
- `void RegisterGeneratedHandlers(IGeneratedManifest manifest)` - Registers generated handlers and definitions emitted by the source generator.
- `Task RemoveAllReactionsAsync(string channelId, string messageId, CancellationToken ct = default)` - Removes all reactions from a message. Requires MANAGE_MESSAGES permission.
- `Task RemoveAllReactionsAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Removes all reactions from a message. Requires MANAGE_MESSAGES permission.
- `Task RemoveAllReactionsForEmojiAsync(string channelId, string messageId, string emoji, CancellationToken ct = default)` - Removes all reactions for a specific emoji from a message. Requires MANAGE_MESSAGES permission.
- `Task RemoveAllReactionsForEmojiAsync(ulong channelId, ulong messageId, string emoji, CancellationToken ct = default)` - Removes all reactions for a specific emoji from a message. Requires MANAGE_MESSAGES permission.
- `Task RemoveOwnReactionAsync(string channelId, string messageId, string emoji, CancellationToken ct = default)` - Removes the bot's own reaction from a message.
- `Task RemoveOwnReactionAsync(ulong channelId, ulong messageId, string emoji, CancellationToken ct = default)` - Removes the bot's own reaction from a message.
- `Task RemoveRoleFromMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)` - Removes a role from a guild member. Requires MANAGE_ROLES permission.
- `Task RemoveRoleFromMemberAsync(ulong guildId, ulong userId, ulong roleId, CancellationToken ct = default)` - Removes a role from a guild member. Requires MANAGE_ROLES permission.
- `Task RemoveThreadMemberAsync(string threadId, string userId, CancellationToken ct = default)` - Removes a member from a thread. Requires MANAGE_THREADS permission.
- `Task<DiscordMember?> RemoveTimeoutMemberAsync(string guildId, string userId, CancellationToken ct = default, string? reason = null)` - Removes a timeout from a guild member.
- `Task<DiscordMember?> RemoveTimeoutMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default, string? reason = null)` - Removes a timeout from a guild member.
- `Task RemoveUserReactionAsync(string channelId, string messageId, string emoji, string userId, CancellationToken ct = default)` - Removes a user's reaction from a message. Requires MANAGE_MESSAGES permission.
- `Task RemoveUserReactionAsync(ulong channelId, ulong messageId, string emoji, ulong userId, CancellationToken ct = default)` - Removes a user's reaction from a message. Requires MANAGE_MESSAGES permission.
- `Task<IEnumerable<DiscordMember>> SearchMembersAsync(string guildId, string query, int limit = 100, CancellationToken ct = default)` - Finds members whose username or nickname starts with the query.
- `Task<IEnumerable<DiscordMember>> SearchMembersAsync(ulong guildId, string query, int limit = 100, CancellationToken ct = default)`
- `Task<IEnumerable<DiscordMessage>> SearchMessagesAsync(string guildId, string content, int limit = 25, CancellationToken ct = default)` - Searches a guild's messages. Needs the Read Message History permission and the Message Content intent. Discord may return fewer results than the limit.
- `Task<IEnumerable<DiscordMessage>> SearchMessagesAsync(ulong guildId, string content, int limit = 25, CancellationToken ct = default)`
- `Task<DiscordMessage?> SendAttachmentAsync(string channelId, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a message with a single attachment.
- `Task<DiscordMessage?> SendAttachmentAsync(ulong channelId, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a message with a single attachment.
- `Task<DiscordMessage?> SendAttachmentAsync(DiscordChannel channel, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a message with a single attachment.
- `Task<DiscordMessage?> SendDMAsync(string userId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a direct message to a user by creating a DM channel and sending a message.
- `Task<DiscordMessage?> SendDMAsync(ulong userId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a direct message to a user by creating a DM channel and sending a message.
- `Task SendEmbedAsync(string channelId, EmbedBuilder embed, CancellationToken ct = default)` - Sends an embed-only message to a channel.
- `Task<DiscordMessage?> SendMessageAsync(string channelId, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder.
- `Task<DiscordMessage?> SendMessageAsync(ulong channelId, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder.
- `Task<DiscordMessage?> SendMessageAsync(DiscordChannel channel, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder.
- `Task<DiscordMessage?> SendMessageAsync(string channelId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a simple message to a channel with optional embed.
- `Task<DiscordMessage?> SendMessageAsync(ulong channelId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a simple message to a channel with optional embed.
- `Task<DiscordMessage?> SendMessageAsync(DiscordChannel channel, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a simple message to a channel with optional embed.
- `Task SendMessageWithButtonsAsync(string channelId, string content, CancellationToken ct = default, params Button[] buttons)` - Sends a message with buttons to a channel.
- `Task SetChannelPermissionAsync(string channelId, string targetId, int type, ulong allow, ulong deny, CancellationToken ct = default)` - Sets or updates a channel permission overwrite for a role or member.
- `Task SetCompetingAsync(string name, string status = "online")` - Sets the bot's presence to "Competing in {name}".
- `Task SetGameAsync(string name, string status = "online")` - Sets the bot's presence to "Playing {name}".
- `Task SetListeningAsync(string name, string status = "online")` - Sets the bot's presence to "Listening to {name}".
- `Task SetNicknameAsync(string guildId, string nickname, CancellationToken ct = default)` - Updates the bot's nickname in a guild.
- `Task SetPresenceAsync(string status, BotActivity[]? activities = null, long? since = null, bool afk = false)` - Full presence control. Sets status and activities across all gateway connections.
- `Task SetPresenceAsync(PresenceStatus status, BotActivity[]? activities = null, long? since = null, bool afk = false)` - Full presence control using enum status.
- `Task SetStatusAsync(PresenceStatus status)` - Sets the bot's online status (online, idle, dnd, invisible).
- `Task SetStatusAsync(string status)` - Sets the bot's online status using a raw string.
- `Task SetStreamingAsync(string name, string url, string status = "online")` - Sets the bot's presence to "Streaming {name}" with a Twitch/YouTube URL.
- `Task SetWatchingAsync(string name, string status = "online")` - Sets the bot's presence to "Watching {name}".
- `void Start()` - Synchronous helper to start the bot. Prefer CancellationToken) in async contexts.
- `Task StartAsync(CancellationToken cancellationToken = default)` - Starts the bot, connects to the gateway, and begins processing events.
- `Task StopAsync()` - Stops the bot and disposes of resources.
- `Task SyncGlobalCommandsAsync(CancellationToken ct = default)` - Synchronizes all registered slash commands globally (available in all guilds). Global commands may take up to 1 hour to propagate.
- `Task SyncSlashCommandsAsync(IEnumerable<string> guildIds, CancellationToken ct = default)` - Synchronizes all registered slash commands to the specified guild ids.
- `Task<DiscordMember?> TimeoutMemberAsync(string guildId, string userId, TimeSpan duration, CancellationToken ct = default, string? reason = null)` - Timeouts a guild member for a specified duration.
- `Task<DiscordMember?> TimeoutMemberAsync(ulong guildId, ulong userId, TimeSpan duration, CancellationToken ct = default, string? reason = null)` - Timeouts a guild member for a specified duration.
- `Task TriggerTypingAsync(string channelId, CancellationToken ct = default)` - Triggers the typing indicator in a channel. Lasts 10 seconds or until a message is sent.
- `Task TriggerTypingAsync(ulong channelId, CancellationToken ct = default)` - Triggers the typing indicator in a channel. Lasts 10 seconds or until a message is sent.
- `Task UnbanMemberAsync(string guildId, string userId, CancellationToken ct = default, string? reason = null)` - Unbans a user from the guild. Requires BAN_MEMBERS permission.
- `Task<DiscordMember?> UndeafenMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Undeafens a guild member in voice channels (allows them to hear audio).
- `Task<DiscordMember?> UndeafenMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Undeafens a guild member in voice channels (allows them to hear audio).
- `Task<DiscordMember?> UnmuteMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Unmutes a guild member in voice channels.
- `Task<DiscordMember?> UnmuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Unmutes a guild member in voice channels.
- `Task UnpinMessageAsync(string channelId, string messageId, CancellationToken ct = default)` - Unpins a message in a channel. Requires the PinMessages permission.
- `Task UnpinMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Unpins a message in a channel. Requires the PinMessages permission.

### DiscordBotOptions

`class`

Configuration options for constructing DiscordBot via DI or factories.

**Properties**

- `bool AutoLoadFullGuildData` - When enabled (default), the bot will automatically load complete guild data after receiving GUILD_CREATE. This includes fetching missing channels (if not in payload), requesting full member list (via gateway chunking), and ensuring all roles/emojis are cached. A GuildReady event will fire when loading is complete. Disable this if you want to manually control data loading or only need partial guild data. Requires appropriate intents (GuildMembers for full member list).
- `string? CoordinatorUrl` - For Distributed sharding, the coordinator URL (e.g., "http://192.168.1.100:8080/"). Workers connect to this URL for registration and coordination.
- `List<string> DevelopmentGuildIds` - Guild ids that should receive immediate slash-command sync when DevelopmentMode is enabled.
- `bool DevelopmentMode` - When enabled, the bot will immediately synchronize all discovered slash commands to the specified DevelopmentGuildIds on Start/StartAsync. This uses per-guild commands (PUT /applications/{app}/guilds/{guild}/commands) which propagate instantly and are ideal for development.
- `bool EnableGatewayDebug` - Enables logging of outgoing gateway payloads at Debug level. Identify and Resume payloads are hidden because they carry the bot token. Default is false. Useful for diagnosing Discord 4002 or other gateway issues.
- `DiscordIntents Intents` - Gateway intents. Defaults to Guilds \| GuildMessages \| DirectMessages \| MessageContent.
- `bool IsOriginalCoordinator` - For Distributed sharding, whether this instance is the original coordinator. Set to true on the designated coordinator machine.
- `JsonSerializerOptions JsonOptions` - System.Text.Json options. Defaults to source-generated DiscordJsonContext with case-insensitive props.
- `Action<LogMessage>? LogSink` - Optional log sink to mirror internal logs to your application (e.g., to ILogger). This is in addition to the global DiscordEvents.Log event.
- `LogLevel MinimumLogLevel` - Minimum log level to emit from the library. Messages below this level are ignored. Defaults to Trace (emit everything) to preserve previous behavior.
- `bool PreloadChannels`
- `bool PreloadGuilds` - Preload caches on start using REST calls.
- `bool PreloadMembers`
- `IServiceProvider? Services` - Services for handler constructors. The bot itself is always available.
- `int? ShardId` - For SingleProcess sharding, the specific shard ID to run (0-based). If null, defaults to shard 0.
- `ShardMode ShardMode` - Sharding mode: SingleProcess (all shards in one process) or Distributed (shards across multiple machines).
- `SynchronizationContext? SynchronizationContext` - Optional synchronization context for marshaling observable collection change notifications to a specific thread (typically the UI thread). This is essential for UI frameworks like WPF, MAUI, and Avalonia that require collection changes to occur on the UI thread.
- `TimeProvider? TimeProvider` - Optional time provider for testing or customization.
- `string Token` - Bot token. Required.
- `int? TotalShards` - For SingleProcess sharding, the total number of shards. If null, defaults to 1 (no sharding).
- `string? WorkerId` - For Distributed sharding, unique identifier for this worker. Auto-generated if not specified using machine name + GUID.
- `string? WorkerListenUrl` - For Distributed sharding, the URL this worker should listen on (e.g., "http://+:8080/"). Required when running as a distributed worker.

### DiscordColor

`struct`

Represents a Discord embed color.

**Constructors**

- `DiscordColor(int value)` - Represents a Discord embed color.

**Properties**

- `static DiscordColor AliceBlue`
- `static DiscordColor AntiqueWhite`
- `static DiscordColor Aqua`
- `static DiscordColor Aquamarine`
- `static DiscordColor Azure`
- `static DiscordColor Beige`
- `static DiscordColor Bisque`
- `static DiscordColor Black`
- `static DiscordColor BlanchedAlmond`
- `static DiscordColor Blue`
- `static DiscordColor BlueViolet`
- `static DiscordColor Blurple`
- `static DiscordColor Brown`
- `static DiscordColor BurlyWood`
- `static DiscordColor CadetBlue`
- `static DiscordColor Chartreuse`
- `static DiscordColor Chocolate`
- `static DiscordColor Coral`
- `static DiscordColor CornflowerBlue`
- `static DiscordColor Cornsilk`
- `static DiscordColor Crimson`
- `static DiscordColor Cyan`
- `static DiscordColor DarkBlue`
- `static DiscordColor DarkButNotBlack`
- `static DiscordColor DarkCyan`
- `static DiscordColor DarkGoldenrod`
- `static DiscordColor DarkGray`
- `static DiscordColor DarkGreen`
- `static DiscordColor DarkKhaki`
- `static DiscordColor DarkMagenta`
- `static DiscordColor DarkOliveGreen`
- `static DiscordColor DarkOrange`
- `static DiscordColor DarkOrchid`
- `static DiscordColor DarkRed`
- `static DiscordColor DarkSalmon`
- `static DiscordColor DarkSeaGreen`
- `static DiscordColor DarkSlateBlue`
- `static DiscordColor DarkSlateGray`
- `static DiscordColor DarkTurquoise`
- `static DiscordColor DarkViolet`
- `static DiscordColor DeepPink`
- `static DiscordColor DeepSkyBlue`
- `static DiscordColor Default`
- `static DiscordColor DimGray`
- `static DiscordColor DiscordBlue`
- `static DiscordColor DiscordGreen`
- `static DiscordColor DiscordRed`
- `static DiscordColor DiscordYellow`
- `static DiscordColor DodgerBlue`
- `static DiscordColor Firebrick`
- `static DiscordColor FloralWhite`
- `static DiscordColor ForestGreen`
- `static DiscordColor Fuchsia`
- `static DiscordColor Gainsboro`
- `static DiscordColor GhostWhite`
- `static DiscordColor Gold`
- `static DiscordColor Goldenrod`
- `static DiscordColor Green`
- `static DiscordColor GreenYellow`
- `static DiscordColor Grey`
- `static DiscordColor Honeydew`
- `static DiscordColor HotPink`
- `static DiscordColor IndianRed`
- `static DiscordColor Indigo`
- `static DiscordColor Ivory`
- `static DiscordColor Khaki`
- `static DiscordColor Lavender`
- `static DiscordColor LavenderBlush`
- `static DiscordColor LawnGreen`
- `static DiscordColor LemonChiffon`
- `static DiscordColor LightBlue`
- `static DiscordColor LightCoral`
- `static DiscordColor LightCyan`
- `static DiscordColor LightGoldenrodYellow`
- `static DiscordColor LightGray`
- `static DiscordColor LightGreen`
- `static DiscordColor LightPink`
- `static DiscordColor LightSalmon`
- `static DiscordColor LightSeaGreen`
- `static DiscordColor LightSkyBlue`
- `static DiscordColor LightSlateGray`
- `static DiscordColor LightSteelBlue`
- `static DiscordColor LightYellow`
- `static DiscordColor Lime`
- `static DiscordColor LimeGreen`
- `static DiscordColor Linen`
- `static DiscordColor Magenta`
- `static DiscordColor Maroon`
- `static DiscordColor MediumAquamarine`
- `static DiscordColor MediumBlue`
- `static DiscordColor MediumOrchid`
- `static DiscordColor MediumPurple`
- `static DiscordColor MediumSeaGreen`
- `static DiscordColor MediumSlateBlue`
- `static DiscordColor MediumSpringGreen`
- `static DiscordColor MediumTurquoise`
- `static DiscordColor MediumVioletRed`
- `static DiscordColor MicrosoftBlack`
- `static DiscordColor MicrosoftBlue`
- `static DiscordColor MicrosoftCyan`
- `static DiscordColor MicrosoftDarkGray`
- `static DiscordColor MicrosoftGold`
- `static DiscordColor MicrosoftGray`
- `static DiscordColor MicrosoftGreen`
- `static DiscordColor MicrosoftLightGray`
- `static DiscordColor MicrosoftLightGreen`
- `static DiscordColor MicrosoftLime`
- `static DiscordColor MicrosoftMagenta`
- `static DiscordColor MicrosoftNavy`
- `static DiscordColor MicrosoftOrange`
- `static DiscordColor MicrosoftPink`
- `static DiscordColor MicrosoftPurple`
- `static DiscordColor MicrosoftRed`
- `static DiscordColor MicrosoftSteel`
- `static DiscordColor MicrosoftTeal`
- `static DiscordColor MicrosoftWhite`
- `static DiscordColor MicrosoftYellow`
- `static DiscordColor MidnightBlue`
- `static DiscordColor MintCream`
- `static DiscordColor MistyRose`
- `static DiscordColor Moccasin`
- `static DiscordColor NavajoWhite`
- `static DiscordColor Navy`
- `static DiscordColor NotQuiteBlack`
- `static DiscordColor OldBlurple`
- `static DiscordColor OldLace`
- `static DiscordColor Olive`
- `static DiscordColor OliveDrab`
- `static DiscordColor Orange`
- `static DiscordColor OrangeRed`
- `static DiscordColor Orchid`
- `static DiscordColor PaleGoldenrod`
- `static DiscordColor PaleGreen`
- `static DiscordColor PaleTurquoise`
- `static DiscordColor PaleVioletRed`
- `static DiscordColor PapayaWhip`
- `static DiscordColor PeachPuff`
- `static DiscordColor Peru`
- `static DiscordColor Pink`
- `static DiscordColor Plum`
- `static DiscordColor PowderBlue`
- `static DiscordColor Purple`
- `static DiscordColor Red`
- `static DiscordColor RosyBrown`
- `static DiscordColor RoyalBlue`
- `static DiscordColor SaddleBrown`
- `static DiscordColor Salmon`
- `static DiscordColor SandyBrown`
- `static DiscordColor SeaGreen`
- `static DiscordColor SeaShell`
- `static DiscordColor Sienna`
- `static DiscordColor Silver`
- `static DiscordColor SkyBlue`
- `static DiscordColor SlateBlue`
- `static DiscordColor SlateGray`
- `static DiscordColor Snow`
- `static DiscordColor SpringGreen`
- `static DiscordColor SteelBlue`
- `static DiscordColor Tan`
- `static DiscordColor Teal`
- `static DiscordColor Thistle`
- `static DiscordColor Tomato`
- `static DiscordColor Turquoise`
- `static DiscordColor Violet`
- `static DiscordColor Wheat`
- `static DiscordColor White`
- `static DiscordColor WhiteSmoke`
- `static DiscordColor Yellow`
- `static DiscordColor YellowGreen`
- `int Value`

**Methods**

- `static DiscordColor FromHex(string hex)` - Creates a color from a hex string. Supports formats: "#RRGGBB", "0xRRGGBB", "RRGGBB", and shorthand "#RGB".
- `static DiscordColor FromHex(ReadOnlySpan<char> hex)` - Creates a color from a hex string span (zero-allocation). Supports formats: "#RRGGBB", "0xRRGGBB", "RRGGBB", and shorthand "#RGB".
- `static DiscordColor FromRgb(byte r, byte g, byte b)`
- `static DiscordColor FromRgb(int r, int g, int b)` - Creates a color from RGB component values (0-255).
- `static bool TryFromHex(string? hex, out DiscordColor color)` - Attempts to parse a hex color string into a DiscordColor.

### DiscordIntents

`enum`

Values: `Guilds`, `GuildMembers`, `GuildBans`, `GuildEmojisAndStickers`, `GuildIntegrations`, `GuildWebhooks`, `GuildInvites`, `GuildVoiceStates`, `GuildPresences`, `GuildMessages`, `GuildMessageReactions`, `GuildMessageTyping`, `DirectMessages`, `DirectMessageReactions`, `DirectMessageTyping`, `MessageContent`, `AllPrivileged`, `GuildScheduledEvents`, `AutoModerationConfiguration`, `AutoModerationExecution`, `GuildMessagePolls`, `DirectMessagePolls`, `AllUnprivileged`, `All`

### EmbedBuilder

`class`

Fluent helper for building Discord embeds.

**Properties**

- `ValueTuple<string, string, string>? Author` - Author section (name, url, icon).
- `DiscordColor? Color` - Color of the embed sidebar.
- `string? Description` - The embed description (4096 chars max).
- `List<ValueTuple<string, string, bool>> Fields` - Embed fields.
- `ValueTuple<string, string>? Footer` - Footer text and optional icon.
- `int? ImageHeight` - Main image height.
- `string? ImageUrl` - Main image URL.
- `int? ImageWidth` - Main image width.
- `int? ThumbnailHeight` - Thumbnail height.
- `string? ThumbnailUrl` - Thumbnail image URL.
- `int? ThumbnailWidth` - Thumbnail width.
- `DateTimeOffset? Timestamp` - Optional timestamp shown under the embed.
- `string? Title` - The embed title (256 chars max).
- `string? Url` - Optional URL that the title links to.

**Methods**

- `EmbedBuilder AddField(string name, string value, bool inline = false)` - Adds a field.
- `EmbedBuilder AddFields(IEnumerable<ValueTuple<string, string, bool>> fields)` - Adds multiple fields.
- `EmbedBuilder ClearAuthor()` - Clears the author.
- `EmbedBuilder ClearFields()` - Clears all fields.
- `EmbedBuilder ClearFooter()` - Clears the footer.
- `EmbedBuilder ClearImage()` - Clears the image.
- `EmbedBuilder ClearThumbnail()` - Clears the thumbnail.
- `EmbedBuilder ClearTimestamp()` - Clears the timestamp.
- `EmbedBuilder WithAuthor(string name, string? url = null, string? iconUrl = null)` - Sets author with optional URL and icon.
- `EmbedBuilder WithColor(DiscordColor color)` - Sets the embed color.
- `EmbedBuilder WithDescription(string description)` - Sets the description.
- `EmbedBuilder WithFooter(string text, string? iconUrl = null)` - Sets footer text and optional icon.
- `EmbedBuilder WithImage(string url, int? width = null, int? height = null)` - Sets a main image URL with optional width and height.
- `EmbedBuilder WithThumbnail(string url, int? width = null, int? height = null)` - Sets a thumbnail image URL with optional width and height.
- `EmbedBuilder WithTimestamp(DateTimeOffset timestamp)` - Sets the timestamp displayed by Discord.
- `EmbedBuilder WithTitle(string title)` - Sets the title.
- `EmbedBuilder WithUrl(string url)` - Sets the URL (title becomes a link).

### EmbedPresets

`static class`

Provides pre-configured embed templates for common use cases. Makes it easy for beginners to create good-looking embeds quickly.

**Methods**

- `static EmbedBuilder Announcement(string title, string description)` - Creates an announcement embed with fuchsia color.
- `static EmbedBuilder Error(string message, string? title = null)` - Creates an error embed with red color.
- `static EmbedBuilder Help(string title, string description)` - Creates a help embed with purple color and formatted fields.
- `static EmbedBuilder Info(string message, string? title = null)` - Creates an info embed with blue color.
- `static EmbedBuilder List(string title, string items)` - Creates a simple list embed for displaying items.
- `static EmbedBuilder Loading(string message = "Loading...")` - Creates a loading/pending embed with Discord's blurple color.
- `static EmbedBuilder Quote(string text, string author)` - Creates a quote/message embed with grey color.
- `static EmbedBuilder ServerInfo(string serverName, string? iconUrl = null)` - Creates a server/guild info embed with Discord green.
- `static EmbedBuilder Success(string message, string? title = null)` - Creates a success embed with green color.
- `static EmbedBuilder UserProfile(string username, string? avatarUrl = null)` - Creates a user profile embed with teal color.
- `static EmbedBuilder Warning(string message, string? title = null)` - Creates a warning embed with yellow/orange color.

### IDiscordBot

`interface`

DI-friendly abstraction for interacting with the Discord bot. Implemented by DiscordBot.

**Properties**

- `ICommandPermissions Permissions` - Manage custom per-guild command permissions at runtime.
- `IRateLimitMonitor RateLimitMonitor` - Current rate limit state and totals, for monitoring and dashboards.

**Methods**

- `Task AddRoleToMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)` - Adds a role to a guild member.
- `Task AddRoleToMemberAsync(ulong guildId, ulong userId, ulong roleId, CancellationToken ct = default)` - Adds a role to a guild member.
- `Task BanMemberAsync(string guildId, string userId, int? deleteMessageDays = null, CancellationToken ct = default, string? reason = null)` - Bans a user from the guild. Requires BAN_MEMBERS permission.
- `Task<BulkBanResult?> BulkBanAsync(ulong guildId, IEnumerable<ulong> userIds, int? deleteMessageSeconds = null, CancellationToken ct = default, string? reason = null)` - Bans up to 200 users at once.
- `Task BulkDeleteMessagesAsync(string channelId, string[] messageIds, CancellationToken ct = default)` - Bulk deletes multiple messages (2-100 messages, must be less than 14 days old).
- `Task<DiscordEmoji?> CreateApplicationEmojiAsync(string name, string imageBase64, CancellationToken ct = default)` - Creates an emoji owned by your application.
- `Task<DiscordChannel?> CreateChannelAsync(string guildId, string name, ChannelType type, string? parentId = null, ChannelPermissionOverwrite[]? permissionOverwrites = null, CancellationToken ct = default)` - Creates a new channel in a guild.
- `Task<DiscordChannel?> CreateChannelAsync(ulong guildId, string name, ChannelType type, ulong? parentId = null, ChannelPermissionOverwrite[]? permissionOverwrites = null, CancellationToken ct = default)` - Creates a new channel in a guild.
- `Task<DiscordMessage?> CreateForumPostAsync(ulong channelId, string title, MessageBuilder message, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Creates a post in a forum or media channel.
- `Task<DiscordChannel?> CreateThreadAsync(ulong channelId, string name, bool isPrivate = false, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Creates a thread in a channel without a starting message.
- `Task<DiscordChannel?> CreateThreadFromMessageAsync(ulong channelId, ulong messageId, string name, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Starts a thread from an existing message.
- `Task<DiscordMember?> DeafenMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Deafens a guild member in voice channels (prevents them from hearing audio).
- `Task<DiscordMember?> DeafenMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Deafens a guild member in voice channels (prevents them from hearing audio).
- `Task DeleteApplicationEmojiAsync(string emojiId, CancellationToken ct = default)` - Deletes an emoji owned by your application.
- `Task DeleteChannelAsync(string channelId, CancellationToken ct = default)` - Deletes a channel.
- `Task DeleteChannelAsync(ulong channelId, CancellationToken ct = default)` - Deletes a channel.
- `Task DeleteChannelPermissionAsync(string channelId, string overwriteId, CancellationToken ct = default)` - Deletes a channel permission overwrite.
- `Task DeleteMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Deletes a message from a channel.
- `Task<DiscordMember?> DisconnectMemberFromVoiceAsync(string guildId, string userId, CancellationToken ct = default)` - Disconnects a guild member from voice channels by moving them to null channel.
- `Task<DiscordMember?> DisconnectMemberFromVoiceAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Disconnects a guild member from voice channels by moving them to null channel.
- `Task<DiscordMessage?> EndPollAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Ends a poll early and returns the updated message.
- `Task<DiscordMessage?> ForwardMessageAsync(ulong toChannelId, ulong fromChannelId, ulong messageId, CancellationToken ct = default)` - Forwards a message to another channel.
- `Task<IEnumerable<DiscordChannel>> GetActiveThreadsAsync(ulong guildId, CancellationToken ct = default)` - Gets a guild's active threads.
- `Task<IEnumerable<DiscordEmoji>> GetApplicationEmojisAsync(CancellationToken ct = default)` - Gets the emojis owned by your application.
- `Task<IEnumerable<DiscordChannel>> GetArchivedThreadsAsync(ulong channelId, bool isPrivate = false, CancellationToken ct = default)` - Gets a channel's archived threads.
- `Task<DiscordAuditLog?> GetAuditLogAsync(string guildId, ulong? userId = null, int? actionType = null, ulong? before = null, ulong? after = null, int limit = 50, CancellationToken ct = default)` - Gets the audit log for a guild. Requires VIEW_AUDIT_LOG permission.
- `Task<DiscordAuditLog?> GetAuditLogAsync(ulong guildId, ulong? userId = null, int? actionType = null, ulong? before = null, ulong? after = null, int limit = 50, CancellationToken ct = default)` - Gets the audit log for a guild. Requires VIEW_AUDIT_LOG permission.
- `Task<DiscordGuild?> GetGuildAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves a guild by its id.
- `Task<DiscordGuild?> GetGuildAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves a guild by its id.
- `Task<DiscordBan?> GetGuildBanAsync(string guildId, string userId, CancellationToken ct = default)` - Gets a specific ban by user ID. Requires BAN_MEMBERS permission.
- `Task<DiscordBan?> GetGuildBanAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Gets a specific ban by user ID. Requires BAN_MEMBERS permission.
- `Task<IEnumerable<DiscordBan>> GetGuildBansAsync(string guildId, CancellationToken ct = default)` - Gets a list of banned users in the guild. Requires BAN_MEMBERS permission.
- `Task<IEnumerable<DiscordBan>> GetGuildBansAsync(ulong guildId, CancellationToken ct = default)` - Gets a list of banned users in the guild. Requires BAN_MEMBERS permission.
- `Task<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all channels for a guild.
- `Task<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all channels for a guild.
- `Task<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(DiscordGuild guild, CancellationToken ct = default, bool useCache = true)` - Retrieves all channels for a guild.
- `Task<DiscordMember?> GetGuildMemberAsync(string guildId, string userId, CancellationToken ct = default, bool useCache = true)` - Gets a guild member by guild ID and user ID.
- `Task<DiscordMember?> GetGuildMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default, bool useCache = true)` - Gets a guild member by guild ID and user ID.
- `Task<IEnumerable<DiscordRole>> GetGuildRolesAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all roles for a guild.
- `Task<IEnumerable<DiscordRole>> GetGuildRolesAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all roles for a guild.
- `Task<IEnumerable<DiscordRole>> GetGuildRolesAsync(DiscordGuild guild, CancellationToken ct = default, bool useCache = true)` - Retrieves all roles for a guild.
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(string channelId, int limit = 50, string? before = null, string? after = null, CancellationToken ct = default)` - Gets recent messages from a channel (up to 100).
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(ulong channelId, int limit = 50, ulong? before = null, ulong? after = null, CancellationToken ct = default)` - Gets recent messages from a channel (up to 100).
- `Task<IEnumerable<DiscordUser>> GetPollVotersAsync(ulong channelId, ulong messageId, int answerId, CancellationToken ct = default)` - Gets everyone who voted for a poll answer.
- `Task<int?> GetPruneCountAsync(string guildId, int days = 7, string[]? includeRoles = null, CancellationToken ct = default)` - Gets the number of members that would be pruned.
- `Task<DiscordUser?> GetUserAsync(string userId, CancellationToken ct = default, bool useCache = true)` - Gets a user by their ID.
- `Task<DiscordUser?> GetUserAsync(ulong userId, CancellationToken ct = default, bool useCache = true)` - Gets a user by their ID.
- `Task KickMemberAsync(string guildId, string userId, CancellationToken ct = default, string? reason = null)` - Kicks a member from the guild. Requires KICK_MEMBERS permission.
- `Task LeaveGuildAsync(string guildId, CancellationToken ct = default)` - Makes the bot leave a guild.
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(string guildId, int limit = 1000, string? after = null, CancellationToken ct = default)` - Lists members of a guild with pagination support.
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(ulong guildId, int limit = 1000, string? after = null, CancellationToken ct = default)` - Lists members of a guild with pagination support.
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(DiscordGuild guild, int limit = 1000, string? after = null, CancellationToken ct = default)` - Lists members of a guild with pagination support.
- `Task<DiscordEmoji?> ModifyApplicationEmojiAsync(string emojiId, string name, CancellationToken ct = default)` - Renames an emoji owned by your application.
- `Task<DiscordChannel?> ModifyChannelAsync(string channelId, string? name = null, int? type = null, string? parentId = null, int? position = null, string? topic = null, bool? nsfw = null, int? bitrate = null, int? userLimit = null, int? rateLimitPerUser = null, CancellationToken ct = default)` - Modifies a channel.
- `Task<DiscordChannel?> ModifyChannelAsync(ulong channelId, string? name = null, int? type = null, ulong? parentId = null, int? position = null, string? topic = null, bool? nsfw = null, int? bitrate = null, int? userLimit = null, int? rateLimitPerUser = null, CancellationToken ct = default)` - Modifies a channel.
- `Task<DiscordUser?> ModifyCurrentUserAsync(string? username = null, string? avatarBase64 = null, CancellationToken ct = default)` - Modifies the bot's own username and/or avatar.
- `Task<DiscordGuild?> ModifyGuildAsync(string guildId, string? name = null, int? verificationLevel = null, int? defaultMessageNotifications = null, int? explicitContentFilter = null, string? afkChannelId = null, int? afkTimeout = null, string? ownerId = null, string? description = null, string? preferredLocale = null, CancellationToken ct = default)` - Modifies a guild's settings (name, verification level, AFK channel, etc.).
- `Task<DiscordMember?> ModifyGuildMemberAsync(string guildId, string userId, string? nick = null, IEnumerable<string>? roles = null, bool? mute = null, bool? deaf = null, DateTimeOffset? communicationDisabledUntil = null, string? channelId = null, CancellationToken ct = default)` - Modifies a guild member (nickname, roles, voice mute/deaf, timeout, etc).
- `Task<DiscordMember?> ModifyGuildMemberAsync(ulong guildId, ulong userId, string? nick = null, IEnumerable<string>? roles = null, bool? mute = null, bool? deaf = null, DateTimeOffset? communicationDisabledUntil = null, ulong? channelId = null, CancellationToken ct = default)` - Modifies a guild member (nickname, roles, voice mute/deaf, timeout, etc).
- `Task<DiscordMember?> MoveMemberToVoiceChannelAsync(string guildId, string userId, string channelId, CancellationToken ct = default)` - Moves a guild member to a different voice channel. Member must be connected to voice.
- `Task<DiscordMember?> MoveMemberToVoiceChannelAsync(ulong guildId, ulong userId, ulong channelId, CancellationToken ct = default)` - Moves a guild member to a different voice channel. Member must be connected to voice.
- `Task<DiscordMember?> MuteMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Mutes a guild member in voice channels.
- `Task<DiscordMember?> MuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Mutes a guild member in voice channels.
- `Task PinMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Pins a message in a channel.
- `Task<int?> PruneMembersAsync(string guildId, int days = 7, string[]? includeRoles = null, CancellationToken ct = default)` - Prunes inactive members from a guild. Returns number pruned or null on failure.
- `Task RemoveRoleFromMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)` - Removes a role from a guild member.
- `Task RemoveRoleFromMemberAsync(ulong guildId, ulong userId, ulong roleId, CancellationToken ct = default)` - Removes a role from a guild member.
- `Task<DiscordMember?> RemoveTimeoutMemberAsync(string guildId, string userId, CancellationToken ct = default, string? reason = null)` - Removes a timeout from a guild member.
- `Task<DiscordMember?> RemoveTimeoutMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default, string? reason = null)` - Removes a timeout from a guild member.
- `Task<IEnumerable<DiscordMember>> SearchMembersAsync(ulong guildId, string query, int limit = 100, CancellationToken ct = default)` - Finds members whose username or nickname starts with the query.
- `Task<IEnumerable<DiscordMessage>> SearchMessagesAsync(ulong guildId, string content, int limit = 25, CancellationToken ct = default)` - Searches a guild's messages.
- `Task<DiscordMessage?> SendAttachmentAsync(string channelId, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a message with a single file attachment to the specified channel.
- `Task<DiscordMessage?> SendAttachmentAsync(ulong channelId, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a message with a single file attachment to the specified channel.
- `Task<DiscordMessage?> SendAttachmentAsync(DiscordChannel channel, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a message with a single file attachment to the specified channel.
- `Task<DiscordMessage?> SendDMAsync(string userId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a direct message to a user by creating a DM channel and sending a message.
- `Task<DiscordMessage?> SendDMAsync(ulong userId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a direct message to a user by creating a DM channel and sending a message.
- `Task<DiscordMessage?> SendMessageAsync(string channelId, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(ulong channelId, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(DiscordChannel channel, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(string channelId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a simple text message to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(ulong channelId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a simple text message to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(DiscordChannel channel, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a simple text message to the specified channel.
- `Task SetChannelPermissionAsync(string channelId, string targetId, int type, ulong allow, ulong deny, CancellationToken ct = default)` - Sets or updates a channel permission overwrite for a role or member.
- `Task SetCompetingAsync(string name, string status = "online")` - Sets the bot's presence to "Competing in {name}".
- `Task SetGameAsync(string name, string status = "online")` - Sets the bot's presence to "Playing {name}".
- `Task SetListeningAsync(string name, string status = "online")` - Sets the bot's presence to "Listening to {name}".
- `Task SetPresenceAsync(string status, BotActivity[]? activities = null, long? since = null, bool afk = false)` - Full presence control. Sets status and activities across all gateway connections.
- `Task SetPresenceAsync(PresenceStatus status, BotActivity[]? activities = null, long? since = null, bool afk = false)` - Full presence control using enum status.
- `Task SetStatusAsync(PresenceStatus status)` - Sets the bot's online status (online, idle, dnd, invisible).
- `Task SetStatusAsync(string status)` - Sets the bot's online status using a raw string.
- `Task SetStreamingAsync(string name, string url, string status = "online")` - Sets the bot's presence to "Streaming {name}" with a Twitch/YouTube URL.
- `Task SetWatchingAsync(string name, string status = "online")` - Sets the bot's presence to "Watching {name}".
- `void Start()` - Synchronously starts the bot. Prefer CancellationToken) in async contexts.
- `Task StartAsync(CancellationToken cancellationToken = default)` - Starts the bot and begins processing events asynchronously.
- `Task StopAsync()` - Stops the bot and disposes underlying resources.
- `Task SyncGlobalCommandsAsync(CancellationToken ct = default)` - Synchronizes all registered slash commands globally.
- `Task SyncSlashCommandsAsync(IEnumerable<string> guildIds, CancellationToken ct = default)` - Synchronizes all registered slash commands to the specified guilds.
- `Task<DiscordMember?> TimeoutMemberAsync(string guildId, string userId, TimeSpan duration, CancellationToken ct = default, string? reason = null)` - Timeouts a guild member for a specified duration.
- `Task<DiscordMember?> TimeoutMemberAsync(ulong guildId, ulong userId, TimeSpan duration, CancellationToken ct = default, string? reason = null)` - Timeouts a guild member for a specified duration.
- `Task UnbanMemberAsync(string guildId, string userId, CancellationToken ct = default, string? reason = null)` - Unbans a user from the guild. Requires BAN_MEMBERS permission.
- `Task<DiscordMember?> UndeafenMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Undeafens a guild member in voice channels (allows them to hear audio).
- `Task<DiscordMember?> UndeafenMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Undeafens a guild member in voice channels (allows them to hear audio).
- `Task<DiscordMember?> UnmuteMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Unmutes a guild member in voice channels.
- `Task<DiscordMember?> UnmuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Unmutes a guild member in voice channels.
- `Task UnpinMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Unpins a message in a channel.

### MessageBuilder

`class`

Simple builder for creating Discord messages with content, embeds, and components.

**Properties**

- `string? Content` - Gets the message content text.

**Methods**

- `MessageBuilder AddFile(string fileName, byte[] data)` - Adds a file attachment from a byte array.
- `MessageBuilder AddFile(string fileName, ReadOnlyMemory<byte> data)` - Adds a file attachment from ReadOnlyMemory.
- `MessageBuilder AddFile(string fileName, MemoryStream stream)` - Adds a file attachment from a MemoryStream.
- `MessageBuilder AddFile(string fileName, Stream stream)` - Adds a file attachment from a Stream (reads entire stream into memory).
- `Task<MessageBuilder> AddFileAsync(string fileName, Stream stream, CancellationToken ct = default)` - Adds a file attachment from a Stream asynchronously (reads entire stream into memory).
- `MessageBuilder Clear()` - Clears all message content.
- `MessageBuilder WithAppliedTags(params string[] tags)` - Adds applied tags for a forum post.
- `MessageBuilder WithButton(string label, string customId, int style = 1)` - Adds a button to the message.
- `MessageBuilder WithButtons(params Button[] buttons)` - Adds multiple buttons to the message.
- `MessageBuilder WithComponents(params IComponent[] components)` - Adds components to the message.
- `MessageBuilder WithContainer(params IComponent[] components)` - Adds a box that groups components, with an optional accent color.
- `MessageBuilder WithContent(string content)` - Sets the message text content.
- `MessageBuilder WithEmbed(EmbedBuilder embed)` - Adds an embed to the message.
- `MessageBuilder WithEmbeds(params EmbedBuilder[] embeds)` - Adds multiple embeds to the message (up to 10).
- `MessageBuilder WithEveryoneMention()` - Enables @everyone mentions.
- `MessageBuilder WithForumPost(string threadName, params string[] appliedTags)` - Creates this message as a forum post with a thread name. Send it to a forum or media channel. To use a tag, pass its ID from the channel's Available_Tags.
- `MessageBuilder WithGallery(params string[] urls)` - Adds a gallery of 1 to 10 images or videos.
- `MessageBuilder WithLinkButton(string label, string url)` - Adds a link button to the message.
- `MessageBuilder WithMention(MentionBuilder mentionBuilder)` - Sets mention behavior using a MentionBuilder.
- `MessageBuilder WithNoMentions()` - Disables all mentions.
- `MessageBuilder WithPoll(PollBuilder poll)` - Adds a poll with custom settings.
- `MessageBuilder WithPoll(string question, params string[] answers)` - Adds a poll that runs for Discord's default of 24 hours.
- `MessageBuilder WithReply(string messageId, bool failIfNotExists = true)` - Sets this message as a reply to another message.
- `MessageBuilder WithSection(string text, IComponent accessory)` - Adds text with a button or thumbnail beside it.
- `MessageBuilder WithSelect(string customId, params SelectOption[] options)` - Adds a string select menu to the message.
- `MessageBuilder WithSeparator(bool divider = true, bool largeSpacing = false)` - Adds space between components, with an optional divider line.
- `MessageBuilder WithText(string markdown)` - Adds a block of markdown text to a layout message.

### PermissionFlags

`enum`

Discord permission bit flags. Use as a bitfield (ulong). Reference: https://discord.com/developers/docs/topics/permissions

Values: `CreateInstantInvite`, `KickMembers`, `BanMembers`, `Administrator`, `ManageChannels`, `ManageGuild`, `AddReactions`, `ViewAuditLog`, `PrioritySpeaker`, `Stream`, `ViewChannel`, `SendMessages`, `SendTTSMessages`, `ManageMessages`, `EmbedLinks`, `AttachFiles`, `ReadMessageHistory`, `MentionEveryone`, `UseExternalEmojis`, `ViewGuildInsights`, `Connect`, `Speak`, `MuteMembers`, `DeafenMembers`, `MoveMembers`, `UseVAD`, `ChangeNickname`, `ManageNicknames`, `ManageRoles`, `ManageWebhooks`, `ManageEmojisAndStickers`, `UseApplicationCommands`, `RequestToSpeak`, `ManageEvents`, `ManageThreads`, `CreatePublicThreads`, `CreatePrivateThreads`, `UseExternalStickers`, `SendMessagesInThreads`, `UseEmbeddedActivities`, `ModerateMembers`, `ViewCreatorMonetizationAnalytics`, `UseSoundboard`, `CreateGuildExpressions`, `CreateEvents`, `UseExternalSounds`, `SendVoiceMessages`, `SetVoiceChannelStatus`, `SendPolls`, `UseExternalApps`, `PinMessages`, `BypassSlowmode`

### QuickStart

`static class`

Quick start helpers for beginners to create a Discord bot with minimal code.

**Methods**

- `static DiscordBot CreateBot(string token, string? developmentGuildId = null)` - Creates a simple Discord bot with commonly used settings for beginners. Includes: Guild messages, message content, direct messages.
- `static DiscordBot CreateFullBot(string token, string? developmentGuildId = null)` - Creates a Discord bot with all commonly needed intents enabled. Includes: Guilds, messages, reactions, members (privileged), message content (privileged). Note: You must enable "Message Content Intent" and "Server Members Intent" in the Developer Portal.
- `static DiscordBot CreateMessageBot(string token)` - Creates a simple message-only bot (no slash commands).

---

## SimpleDiscordNet.Core

### IRateLimitMonitor

`interface`

Provides access to rate limit monitoring and statistics.

**Methods**

- `IReadOnlyList<RateLimitBucketInfo> GetAllBuckets()` - Get rate limit statistics for all buckets.
- `RateLimitBucketInfo? GetBucket(string bucketId)` - Get rate limit statistics for a specific bucket by ID.
- `RateLimitBucketInfo? GetMostUtilizedBucket()` - Get the bucket with the highest utilization (lowest remaining percentage).
- `IReadOnlyList<RateLimitBucketInfo> GetRateLimitedBuckets()` - Get buckets that are currently rate limited.
- `long GetTotal429Count()` - Get total number of 429 responses received across all buckets.
- `long GetTotalPreEmptiveWaits()` - Get total number of pre-emptive waits across all buckets.

---

## SimpleDiscordNet.Commands

### AllowInDMsAttribute

`class` : `Attribute`

Lets a command be used in servers and in DMs with the bot. Applies to global commands. Use on a method, or on a command group class.

### AutocompleteAttribute

`class` : `Attribute`

**Constructors**

- `AutocompleteAttribute(string commandName, string optionName)`

**Properties**

- `string CommandName`
- `string OptionName`

### AutocompleteHandler

`class`

**Constructors**

- `AutocompleteHandler(Func<InteractionContext, CancellationToken, ValueTask<IEnumerable<CommandChoice>>> Invoke)`

**Properties**

- `Func<InteractionContext, CancellationToken, ValueTask<IEnumerable<CommandChoice>>> Invoke`

### ButtonHandlerAttribute

`class` : `ComponentHandlerAttribute`

Marks a method as a handler specifically for button interactions.

**Constructors**

- `ButtonHandlerAttribute(string customId, bool prefix = false)`

### ChannelSelectHandlerAttribute

`class` : `ComponentHandlerAttribute`

Marks a method as a handler specifically for channel select menu interactions.

**Constructors**

- `ChannelSelectHandlerAttribute(string customId, bool prefix = false)`

### CheckAttribute

`class` : `Attribute`

Base class for checks that run before a handler. If a check fails, the handler doesn't run and the user gets a private message saying why. Use Message to change that text.

**Properties**

- `string? Message` - The message to show when this check fails. Leave unset for the default.

### CommandCheck

`delegate`

A check that runs before a handler. Returns the message to show the user, or null if the check passed.

- `ValueTask<string?> CommandCheck(InteractionContext ctx, CancellationToken ct)`

### CommandChecks

`static class`

The checks behind attributes such as [Cooldown]. Generated code creates these.

**Methods**

- `static CommandCheck Cooldown(string key, double seconds, CooldownScope scope, string? message = null)`
- `static CommandCheck RequireBotPermissions(ulong permissions, string? message = null)`
- `static CommandCheck RequireOwner(string? message = null)`
- `static CommandCheck RequireRole(string[] roles, string? message = null)`

### CommandChoiceAttribute

`class` : `Attribute`

Defines a predefined choice for a command option parameter. Use multiple [CommandChoice] attributes on a parameter to define dropdown options. Limited to 25 choices maximum per option.

**Constructors**

- `CommandChoiceAttribute(string name, object value)` - Define a choice for a command option.

**Properties**

- `string Name` - Display name shown to the user (1-100 chars).
- `object Value` - The actual value sent to your command (string, int, or double).

### CommandContext

`class`

**Properties**

- `string ChannelId`
- `MessageCreateEventRaw Message`

**Methods**

- `Task<DiscordMessage?> RespondAsync(MessageBuilder builder, CancellationToken ct = default)` - Sends a message to the channel associated with this context using a MessageBuilder.
- `Task<DiscordMessage?> SendMessageAsync(string content, EmbedBuilder? embed, CancellationToken ct)` - Sends a message to the channel associated with this context.

### CommandErrorHandlers

`static class`

Holds the method marked [OnCommandError]. Generated code registers it.

**Methods**

- `static void Register(Func<InteractionContext, Exception, ValueTask> handler)`

### CommandHandler

`class`

**Constructors**

- `CommandHandler(bool HasContext, bool AutoDefer, bool DeferEphemeral, Func<InteractionContext, CancellationToken, ValueTask> Invoke, IReadOnlyList<CommandCheck>? Checks = null)`

**Properties**

- `bool AutoDefer` - Whether to defer before running the handler
- `IReadOnlyList<CommandCheck>? Checks` - Checks that must pass first, from attributes such as [Cooldown]
- `bool DeferEphemeral` - Whether the deferred reply is private
- `bool HasContext` - Whether the handler takes an InteractionContext
- `Func<InteractionContext, CancellationToken, ValueTask> Invoke` - Runs the handler

### CommandOptionAttribute

`class` : `Attribute`

Marks a slash command parameter as a Discord command option. The source generator will automatically extract these values from the interaction and pass them to your method, with full AOT compatibility. Supported types: - string: Discord STRING (supports MinLength/MaxLength/Choices/Autocomplete) - ulong: Discord STRING, parsed into a snowflake ID (Discord integers can't hold one) - long/int: Discord INTEGER (supports MinValue/MaxValue/Choices) - double/float: Discord NUMBER (supports MinValue/MaxValue/Choices) - bool: Discord BOOLEAN - DiscordUser, DiscordMember: Discord USER (select a user) - DiscordChannel: Discord CHANNEL (select a channel, supports ChannelTypes filtering) - DiscordRole: Discord ROLE (select a role) - Attachment: Discord ATTACHMENT (upload a file) Examples: [CommandOption("name", "Your name", MinLength = 2, MaxLength = 32)] string name, [CommandOption("age", "Your age", MinValue = 13, MaxValue = 120)] int age, [CommandOption("size", "Choose size", Choices = "Small:1,Medium:5,Large:10")] int size, [CommandOption("channel", "Select a text channel", ChannelTypes = "0")] DiscordChannel channel, [CommandOption("query", "Search query", Autocomplete = true)] string query

**Constructors**

- `CommandOptionAttribute(string name, string description)`

**Properties**

- `bool Autocomplete` - Enable autocomplete for this option. Your bot must handle autocomplete interactions. Cannot be used with Choices.
- `string? ChannelTypes` - Restrict channel selection to specific types (comma-separated).
- `string? Choices` - Predefined choices for this option (dropdown). Format: "Display Name:value,Display Name 2:value2" Example for strings: "Red:red,Green:green,Blue:blue" Example for numbers: "Small:1,Medium:5,Large:10" Limited to 25 choices maximum.
- `string Description` - Human-readable description (1-100 chars).
- `int MaxLength` - Maximum length for string options (1-6000).
- `double MaxValue` - Maximum value for integer/number options.
- `int MinLength` - Minimum length for string options (1-6000).
- `double MinValue` - Minimum value for integer/number options.
- `string Name` - Option name as it appears in Discord (lowercase, 1-32 chars).
- `bool Required` - Whether this option is required. Automatically inferred from nullable types if not set.

### ComponentHandler

`class`

**Constructors**

- `ComponentHandler(string Id, bool Prefix, bool HasContext, bool AutoDefer, bool DeferEphemeral, Func<InteractionContext, CancellationToken, ValueTask> Invoke, IReadOnlyList<CommandCheck>? Checks = null, ComponentIdTemplate? Template = null)`

**Properties**

- `bool AutoDefer`
- `IReadOnlyList<CommandCheck>? Checks`
- `bool DeferEphemeral`
- `bool HasContext`
- `string Id`
- `Func<InteractionContext, CancellationToken, ValueTask> Invoke`
- `bool Prefix`
- `ComponentIdTemplate? Template`

### ComponentHandlerAttribute

`class` : `Attribute`

Marks a method as a handler for component or modal interactions. Matches on custom_id exactly or by prefix depending on Prefix. Methods may optionally take an InteractionContext as the first parameter.

**Constructors**

- `ComponentHandlerAttribute(string customId, bool prefix = false)`

**Properties**

- `ComponentType? ComponentType` - When set, only matches interactions of this component type. Null matches all types.
- `string CustomId` - The custom_id to match (exact or as a prefix).
- `bool Prefix` - When true, matches any interaction whose custom_id starts with CustomId.

### ComponentIdTemplate

`class`

A component ID pattern with named parts, such as "vote:{pollId}:{choice}". Generated code creates these from handler attributes.

**Constructors**

- `ComponentIdTemplate(string template)`

### CooldownAttribute

`class` : `CheckAttribute`

Limits how often a command, button or other handler can be used.

**Constructors**

- `CooldownAttribute(double seconds)` - Limits how often a command, button or other handler can be used.

**Properties**

- `CooldownScope Scope` - Who shares the cooldown. Defaults to each user having their own.
- `double Seconds`

### CooldownScope

`enum`

Who shares a CooldownAttribute.

Values: `User`, `Channel`, `Guild`, `Global`

### EphemeralAttribute

`class` : `Attribute`

Marks a command handler to use ephemeral (private) responses. When auto-defer is enabled, the defer will use ephemeral: true. Followup messages sent via FollowupAsync/RespondAsync will default to ephemeral when this attribute is present. Use ephemeral: false to override on a per-message basis. Can be applied to individual methods or entire classes.

### GeneratedEvents

`static class`

Runs [OnMemberJoined]-style event handlers. Generated code calls this.

**Methods**

- `static void Run(Func<ValueTask> handler)` - Starts a handler off the gateway's receive loop, so a slow one can't stall the connection. Exceptions are raised through DiscordEvents.Error.
- `static void RunErrorHandler(Func<ValueTask> handler)` - Starts an [OnError] handler. If it fails, the failure isn't raised through DiscordEvents.Error, because that would run the same handler again and loop forever.
- `static void Subscribe(Action subscribe)` - Connects an attribute-based handler to its event.

### GeneratedRegistry

`static class`

Global registry where generated providers self-register via a ModuleInitializer in the consumer assemblies.

**Properties**

- `static IReadOnlyList<IGeneratedManifestProvider> Providers`

**Methods**

- `static void Register(IGeneratedManifestProvider? provider)`

### GenerateHelpAttribute

`class` : `Attribute`

Adds a command that lists your bot's slash commands, shown only to the user who runs it.

**Properties**

- `string Description` - The command's description.
- `string Name` - The command's name. Defaults to help.
- `string Title` - The title of the list.

### GuildOnlyAttribute

`class` : `Attribute`

Limits a command to servers, so it can't be used in DMs. Applies to global commands. Use on a method, or on a command group class.

### HandlerServices

`static class`

Supplies constructor arguments to handler classes. Set up with DiscordBot.Builder.WithServices.

**Methods**

- `static T Get<T>()` - Gets a service for a handler's constructor. The bot itself is always available.

### HelpFormatter

`static class`

Builds the reply for the command added by [assembly: GenerateHelp].

**Methods**

- `static Task SendAsync(InteractionContext ctx, IReadOnlyDictionary<string, string> commands, string title, CancellationToken ct)`

### ICommandPermissions

`interface`

Interface for managing custom per-guild command permissions at runtime. Allows registering custom permission rules that are checked before command execution. Works alongside Discord-level default permissions ([RequirePermissions] attribute).

**Methods**

- `bool CheckPermission(string? guildId, string commandName, InteractionContext context)` - Checks if a user has permission to execute a command based on registered rules. Returns true if no rules are registered or all rules pass. This is called automatically by the framework before command execution.
- `void ClearAllGuildRules(string guildId)` - Removes all custom permission rules for all commands in a specific guild.
- `void ClearGuildRule(string guildId, string commandName)` - Removes all custom permission rules for a specific command in a specific guild.
- `void RegisterGuildRule(string guildId, string commandName, Func<InteractionContext, bool> permissionCheck)` - Registers a custom permission check for a specific command in a specific guild. The callback will be invoked before the command executes to determine if the user has permission. Multiple rules can be registered for the same command (all must pass).

### IGeneratedManifest

`interface`

Manifest produced by the source generator and consumed by the runtime to register handlers and definitions.

**Properties**

- `IReadOnlyDictionary<string, AutocompleteHandler> AutocompleteHandlers`
- `IReadOnlyList<ComponentHandler> Components`
- `ApplicationCommandDefinition[] Definitions`
- `IReadOnlyDictionary<string, IReadOnlyDictionary<string, CommandHandler>> Grouped`
- `IReadOnlyDictionary<string, string> HelpIndex`
- `IReadOnlyDictionary<string, IReadOnlyDictionary<string, IReadOnlyDictionary<string, CommandHandler>>> SubGrouped`
- `IReadOnlyDictionary<string, CommandHandler> Ungrouped`

### IGeneratedManifestProvider

`interface`

Factory for manifests. Implemented by generated code in the consumer assembly.

**Methods**

- `IGeneratedManifest CreateManifest()`

### InteractionContext

`class`

**Properties**

- `string ApplicationId`
- `ulong? BotPermissions` - The permissions the bot has where this interaction happened.
- `DiscordChannel? Channel` - The channel entity if available in cache.
- `string? ChannelId`
- `ApplicationCommandData? Command`
- `MessageComponentData? Component`
- `string? CustomId`
- `InteractionCreateEvent Event`
- `DiscordGuild? Guild` - The guild entity if this is a guild interaction. Null for DM interactions.
- `string? GuildId`
- `string InteractionId`
- `string InteractionToken`
- `bool IsInGuild` - Returns true if this interaction is from a guild (server), false if from DMs.
- `DiscordMember? Member` - The member entity if this interaction occurred in a guild. Null for DM interactions.
- `string? MessageId`
- `ModalSubmitData? Modal`
- `IReadOnlyList<string> SelectedValues`
- `int? ShardId` - The shard ID that received this interaction (0-based). Null if bot is not using sharding.
- `string? TargetId` - The ID of the user or message a context menu command was used on. Null for other interactions.
- `DiscordMember? TargetMember` - The guild member a user context menu command was used on. Null outside guilds or if the target isn't a member. This is not the person who ran the command, which is Member.
- `DiscordMessage? TargetMessage` - The message a message context menu command was used on.
- `DiscordUser? TargetUser` - The user a user context menu command was used on. This is not the person who ran the command, which is User.
- `InteractionType Type`
- `DiscordUser? User` - The user who triggered this interaction. For guild interactions, this is Member.User. For DM interactions, this is a DiscordUser created from the interaction data.
- `ulong UserId` - Gets the user's ID who triggered this interaction.
- `string Username` - Gets the username who triggered this interaction.

**Methods**

- `Task<string?> ChooseAsync(string question, IReadOnlyList<string> options, TimeSpan? timeout = null, CancellationToken ct = default)` - Shows a button for each option and waits for a choice. Returns the chosen option, or null if the user doesn't answer in time.
- `Task<bool> ConfirmAsync(string question, TimeSpan? timeout = null, string yes = "Yes", string no = "No", CancellationToken ct = default)` - Asks a yes/no question with buttons and waits for the answer. Returns false if the user says no or doesn't answer in time.
- `Task DeferAsync(bool ephemeral = false, CancellationToken ct = default)` - Defers the interaction response to allow more processing time (type 5). Use this for slash commands when you need longer than 3 seconds before sending a message. Prefer calling this explicitly or annotating the handler with [Defer] if you want the SDK to do it automatically.
- `Task DeferResponseAsync(bool ephemeral = false, CancellationToken ct = default)` - Alias for CancellationToken). Provided for readability when working with slash commands.
- `Task DeferUpdateAsync(CancellationToken ct = default)` - Defers a component interaction update (responds with a loading state on the message).
- `Task DeleteFollowupAsync(string messageId, CancellationToken ct = default)` - Deletes a followup message.
- `Task DeleteOriginalResponseAsync(CancellationToken ct = default)` - Deletes the original interaction response.
- `Task<DiscordMessage?> EditFollowupAsync(string messageId, MessageBuilder builder, CancellationToken ct = default)` - Edits a followup message using a MessageBuilder. Supports file attachments.
- `Task<DiscordMessage?> EditFollowupAsync(string messageId, string content = "", EmbedBuilder? embed = null, CancellationToken ct = default)` - Edits a followup message.
- `Task<DiscordMessage?> EditOriginalResponseAsync(MessageBuilder builder, CancellationToken ct = default)` - Edits the original interaction response using a MessageBuilder. Supports file attachments.
- `Task<DiscordMessage?> EditOriginalResponseAsync(string content = "", EmbedBuilder? embed = null, CancellationToken ct = default)` - Edits the original interaction response.
- `Task FollowupAsync(MessageBuilder builder, bool? ephemeral = null, CancellationToken ct = default)` - Sends a follow-up message using a MessageBuilder. Supports file attachments.
- `Task FollowupAsync(string content = "", EmbedBuilder? embed = null, bool? ephemeral = null, CancellationToken ct = default)` - Sends a follow-up message for a previously deferred interaction.
- `int? GetComponentType()` - Gets the component type of the current interaction. Returns null if not a component interaction.
- `string? GetIdValue(string name)` - Gets a named part of a component ID, for handlers using a pattern such as "vote:{pollId}". Declaring a parameter with the same name is usually simpler.
- `bool GetModalBool(string customId)` - Returns true if a modal checkbox was ticked.
- `Attachment[] GetModalFiles(string customId)` - Gets the files uploaded to a modal file field.
- `ulong? GetModalId(string customId)` - Gets the ID chosen in a modal user, role or channel picker, or null if none was chosen.
- `ulong[] GetModalIds(string customId)` - Gets every ID chosen in a modal user, role or channel picker.
- `string? GetModalValue(string customId)` - Gets the value from a modal text input by custom_id. Returns null if not found.
- `string[] GetModalValues(string customId)` - Gets every value chosen in a modal field, such as a multi-select or checkbox group.
- `string? GetOption(string optionName)` - Gets an option value as a string from a slash command. Returns null if the option doesn't exist.
- `bool? GetOptionBool(string optionName)` - Gets an option value as a boolean from a slash command. Returns null if the option doesn't exist.
- `long? GetOptionInt(string optionName)` - Gets an option value as an integer from a slash command. Returns null if the option doesn't exist.
- `double? GetOptionNumber(string optionName)` - Gets an option value as a number from a slash command, including fractional values. Returns null if the option doesn't exist.
- `string GetOptionOrDefault(string optionName, string defaultValue)` - Gets an option value as a string, or returns a default value if not found.
- `Task<DiscordMessage?> GetOriginalResponseAsync(CancellationToken ct = default)` - Gets the original interaction response message.
- `Attachment? GetResolvedAttachment(string attachmentId)` - Gets a resolved attachment by ID from a file option. Returns null if the attachment isn't in resolved data.
- `DiscordChannel? GetResolvedChannel(string channelId)` - Gets a resolved channel by ID from the interaction. Returns null if channel not found in resolved data.
- `IEnumerable<DiscordChannel> GetResolvedChannels()` - Gets all resolved channels from a command option or a channel select menu interaction. Returns empty enumerable if no resolved channels.
- `DiscordMember? GetResolvedMember(string userId)` - Gets a resolved member by ID from the interaction. Returns null if member not found in resolved data.
- `IEnumerable<DiscordMember> GetResolvedMembers()` - Gets all resolved members from a command option or a user/mentionable select menu interaction. Returns empty enumerable if no resolved members.
- `DiscordRole? GetResolvedRole(string roleId)` - Gets a resolved role by ID from the interaction. Returns null if role not found in resolved data.
- `IEnumerable<DiscordRole> GetResolvedRoles()` - Gets all resolved roles from a command option or a role/mentionable select menu interaction. Returns empty enumerable if no resolved roles.
- `DiscordUser? GetResolvedUser(string userId)` - Gets a resolved user by ID from the interaction. Returns null if user not found in resolved data.
- `IEnumerable<DiscordUser> GetResolvedUsers()` - Gets all resolved users from a command option or a user/mentionable select menu interaction. Returns empty enumerable if no resolved users.
- `string? GetSelectedValue()` - Gets the first selected value from a select menu interaction. Returns null if no values selected.
- `bool IsButton()` - Returns true if this is a button interaction.
- `bool IsSelectMenu()` - Returns true if this is a select menu interaction.
- `Task OpenModalAsync<TForm>(TForm initial = null, CancellationToken ct = default)` - Opens a modal from a class marked [Modal]. Put [NoDefer] on the handler that calls this, because Discord only allows a modal as the first response.
- `Task OpenModalAsync(string customId, string title, CancellationToken ct = default, params IComponent[] actionRows)` - Opens a modal in response to an interaction. This must be the initial response. Do not defer before opening a modal.
- `Task PaginateAsync(IEnumerable<string> pages, TimeSpan? timeout = null, CancellationToken ct = default)` - Shows pages of text with next and previous buttons. Returns once the buttons time out, so call this last in your handler.
- `Task PaginateAsync(IEnumerable<EmbedBuilder> pages, TimeSpan? timeout = null, CancellationToken ct = default)` - Shows pages of embeds with next and previous buttons. Returns once the buttons time out, so call this last in your handler.
- `Task ReplyAsync(string content, bool ephemeral = false, CancellationToken ct = default)` - Sends a simple text-only response.
- `Task ReplyEphemeralAsync(string content = "", EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends an ephemeral (only visible to user) response.
- `Task ReplyWithButtonsAsync(string content, params Button[] buttons)` - Sends a response with buttons.
- `Task ReplyWithEmbedAsync(string content = "", EmbedBuilder? embed = null, bool ephemeral = false, CancellationToken ct = default)` - Sends a response with an embed.
- `Task RespondAsync(MessageBuilder builder, bool ephemeral = false, CancellationToken ct = default)` - Sends an immediate response using a MessageBuilder. Automatically defers and sends as followup when file attachments are present (Discord does not support files on initial interaction responses).
- `Task RespondAsync(string content = "", EmbedBuilder? embed = null, bool ephemeral = false, string? fileName = null, ReadOnlyMemory<byte>? fileData = null, CancellationToken ct = default)` - Sends an immediate response to the interaction with text and/or embed. Automatically defers and sends as followup when a file attachment is present (Discord does not support files on initial interaction responses). For complex responses, use RespondAsync(MessageBuilder) instead.
- `Task UpdateAsync(MessageBuilder builder, CancellationToken ct = default)` - Alias for CancellationToken). Updates the original message in response to a component interaction using a MessageBuilder.
- `Task UpdateAsync(string content, IEnumerable<IComponent>? components = null, CancellationToken ct = default)` - Alias for UpdateMessageAsync(string, IEnumerable<IComponent>?, CancellationToken). Updates the original message in response to a component interaction.
- `Task UpdateMessageAsync(MessageBuilder builder, CancellationToken ct = default)` - Updates the original message in response to a component interaction using a MessageBuilder. Automatically defers the update (type 6) when file attachments are present (Discord does not support files on type 7 interaction callbacks).
- `Task UpdateMessageAsync(string content, IEnumerable<IComponent>? components = null, string? fileName = null, ReadOnlyMemory<byte>? fileData = null, CancellationToken ct = default)` - Updates the original message in response to a component interaction. Automatically defers the update (type 6) when a file attachment is present (Discord does not support files on type 7 interaction callbacks).

### LocalizedAttribute

`class` : `Attribute`

Translates a command, command group or option for one language. Repeat it for each language.

**Constructors**

- `LocalizedAttribute(string locale, string name, string? description = null)`

**Properties**

- `string? Description` - The translated description. Context menu commands don't have one.
- `string Locale` - A Discord locale code, such as "de", "fr" or "es-ES".
- `string Name` - The translated name. Slash command and option names must be lowercase with no spaces.

### MentionableSelectHandlerAttribute

`class` : `ComponentHandlerAttribute`

Marks a method as a handler specifically for mentionable select menu interactions.

**Constructors**

- `MentionableSelectHandlerAttribute(string customId, bool prefix = false)`

### MessageContextMenuAttribute

`class` : `Attribute`

**Constructors**

- `MessageContextMenuAttribute(string name)`

**Properties**

- `string Name`

### ModalAttribute

`class` : `Attribute`

Turns a class into a modal form. Mark its properties with field attributes, open it with ctx.OpenModalAsync<TForm>() from a [NoDefer] handler, and receive it in a [ModalHandler] method. The source generator builds and fills the form, so this needs no reflection. A modal holds up to 5 fields. [Modal("Send feedback")] public sealed class FeedbackForm { [ModalText("Your name", MaxLength = 50)] public string Name { get; set; } = ""; [ModalText("Details", Paragraph = true)] public string? Details { get; set; } }

**Constructors**

- `ModalAttribute(string title)`

**Properties**

- `string? Id` - The modal's custom_id. Defaults to the class name.
- `string Title` - The title shown at the top of the modal.

### ModalChannelSelectAttribute

`class` : `ModalFieldAttribute`

A channel picker. Use on a ulong for one channel, or a ulong[] for several.

**Constructors**

- `ModalChannelSelectAttribute(string label)` - A channel picker. Use on a ulong for one channel, or a ulong[] for several.

**Properties**

- `int MaxValues`
- `string? Placeholder`

### ModalCheckboxAttribute

`class` : `ModalFieldAttribute`

A single yes/no checkbox. Use on a bool property.

**Constructors**

- `ModalCheckboxAttribute(string label)` - A single yes/no checkbox. Use on a bool property.

### ModalCheckboxesAttribute

`class` : `ModalFieldAttribute`

A list of checkboxes. Use on a string[] property. An option can be "Label" or "Label:value".

**Constructors**

- `ModalCheckboxesAttribute(string label, params string[] options)` - A list of checkboxes. Use on a string[] property. An option can be "Label" or "Label:value".

**Properties**

- `string[] Options`

### ModalFieldAttribute

`class` : `Attribute`

Base class for modal field attributes. A field is required unless its property is nullable or you set Required = false, where offered.

**Properties**

- `string? Description` - Optional help text under the label, up to 100 characters.
- `string Label` - The field's label, up to 45 characters.

### ModalFileAttribute

`class` : `ModalFieldAttribute`

A file upload. Use on an Attachment for one file, or an Attachment[] for several.

**Constructors**

- `ModalFileAttribute(string label)` - A file upload. Use on an Attachment for one file, or an Attachment[] for several.

**Properties**

- `string[]? FileTypes` - Allowed types: image, video, audio or an extension such as .pdf.
- `int MaxFiles` - Most files allowed, up to 10. Defaults to 10 on an array property.

### ModalFormDefinition

`class`

Describes a [Modal] class. Generated code registers one of these for each form.

**Constructors**

- `ModalFormDefinition(Type FormType, string Id, string Title, Func<object?, IComponent[]> BuildComponents)` - Describes a [Modal] class. Generated code registers one of these for each form.

**Properties**

- `Func<object?, IComponent[]> BuildComponents`
- `Type FormType`
- `string Id`
- `string Title`

### ModalFormRegistry

`static class`

Forms registered by generated code.

**Methods**

- `static void Register(ModalFormDefinition form)`

### ModalHandlerAttribute

`class` : `Attribute`

Handles a submitted modal. The method takes the form class as a parameter, after any InteractionContext. [ModalHandler] public async Task OnFeedback(InteractionContext ctx, FeedbackForm form) => await ctx.RespondAsync($"Thanks, {form.Name}!");

### ModalRadioAttribute

`class` : `ModalFieldAttribute`

A list where one option can be picked. Use on a string property. An option can be "Label" or "Label:value".

**Constructors**

- `ModalRadioAttribute(string label, params string[] options)` - A list where one option can be picked. Use on a string property. An option can be "Label" or "Label:value".

**Properties**

- `string[] Options`

### ModalRoleSelectAttribute

`class` : `ModalFieldAttribute`

A role picker. Use on a ulong for one role, or a ulong[] for several.

**Constructors**

- `ModalRoleSelectAttribute(string label)` - A role picker. Use on a ulong for one role, or a ulong[] for several.

**Properties**

- `int MaxValues`
- `string? Placeholder`

### ModalSelectAttribute

`class` : `ModalFieldAttribute`

A dropdown. Use on a string for one choice, or a string[] for several. An option can be "Label" or "Label:value".

**Constructors**

- `ModalSelectAttribute(string label, params string[] options)` - A dropdown. Use on a string for one choice, or a string[] for several. An option can be "Label" or "Label:value".

**Properties**

- `string[] Options`
- `string? Placeholder`

### ModalTextAttribute

`class` : `ModalFieldAttribute`

A text box. Use on a string property.

**Constructors**

- `ModalTextAttribute(string label)` - A text box. Use on a string property.

**Properties**

- `int MaxLength`
- `int MinLength`
- `bool Paragraph` - True for a multi-line box.
- `string? Placeholder`
- `bool Required`

### ModalUserSelectAttribute

`class` : `ModalFieldAttribute`

A user picker. Use on a ulong for one user, or a ulong[] for several.

**Constructors**

- `ModalUserSelectAttribute(string label)` - A user picker. Use on a ulong for one user, or a ulong[] for several.

**Properties**

- `int MaxValues`
- `string? Placeholder`

### NoDeferAttribute

`class` : `Attribute`

Disables automatic deferral for the interaction handler. Apply to slash command methods, component/modal handler methods, or classes to take manual control of the interaction response. When applied to a class (e.g., SlashCommandGroup), all methods in that class will not auto-defer. Default behavior (without this attribute): automatic deferral is ENABLED. Use [NoDefer] to disable auto-defer and manually control responses using: - CancellationToken) for slash commands - CancellationToken) for components - CancellationToken) for immediate responses

### OnAuditLogEntryCreatedAttribute

`class` : `OnEventAttribute`

Runs when a new audit log entry appears.

### OnAutoModerationActionExecutionAttribute

`class` : `OnEventAttribute`

Runs when AutoMod takes action.

### OnBanAddedAttribute

`class` : `OnEventAttribute`

Runs when a user is banned.

### OnBanRemovedAttribute

`class` : `OnEventAttribute`

Runs when a user is unbanned.

### OnChannelCreatedAttribute

`class` : `OnEventAttribute`

Runs when a channel is created.

### OnChannelDeletedAttribute

`class` : `OnEventAttribute`

Runs when a channel is deleted.

### OnChannelPinsUpdatedAttribute

`class` : `OnEventAttribute`

Runs when a message is pinned or unpinned.

### OnChannelUpdatedAttribute

`class` : `OnEventAttribute`

Runs when a channel changes.

### OnCommandErrorAttribute

`class` : `Attribute`

Handles every exception from a command, button or modal handler, in place of the default error message. The method takes an InteractionContext and an Exception. Use it once per app.

### OnConnectedAttribute

`class` : `OnEventAttribute`

Runs when the bot connects.

### OnDirectMessageAttribute

`class` : `OnEventAttribute`

Runs when someone sends the bot a direct message.

### OnDisconnectedAttribute

`class` : `OnEventAttribute`

Runs when the bot loses its connection. The library reconnects by itself.

### OnErrorAttribute

`class` : `OnEventAttribute`

Runs when something goes wrong in the library or in an event handler.

### OnEventAttribute

`class` : `Attribute`

Runs a method when a DiscordEvents event fires. The method takes the event's data as its only parameter, or no parameters. It runs off the gateway's receive loop, so it can safely be slow. There are shorter attributes for common events, such as [OnMemberJoined].

**Constructors**

- `OnEventAttribute(string eventName)` - Runs a method when a DiscordEvents event fires. The method takes the event's data as its only parameter, or no parameters. It runs off the gateway's receive loop, so it can safely be slow. There are shorter attributes for common events, such as [OnMemberJoined].

**Properties**

- `string EventName` - The name of the event on DiscordEvents.

### OnGuildAddedAttribute

`class` : `OnEventAttribute`

Runs when the bot joins a guild.

### OnGuildEmojisUpdatedAttribute

`class` : `OnEventAttribute`

Runs when a guild's emojis change.

### OnGuildReadyAttribute

`class` : `OnEventAttribute`

Runs when a guild's data has finished loading.

### OnGuildRemovedAttribute

`class` : `OnEventAttribute`

Runs when the bot leaves a guild. The method receives the guild's ID as a string.

### OnGuildScheduledEventCreatedAttribute

`class` : `OnEventAttribute`

Runs when a scheduled event is created.

### OnGuildScheduledEventDeletedAttribute

`class` : `OnEventAttribute`

Runs when a scheduled event is deleted.

### OnGuildScheduledEventUpdatedAttribute

`class` : `OnEventAttribute`

Runs when a scheduled event changes.

### OnGuildUpdatedAttribute

`class` : `OnEventAttribute`

Runs when a guild's settings change.

### OnInviteCreatedAttribute

`class` : `OnEventAttribute`

Runs when an invite is created.

### OnInviteDeletedAttribute

`class` : `OnEventAttribute`

Runs when an invite is deleted.

### OnMemberJoinedAttribute

`class` : `OnEventAttribute`

Runs when a member joins a guild.

### OnMemberLeftAttribute

`class` : `OnEventAttribute`

Runs when a member leaves a guild.

### OnMemberUpdatedAttribute

`class` : `OnEventAttribute`

Runs when a member changes.

### OnMessageCreatedAttribute

`class` : `OnEventAttribute`

Runs when a message is sent.

### OnMessageDeletedAttribute

`class` : `OnEventAttribute`

Runs when a message is deleted.

### OnMessagesBulkDeletedAttribute

`class` : `OnEventAttribute`

Runs when many messages are deleted at once.

### OnMessageUpdatedAttribute

`class` : `OnEventAttribute`

Runs when a message is edited.

### OnPollVoteAddedAttribute

`class` : `OnEventAttribute`

Runs when someone votes on a poll.

### OnPollVoteRemovedAttribute

`class` : `OnEventAttribute`

Runs when someone removes their poll vote.

### OnPresenceUpdatedAttribute

`class` : `OnEventAttribute`

Runs when someone's online status or activity changes.

### OnReactionAddedAttribute

`class` : `OnEventAttribute`

Runs when a reaction is added.

### OnReactionRemovedAttribute

`class` : `OnEventAttribute`

Runs when a reaction is removed.

### OnRoleCreatedAttribute

`class` : `OnEventAttribute`

Runs when a role is created.

### OnRoleDeletedAttribute

`class` : `OnEventAttribute`

Runs when a role is deleted.

### OnRoleUpdatedAttribute

`class` : `OnEventAttribute`

Runs when a role changes.

### OnSessionResumedAttribute

`class` : `OnEventAttribute`

Runs when the bot picks up its session again after a brief disconnect.

### OnThreadCreatedAttribute

`class` : `OnEventAttribute`

Runs when a thread is created.

### OnThreadDeletedAttribute

`class` : `OnEventAttribute`

Runs when a thread is deleted.

### OnThreadMembersUpdatedAttribute

`class` : `OnEventAttribute`

Runs when people join or leave a thread.

### OnThreadUpdatedAttribute

`class` : `OnEventAttribute`

Runs when a thread changes, such as being archived.

### OnTypingStartedAttribute

`class` : `OnEventAttribute`

Runs when someone starts typing.

### OnVoiceStateUpdatedAttribute

`class` : `OnEventAttribute`

Runs when someone joins, leaves or changes state in a voice channel.

### RequireBotPermissionsAttribute

`class` : `CheckAttribute`

Requires the bot to have these permissions where the handler is used.

**Constructors**

- `RequireBotPermissionsAttribute(PermissionFlags permissions)` - Requires the bot to have these permissions where the handler is used.

**Properties**

- `PermissionFlags Permissions`

### RequireOwnerAttribute

`class` : `CheckAttribute`

Limits a handler to the bot's owner. For an app owned by a team, this means the team's owner, admins and developers. Read-only team members aren't included.

### RequirePermissionsAttribute

`class` : `Attribute`

Specifies the default Discord permissions required to use a slash command. Sets the default_member_permissions field in the Discord API, which controls command visibility. Commands with this attribute will only be visible to users who have ALL of the specified permissions. Server administrators can override these defaults with guild-specific permission settings.

**Constructors**

- `RequirePermissionsAttribute(PermissionFlags permissions)` - Creates a new RequirePermissionsAttribute with the specified permission flags.

**Properties**

- `PermissionFlags Permissions` - The Discord permissions required to use this command (bitwise OR combination).

### RequireRoleAttribute

`class` : `CheckAttribute`

Requires the user to have at least one of these roles, given by name or ID.

**Constructors**

- `RequireRoleAttribute(params string[] roles)` - Requires the user to have at least one of these roles, given by name or ID.

**Properties**

- `string[] Roles`

### RoleSelectHandlerAttribute

`class` : `ComponentHandlerAttribute`

Marks a method as a handler specifically for role select menu interactions.

**Constructors**

- `RoleSelectHandlerAttribute(string customId, bool prefix = false)`

### RuntimeManifest

`class`

Default runtime manifest implementation for convenience. Generators can populate this.

**Properties**

- `IReadOnlyDictionary<string, AutocompleteHandler> AutocompleteHandlers`
- `IReadOnlyList<ComponentHandler> Components`
- `ApplicationCommandDefinition[] Definitions`
- `IReadOnlyDictionary<string, IReadOnlyDictionary<string, CommandHandler>> Grouped`
- `IReadOnlyDictionary<string, string> HelpIndex`
- `IReadOnlyDictionary<string, IReadOnlyDictionary<string, IReadOnlyDictionary<string, CommandHandler>>> SubGrouped`
- `IReadOnlyDictionary<string, CommandHandler> Ungrouped`

### SelectMenuHandlerAttribute

`class` : `ComponentHandlerAttribute`

Marks a method as a handler specifically for string select menu interactions.

**Constructors**

- `SelectMenuHandlerAttribute(string customId, bool prefix = false)`

### SlashCommandAttribute

`class` : `Attribute`

Marks a method as a slash command handler. Use together with SlashCommandGroupAttribute on the containing class to create grouped subcommands, optionally with SlashCommandSubGroupAttribute for subgrouped subcommands, or apply to a method in any class for a standalone command. Names are normalized to lowercase and must be 1-32 chars of a-z, 0-9, '-', '_'.

**Constructors**

- `SlashCommandAttribute(string name, string? description = null)`

**Properties**

- `string? Description` - Human-readable description (1-100 chars). Optional.
- `string Name` - Command name (ungrouped) or subcommand name (when class has SlashCommandGroupAttribute).

### SlashCommandGroupAttribute

`class` : `Attribute`

Marks a class as a top-level slash command group. All methods in the class annotated with SlashCommandAttribute become subcommands under this group, or under a SlashCommandSubGroupAttribute when applied. Group name is normalized to lowercase and must be 1-32 chars of a-z, 0-9, '-', '_'.

**Constructors**

- `SlashCommandGroupAttribute(string name, string? description = null)`

**Properties**

- `string? Description` - Human-readable group description (1-100 chars). Optional.
- `string Name` - Top-level group name.

### SlashCommandSubGroupAttribute

`class` : `Attribute`

Marks a class as a slash command subcommand group under a top-level command. Requires SlashCommandGroupAttribute on the same class. All methods in the class annotated with SlashCommandAttribute become subcommands under this subgroup. Subgroup name is normalized to lowercase and must be 1-32 chars of a-z, 0-9, '-', '_'.

**Constructors**

- `SlashCommandSubGroupAttribute(string name, string? description = null)`

**Properties**

- `string? Description` - Human-readable subgroup description (1-100 chars). Optional.
- `string Name` - Subcommand group name.

### UserContextMenuAttribute

`class` : `Attribute`

**Constructors**

- `UserContextMenuAttribute(string name)`

**Properties**

- `string Name`

### UserInstallableAttribute

`class` : `Attribute`

Lets people install the command to their own account and use it anywhere, including servers the bot isn't in and private DMs. Enable User Install for your app in the Developer Portal too. Applies to global commands. Use on a method, or on a command group class.

### UserSelectHandlerAttribute

`class` : `ComponentHandlerAttribute`

Marks a method as a handler specifically for user select menu interactions.

**Constructors**

- `UserSelectHandlerAttribute(string customId, bool prefix = false)`

---

## SimpleDiscordNet.Context

### DiscordContext

`static class`

Ambient access to cached Discord data for the currently running bot instance. Consumers can read Guilds/Channels/Members/Users anywhere in their application. Supports both snapshot-based access (backward compatible) and live observable collections for UI binding.

**Properties**

- `static DiscordUser? BotUser` - The bot's own user object. Use this to check if a user/member is the bot itself.
- `static IReadOnlyList<DiscordChannel> Categories` - All category channels
- `static IReadOnlyList<DiscordChannel> Channels` - All channels known to the bot (each channel has guild context via the Guild property)
- `static DiscordGuild? Guild` - If the bot is in exactly one guild, returns that guild. Otherwise returns null. Useful for single-guild bots to avoid passing guild IDs everywhere.
- `static IReadOnlyList<DiscordGuild> Guilds` - All guilds known to the bot
- `static IEnumerable<DiscordChannel> LiveChannels` - Gets all live channels flattened into a single enumerable. For UI binding to a specific guild's channels, use GetLiveChannelsForGuild(guildId) instead for better performance and automatic updates.
- `static ObservableConcurrentDictionary<ulong, DiscordGuild>? LiveGuilds` - Gets the live observable dictionary of guilds. Changes to this collection automatically raise INotifyCollectionChanged events, making it suitable for UI binding.
- `static IEnumerable<DiscordMember> LiveMembers` - Gets all live members flattened into a single enumerable. For UI binding to a specific guild's members, use GetLiveMembersForGuild(guildId) instead for better performance and automatic updates.
- `static IReadOnlyList<DiscordMember> Members` - All members known to the bot (each member has guild context via the Guild property)
- `static IDiscordContextOperations Operations` - Safe bot operations for messaging and read-only access. Does not expose lifecycle or configuration methods.
- `static IReadOnlyList<DiscordRole> Roles` - All roles known to the bot (each role has guild context via the Guild property)
- `static IReadOnlyList<DiscordChannel> TextChannels` - All text channels (excludes categories, threads, and voice)
- `static IReadOnlyList<DiscordChannel> Threads` - All thread channels
- `static IReadOnlyList<DiscordUser> Users` - All distinct users known to the bot (each user has Guilds[] property with all mutual guilds)
- `static IReadOnlyList<DiscordChannel> VoiceChannels` - All voice channels

**Methods**

- `static IReadOnlyList<DiscordChannel> GetCategoriesInGuild(ulong guildId)` - Get all category channels in a specific guild
- `static DiscordChannel? GetChannel(ulong channelId)` - Find a specific channel by ID (ulong), including DM channels.
- `static IReadOnlyList<DiscordChannel> GetChannelsInCategory(ulong categoryId)` - Get all channels within a specific category
- `static IReadOnlyList<DiscordChannel> GetChannelsInGuild(ulong guildId)` - Get all channels in a specific guild.
- `static DiscordGuild? GetGuild(string guildId)` - Find a specific guild by ID (string - parses to ulong).
- `static DiscordGuild? GetGuild(ulong guildId)` - Find a specific guild by ID (ulong).
- `static DiscordGuild? GetGuild(ReadOnlySpan<char> guildId)` - Find a specific guild by ID (ReadOnlySpan<char> - parses to ulong)
- `static ObservableConcurrentList<DiscordChannel>? GetLiveChannelsForGuild(ulong guildId)` - Gets the live observable list of channels for a specific guild. This list automatically updates when channels are added, removed, or modified, raising INotifyCollectionChanged events. Returns null if the guild has no cached channels.
- `static ObservableConcurrentList<DiscordMember>? GetLiveMembersForGuild(ulong guildId)` - Gets the live observable list of members for a specific guild. This list automatically updates when members join, leave, or are modified, raising INotifyCollectionChanged events. Returns null if the guild has no cached members.
- `static DiscordMember? GetMember(ulong guildId, ulong userId)` - Find a specific member by guild ID and user ID.
- `static IReadOnlyList<DiscordMember> GetMembersInGuild(ulong guildId)` - Get all members in a specific guild.
- `static DiscordRole? GetRole(ulong roleId)` - Find a specific role by ID.
- `static IReadOnlyList<DiscordRole> GetRolesInGuild(ulong guildId)` - Get all roles in a specific guild.

### IDiscordContextOperations

`interface`

Safe subset of bot operations available through DiscordContext. Only includes messaging and read-only operations - no lifecycle or configuration methods.

**Methods**

- `Task AddRoleToMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)` - Adds a role to a guild member.
- `Task AddRoleToMemberAsync(ulong guildId, ulong userId, ulong roleId, CancellationToken ct = default)`
- `Task BanMemberAsync(string guildId, string userId, int? deleteMessageDays = null, CancellationToken ct = default, string? reason = null)` - Bans a user from the guild.
- `Task<BulkBanResult?> BulkBanAsync(ulong guildId, IEnumerable<ulong> userIds, int? deleteMessageSeconds = null, CancellationToken ct = default, string? reason = null)` - Bans up to 200 users at once.
- `Task BulkDeleteMessagesAsync(string channelId, string[] messageIds, CancellationToken ct = default)` - Bulk deletes multiple messages (2-100 messages, must be less than 14 days old).
- `Task<DiscordChannel?> CreateChannelAsync(ulong guildId, string name, ChannelType type, string? parentId = null, ChannelPermissionOverwrite[]? permissionOverwrites = null, CancellationToken ct = default)` - Creates a new channel in a guild.
- `Task<DiscordMessage?> CreateForumPostAsync(ulong channelId, string title, MessageBuilder message, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Creates a post in a forum or media channel.
- `Task<DiscordChannel?> CreateThreadAsync(ulong channelId, string name, bool isPrivate = false, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Creates a thread without a starting message.
- `Task<DiscordChannel?> CreateThreadFromMessageAsync(ulong channelId, ulong messageId, string name, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Starts a thread from a message.
- `Task DeleteChannelAsync(ulong channelId, CancellationToken ct = default)` - Deletes a channel.
- `Task DeleteChannelPermissionAsync(string channelId, string overwriteId, CancellationToken ct = default)` - Deletes a channel permission overwrite.
- `Task DeleteMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Deletes a message from a channel.
- `Task<DiscordMessage?> EndPollAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Ends a poll early.
- `Task<DiscordMessage?> ForwardMessageAsync(ulong toChannelId, ulong fromChannelId, ulong messageId, CancellationToken ct = default)` - Forwards a message to another channel.
- `Task<IEnumerable<DiscordChannel>> GetActiveThreadsAsync(ulong guildId, CancellationToken ct = default)` - Gets a guild's active threads.
- `Task<IEnumerable<DiscordChannel>> GetArchivedThreadsAsync(ulong channelId, bool isPrivate = false, CancellationToken ct = default)` - Gets a channel's archived threads.
- `Task<DiscordGuild?> GetGuildAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves a guild by its id.
- `Task<DiscordGuild?> GetGuildAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)`
- `Task<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all channels for a guild.
- `Task<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)`
- `Task<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(DiscordGuild guild, CancellationToken ct = default, bool useCache = true)`
- `Task<IEnumerable<DiscordRole>> GetGuildRolesAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all roles for a guild.
- `Task<IEnumerable<DiscordRole>> GetGuildRolesAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)`
- `Task<IEnumerable<DiscordRole>> GetGuildRolesAsync(DiscordGuild guild, CancellationToken ct = default, bool useCache = true)`
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(string channelId, int limit = 50, string? before = null, string? after = null, CancellationToken ct = default)` - Gets recent messages from a channel (up to 100).
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(ulong channelId, int limit = 50, ulong? before = null, ulong? after = null, CancellationToken ct = default)`
- `Task<IEnumerable<DiscordUser>> GetPollVotersAsync(ulong channelId, ulong messageId, int answerId, CancellationToken ct = default)` - Gets everyone who voted for a poll answer.
- `Task KickMemberAsync(string guildId, string userId, CancellationToken ct = default, string? reason = null)` - Kicks a member from the guild.
- `Task KickMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default, string? reason = null)`
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(string guildId, int limit = 1000, string? after = null, CancellationToken ct = default)` - Lists members of a guild with pagination support.
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(ulong guildId, int limit = 1000, string? after = null, CancellationToken ct = default)`
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(DiscordGuild guild, int limit = 1000, string? after = null, CancellationToken ct = default)`
- `Task<DiscordChannel?> ModifyChannelAsync(ulong channelId, string? name = null, string? parentId = null, int? position = null, string? topic = null, bool? nsfw = null, int? bitrate = null, int? userLimit = null, int? rateLimitPerUser = null, CancellationToken ct = default)` - Modifies a channel (name, parent category, position, topic, nsfw, etc.).
- `Task<DiscordUser?> ModifyCurrentUserAsync(string? username = null, string? avatarBase64 = null, CancellationToken ct = default)` - Modifies the bot's own username and/or avatar.
- `Task MuteMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Mutes a guild member in voice channels.
- `Task MuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)`
- `Task PinMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Pins a message in a channel.
- `Task RemoveRoleFromMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)` - Removes a role from a guild member.
- `Task RemoveRoleFromMemberAsync(ulong guildId, ulong userId, ulong roleId, CancellationToken ct = default)`
- `Task RemoveTimeoutMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Removes a timeout from a guild member.
- `Task RemoveTimeoutMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)`
- `Task<IEnumerable<DiscordMember>> SearchMembersAsync(ulong guildId, string query, int limit = 100, CancellationToken ct = default)` - Finds members whose username or nickname starts with the query.
- `Task<IEnumerable<DiscordMessage>> SearchMessagesAsync(ulong guildId, string content, int limit = 25, CancellationToken ct = default)` - Searches a guild's messages.
- `Task<DiscordMessage?> SendAttachmentAsync(string channelId, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a message with a single file attachment to the specified channel.
- `Task<DiscordMessage?> SendAttachmentAsync(ulong channelId, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = null, CancellationToken ct = default)`
- `Task<DiscordMessage?> SendAttachmentAsync(DiscordChannel channel, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = null, CancellationToken ct = default)`
- `Task<DiscordMessage?> SendDMAsync(string userId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a direct message to a user by creating a DM channel and sending a message.
- `Task<DiscordMessage?> SendDMAsync(ulong userId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)`
- `Task<DiscordMessage?> SendMessageAsync(string channelId, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(ulong channelId, MessageBuilder builder, CancellationToken ct = default)`
- `Task<DiscordMessage?> SendMessageAsync(DiscordChannel channel, MessageBuilder builder, CancellationToken ct = default)`
- `Task<DiscordMessage?> SendMessageAsync(string channelId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a simple text message to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(ulong channelId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)`
- `Task<DiscordMessage?> SendMessageAsync(DiscordChannel channel, string content, EmbedBuilder? embed = null, CancellationToken ct = default)`
- `Task SetChannelPermissionAsync(string channelId, string targetId, int type, ulong allow, ulong deny, CancellationToken ct = default)` - Sets or updates a channel permission overwrite for a role or member.
- `Task TimeoutMemberAsync(string guildId, string userId, TimeSpan duration, CancellationToken ct = default)` - Timeouts a guild member for a specified duration.
- `Task TimeoutMemberAsync(ulong guildId, ulong userId, TimeSpan duration, CancellationToken ct = default)`
- `Task UnmuteMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Unmutes a guild member in voice channels.
- `Task UnmuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)`
- `Task UnpinMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Unpins a message.

---

## SimpleDiscordNet.Entities

### Attachment

`class`

Represents a message attachment (file, image, etc.)

**Properties**

- `string? Content_Type`
- `string? Description`
- `bool? Ephemeral`
- `string Filename`
- `int? Height`
- `string Id`
- `string? Proxy_Url`
- `int Size`
- `string Url`
- `int? Width`

### AuditLogAction

`enum`

Discord audit log action types.

Values: `GuildUpdate`, `ChannelCreate`, `ChannelUpdate`, `ChannelDelete`, `ChannelOverwriteCreate`, `ChannelOverwriteUpdate`, `ChannelOverwriteDelete`, `MemberKick`, `MemberPrune`, `MemberBanAdd`, `MemberBanRemove`, `MemberUpdate`, `MemberRoleUpdate`, `MemberMove`, `MemberDisconnect`, `BotAdd`, `RoleCreate`, `RoleUpdate`, `RoleDelete`, `InviteCreate`, `InviteUpdate`, `InviteDelete`, `WebhookCreate`, `WebhookUpdate`, `WebhookDelete`, `EmojiCreate`, `EmojiUpdate`, `EmojiDelete`, `MessageDelete`, `MessageBulkDelete`, `MessagePin`, `MessageUnpin`, `IntegrationCreate`, `IntegrationUpdate`, `IntegrationDelete`, `StageInstanceCreate`, `StageInstanceUpdate`, `StageInstanceDelete`, `StickerCreate`, `StickerUpdate`, `StickerDelete`, `GuildScheduledEventCreate`, `GuildScheduledEventUpdate`, `GuildScheduledEventDelete`, `ThreadCreate`, `ThreadUpdate`, `ThreadDelete`, `AutoModerationRuleCreate`, `AutoModerationRuleUpdate`, `AutoModerationRuleDelete`, `AutoModerationBlockMessage`, `AutoModerationFlagToChannel`, `AutoModerationUserCommunicationDisabled`

### AuditLogChange

`class`

Represents a change to an entity in an audit log entry.

**Properties**

- `string key` - Name of audit log change key
- `JsonElement? new_value` - New value of the key
- `JsonElement? old_value` - Old value of the key

### AuditLogOptions

`class`

Optional audit log data for certain action types.

**Properties**

- `string? channel_id` - Channel in which the entities were targeted
- `int? count` - Number of entities that were targeted
- `int? delete_member_days` - Number of days after which inactive members were kicked
- `string? id` - ID of the overwritten entity
- `int? members_removed` - Number of members removed by the prune
- `string? message_id` - ID of the message that was targeted
- `string? role_name` - Name of the role
- `string? type` - Type of overwritten entity (role or member)

### BulkBanResult

`class`

The outcome of a bulk ban.

**Properties**

- `ulong[] Banned_Users` - Users who were banned.
- `ulong[] Failed_Users` - Users who couldn't be banned.

### ChannelPermissionOverwrite

`class`

**Properties**

- `ulong Allow` - Permission bitset for allowed permissions
- `ulong Deny` - Permission bitset for denied permissions
- `ulong Id`
- `bool IsMember` - Returns true if this overwriting is for a member (Type = 1)
- `bool IsRole` - Returns true if this overwriting is for a role (Type = 0)
- `int Type` - 0 = role, 1 = member

**Methods**

- `bool HasAllow(PermissionFlags permission)` - Checks if a specific permission is explicitly allowed
- `bool HasDeny(PermissionFlags permission)` - Checks if a specific permission is explicitly denied

### ChannelType

`enum`

Discord channel types

Values: `GuildText`, `DM`, `GuildVoice`, `GroupDM`, `GuildCategory`, `GuildAnnouncement`, `AnnouncementThread`, `PublicThread`, `PrivateThread`, `GuildStageVoice`, `GuildDirectory`, `GuildForum`, `GuildMedia`

### DiscordAuditLog

`class`

Represents the full audit log response from Discord API. Contains audit log entries and associated users/resources.

**Properties**

- `DiscordAuditLogEntry[] audit_log_entries` - List of audit log entries
- `JsonElement[]? guild_scheduled_events` - List of guild scheduled events found in the audit log
- `JsonElement[]? integrations` - List of integrations found in the audit log
- `DiscordChannel[]? threads` - List of threads found in the audit log
- `DiscordUser[]? users` - List of users found in the audit log
- `JsonElement[]? webhooks` - List of webhooks found in the audit log

### DiscordAuditLogEntry

`class`

Represents a Discord audit log entry. Audit logs track administrative actions in a guild.

**Properties**

- `int action_type` - Type of action that occurred
- `AuditLogChange[]? changes` - Changes made to the target
- `string id` - ID of the entry
- `AuditLogOptions? options` - Additional info for certain action types
- `string? reason` - Reason for the change (0-512 characters)
- `string? target_id` - ID of the affected entity (channel, user, role, etc.)
- `string? user_id` - User ID who made the changes

### DiscordAutoModerationRule

`class`

**Properties**

- `string Creator_Id`
- `bool? Enabled`
- `int? Event_Type`
- `string[]? Exempt_Channels`
- `string[]? Exempt_Roles`
- `string Guild_Id`
- `string Id`
- `string Name`
- `int? Trigger_Type`

### DiscordBan

`class`

Represents a Discord guild ban. Contains information about a banned user and the reason for the ban.

**Properties**

- `string? reason` - The reason for the ban (0-512 characters, or null if no reason provided).
- `DiscordUser user` - The banned user.

### DiscordChannel

`class`

**Properties**

- `ulong[]? Applied_Tags` - The IDs of the tags applied to a forum post.
- `ForumTag[]? Available_Tags` - The tags available in a forum or media channel.
- `ChannelType ChannelType` - Gets the channel type as an enum
- `int? Flags` - Discord's channel flags as a bitfield.
- `DiscordGuild? Guild` - The guild this channel belongs to. Null for DM channels.
- `ulong? Guild_Id`
- `bool HasParent` - Returns true if this channel is in a category (has Parent_Id)
- `ulong Id`
- `bool IsCategory` - Returns true if this channel is a category (Type = 4)
- `bool IsForum` - Returns true for forum and media channels, where messages are posted as threads
- `bool IsObfuscated` - True when the bot can't view this channel, so Discord hid its details. Only the ID, type, position and parent are reliable, and the name is a placeholder. A ChannelUpdated event delivers the full channel if the bot gains access.
- `bool IsTextChannel` - Returns true if this channel is a text channel (Type = 0)
- `bool IsThread` - Returns true if this channel is a thread (Types 10, 11, 12)
- `bool IsVoiceChannel` - Returns true if this channel is a voice channel (Type = 2)
- `string Name`
- `ulong? Owner_Id` - The user who created this thread. Null for other channels.
- `ulong? Parent_Id`
- `ChannelPermissionOverwrite[]? Permission_Overwrites`
- `ThreadMetadata? Thread_Metadata` - Thread-specific details such as whether it's archived. Null for other channels.
- `int Type`

**Methods**

- `Task AddPermissionAsync(ulong targetId, PermissionFlags permission, bool isRole = true, CancellationToken ct = default)` - Adds a single permission for a specific role or member. This adds the permission to the allow list without affecting other permissions.
- `Task BulkDeleteMessagesAsync(int count, CancellationToken ct = default)` - Bulk deletes the most recent messages in this channel (2-100 messages, must be less than 14 days old).
- `Task<DiscordMessage?> CreateForumPostAsync(string title, MessageBuilder message, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Creates a post in this forum or media channel. The returned message's ChannelId is the new post's thread.
- `Task<DiscordChannel?> CreateThreadAsync(string name, bool isPrivate = false, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Creates a thread in this channel without a starting message.
- `Task DeleteAsync(CancellationToken ct = default)` - Deletes this channel.
- `Task DeletePermissionOverwriteAsync(ulong targetId, CancellationToken ct = default)` - Deletes all permission overwrites for a specific role or member. This resets the target to use default/inherited permissions.
- `Task DenyPermissionAsync(ulong targetId, PermissionFlags permission, bool isRole = true, CancellationToken ct = default)` - Denies a single permission for a specific role or member. This explicitly denies the permission, overriding any role-based allows.
- `Task<IEnumerable<DiscordChannel>> GetArchivedThreadsAsync(bool isPrivate = false, CancellationToken ct = default)` - Gets this channel's archived threads.
- `IEnumerable<ChannelPermissionOverwrite> GetMemberOverwrites()` - Gets all member permission overwrites
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(int limit, string? before = null, string? after = null, CancellationToken ct = default)` - Gets recent messages from this channel (up to 100).
- `ChannelPermissionOverwrite? GetOverwrite(ulong id)` - Gets the permission overwrite for a specific role or member ID, or null if not found
- `IEnumerable<ChannelPermissionOverwrite> GetRoleOverwrites()` - Gets all role permission overwrites
- `Task ModifyPermissionsAsync(ulong targetId, PermissionFlags? allow = null, PermissionFlags? deny = null, bool isRole = true, CancellationToken ct = default)` - Modifies channel permissions for a specific role or member. This sets explicit allow and deny permissions. Use bitwise OR to combine multiple permissions.
- `Task<DiscordChannel?> MoveAsync(string? parentId = null, int? position = null, CancellationToken ct = default)` - Moves this channel to a different category or changes its position.
- `Task RemovePermissionAsync(ulong targetId, PermissionFlags permission, bool isRole = true, CancellationToken ct = default)` - Removes a single permission for a specific role or member. This removes the permission from both allow and deny lists, returning it to the default/inherited state.
- `Task<DiscordMessage?> ReplyAsync(string messageId, string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a reply to a message in this channel.
- `Task<DiscordMessage?> SendMessageAsync(MessageBuilder builder, CancellationToken ct = default)` - Sends a message to this channel using a MessageBuilder.
- `Task<DiscordMessage?> SendMessageAsync(string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a message to this channel.
- `Task<DiscordChannel?> SetBitrateAsync(int bitrate, CancellationToken ct = default)` - Sets the bitrate for voice channels (in bits per second, min 8000).
- `Task<DiscordChannel?> SetNameAsync(string name, CancellationToken ct = default)` - Sets the channel name.
- `Task<DiscordChannel?> SetNsfwAsync(bool nsfw, CancellationToken ct = default)` - Sets the NSFW flag for this channel.
- `Task<DiscordChannel?> SetSlowmodeAsync(int rateLimitPerUser, CancellationToken ct = default)` - Sets the slowmode rate limit (seconds between messages, 0-21600).
- `Task<DiscordChannel?> SetTopicAsync(string topic, CancellationToken ct = default)` - Sets the channel topic (text channels only).
- `Task<DiscordChannel?> SetUserLimitAsync(int userLimit, CancellationToken ct = default)` - Sets the user limit for voice channels (0 = unlimited).

### DiscordEmoji

`class`

Represents a Discord emoji (custom or standard Unicode emoji).

**Properties**

- `bool? Animated` - Whether this emoji is animated
- `bool? Available` - Whether this emoji can be used (may be false due to loss of Server Boosts)
- `string? Id` - Emoji ID (null for standard Unicode emoji)
- `bool IsCustom` - Returns true if this is a custom emoji (has an ID)
- `bool IsUnicode` - Returns true if this is a standard Unicode emoji (no ID)
- `bool? Managed` - Whether this emoji is managed by an integration
- `string? Name` - Emoji name (or Unicode character for standard emoji)
- `bool? Require_Colons` - Whether this emoji must be wrapped in colons
- `string[]? Roles` - Roles allowed to use this emoji (for custom emoji)
- `DiscordUser? User` - User that created this emoji

**Methods**

- `static DiscordEmoji Custom(string name, string id, bool animated = false)` - Creates an Emoji from a custom emoji ID and name.
- `string GetReactionFormat()` - Gets the reaction format for API calls. For Unicode: "👍" For custom: "emoji_name:emoji_id"
- `static DiscordEmoji Unicode(string unicodeCharacter)` - Creates an Emoji from a Unicode character.

### DiscordGuild

`class`

**Properties**

- `ulong? Afk_Channel_Id` - ID of AFK channel
- `int? Afk_Timeout` - AFK timeout in seconds
- `string? Banner` - Banner hash
- `IReadOnlyList<DiscordChannel> Channels` - Gets all channels in this guild from cache. Returns an empty list if no channels are cached.
- `int? Default_Message_Notifications` - Default message notification level
- `string? Description` - Description of the guild
- `string? Discovery_Splash` - Discovery splash hash
- `DiscordEmoji[]? Emojis` - Custom guild emojis
- `int? Explicit_Content_Filter` - Explicit content filter level
- `string[]? Features` - Enabled guild features
- `string? Icon` - Icon hash
- `ulong Id`
- `bool IsCommunity` - Returns true if this is a Community guild.
- `bool IsPartnered` - Returns true if this guild is partnered.
- `bool IsVerified` - Returns true if this guild is verified.
- `int? Max_Members` - Maximum number of members for the guild
- `int? Max_Presences` - Maximum number of presences for the guild
- `int? Member_Count` - Total number of members in the guild
- `IReadOnlyList<DiscordMember> Members` - Gets all members in this guild from cache. Returns an empty list if no members are cached.
- `int? Mfa_Level` - Required MFA level for the guild
- `string Name`
- `int? Nsfw_Level` - NSFW level
- `ulong? Owner_Id` - ID of owner
- `string? Preferred_Locale` - Preferred locale of the guild
- `bool? Premium_Progress_Bar_Enabled` - Whether the guild has the boost progress bar enabled
- `int? Premium_Subscription_Count` - Number of boosts this guild has
- `int? Premium_Tier` - Premium tier (Server Boost level)
- `ulong? Public_Updates_Channel_Id` - Public updates channel ID
- `DiscordRole[]? Roles` - Roles in the guild
- `ulong? Rules_Channel_Id` - Rules channel ID
- `string? Splash` - Splash hash
- `int? System_Channel_Flags` - System channel flags
- `ulong? System_Channel_Id` - System channel ID
- `string? Vanity_Url_Code` - Vanity URL code
- `int? Verification_Level` - Verification level required for the guild

**Methods**

- `Task<BulkBanResult?> BulkBanAsync(IEnumerable<ulong> userIds, int? deleteMessageSeconds = null, CancellationToken ct = default, string? reason = null)` - Bans up to 200 users at once. Requires the Ban Members and Manage Guild permissions.
- `Task<DiscordChannel?> CreateCategoryAsync(string name, CancellationToken ct = default)` - Creates a new category in this guild.
- `Task<DiscordChannel?> CreateChannelAsync(string name, ChannelType type, DiscordChannel? parent = null, ChannelPermissionOverwrite[]? permissionOverwrites = null, CancellationToken ct = default)` - Creates a new channel in this guild.
- `Task<IEnumerable<DiscordChannel>> GetActiveThreadsAsync(CancellationToken ct = default)` - Gets this guild's active threads.
- `string? GetBannerUrl(int size = 1024, string format = "png")` - Gets the guild's banner URL. Returns null if no banner.
- `string? GetIconUrl(int size = 256, string format = "png")` - Gets the guild's icon URL. Returns null if no icon.
- `string? GetSplashUrl(int size = 1024, string format = "png")` - Gets the guild's splash URL. Returns null if no splash.
- `bool HasFeature(string feature)` - Checks if the guild has a specific feature enabled. Example features: "COMMUNITY", "VERIFIED", "PARTNERED", "ANIMATED_ICON", "BANNER", etc.
- `Task<IEnumerable<DiscordMember>> SearchMembersAsync(string query, int limit = 100, CancellationToken ct = default)` - Finds members whose username or nickname starts with the query.
- `Task<IEnumerable<DiscordMessage>> SearchMessagesAsync(string content, int limit = 25, CancellationToken ct = default)` - Searches this guild's messages. Needs the Read Message History permission and the Message Content intent.

### DiscordInvite

`class`

**Properties**

- `int? Approximate_Member_Count`
- `int? Approximate_Presence_Count`
- `DiscordChannel? Channel`
- `string Code`
- `DateTimeOffset? Expires_At`
- `DiscordGuild? Guild`
- `DiscordUser? Inviter`
- `int? Target_Type`
- `DiscordUser? Target_User`

### DiscordMember

`class`

**Properties**

- `string? Avatar` - Guild-specific avatar hash
- `string? Communication_Disabled_Until` - When the user's timeout will expire (ISO8601 timestamp). Null if not timed out.
- `bool? Deaf` - Whether the user is deafened in voice channels
- `string DisplayName` - Gets the member's display name (nickname if set, otherwise user's display name).
- `int? Flags` - Member flags (bit set)
- `DiscordGuild Guild` - The guild this member belongs to. Note: Populated after deserialization as Discord's member API doesn't include guild in JSON.
- `bool IsBot` - Returns true if this member's user is a bot account.
- `bool IsCurrentBot` - Returns true if this member is the currently running bot (checks against DiscordContext.BotUser). Use this to ignore the bot's own actions/events.
- `bool IsTimedOut` - Checks if the member is currently timed out.
- `string? Joined_At` - When the user joined the guild (ISO8601 timestamp)
- `bool? Mute` - Whether the user is muted in voice channels
- `string? Nick`
- `bool? Pending` - Whether the user has not yet passed the guild's Membership Screening requirements
- `ulong? Permissions` - Total permissions of the member in the channel (for interaction contexts)
- `string? Premium_Since` - When the user started boosting the guild (ISO8601 timestamp)
- `ulong[] Roles`
- `DiscordUser User`

**Methods**

- `Task AddChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Adds a channel permission for this member.
- `Task AddRoleAsync(ulong roleId, CancellationToken ct = default)` - Adds a role to this member.
- `Task BanAsync(int? deleteMessageDays = null, CancellationToken ct = default, string? reason = null)` - Bans this member from the guild.
- `Task DeleteChannelPermissionOverwriteAsync(DiscordChannel channel, CancellationToken ct = default)` - Deletes all channel permission overwrites for this member.
- `Task DenyChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Denies a channel permission for this member.
- `string? GetEffectiveAvatarUrl(int size = 256, string format = "png")` - Gets the effective avatar URL (guild avatar if available, otherwise user avatar).
- `string? GetGuildAvatarUrl(int size = 256, string format = "png")` - Gets the member's guild-specific avatar URL. Returns null if no guild avatar.
- `bool HasPermission(PermissionFlags permission)` - Checks if the member has a specific permission (for interaction contexts).
- `bool HasRole(ulong roleId)` - Checks if this member has a specific role.
- `Task KickAsync(CancellationToken ct = default, string? reason = null)` - Kicks this member from the guild.
- `Task ModifyChannelPermissionsAsync(DiscordChannel channel, PermissionFlags? allow = null, PermissionFlags? deny = null, CancellationToken ct = default)` - Modifies channel permissions for this member.
- `Task MuteAsync(CancellationToken ct = default)` - Mutes this member in voice channels.
- `Task RemoveChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Removes a channel permission for this member.
- `Task RemoveRoleAsync(ulong roleId, CancellationToken ct = default)` - Removes a role from this member.
- `Task RemoveTimeoutAsync(CancellationToken ct = default)` - Removes the timeout from this member.
- `Task TimeoutAsync(TimeSpan duration, CancellationToken ct = default)` - Times out this member for a duration.
- `Task UnmuteAsync(CancellationToken ct = default)` - Unmutes this member in voice channels.

### DiscordMessage

`class`

Represents a Discord message.

**Properties**

- `Attachment[]? Attachments`
- `DiscordUser Author`
- `ulong ChannelId`
- `string Content`
- `DateTimeOffset? Edited_Timestamp`
- `Embed[]? Embeds`
- `ulong? GuildId`
- `ulong Id`
- `bool Mention_Everyone`
- `ulong[]? Mention_Roles`
- `DiscordUser[]? Mentions`
- `bool Pinned`
- `DiscordPoll? Poll` - The poll on this message, if any. Messages fetched through REST include this.
- `Reaction[]? Reactions`
- `DateTimeOffset? Timestamp`
- `bool Tts`
- `int Type`

**Methods**

- `Task<DiscordChannel?> CreateThreadAsync(string name, int? autoArchiveMinutes = null, CancellationToken ct = default)` - Starts a thread from this message.
- `Task DeleteAsync(CancellationToken ct = default)` - Deletes this message.
- `Task<DiscordMessage?> EndPollAsync(CancellationToken ct = default)` - Ends this message's poll early and returns the updated message.
- `Task<DiscordMessage?> ForwardAsync(ulong toChannelId, CancellationToken ct = default)` - Forwards this message to another channel. The bot must be able to read the message.
- `Task<IEnumerable<DiscordUser>> GetPollVotersAsync(int answerId, CancellationToken ct = default)` - Gets everyone who voted for a poll answer.
- `Task PinAsync(CancellationToken ct = default)` - Pins this message in its channel.
- `Task UnpinAsync(CancellationToken ct = default)` - Unpins this message from its channel.

### DiscordPoll

`class`

A poll attached to a message.

**Properties**

- `bool Allow_Multiselect`
- `PollAnswer[] Answers`
- `DateTimeOffset? Expiry` - When the poll ends.
- `PollMedia Question`
- `PollResults? Results` - Vote counts. Null when Discord didn't include them, which means unknown rather than no votes.

### DiscordRole

`class`

**Properties**

- `int Color`
- `DiscordGuild Guild` - The guild this role belongs to. Note: Populated after deserialization as Discord's role API doesn't include guild in JSON.
- `ulong Id`
- `bool IsAdministrator` - Returns true if this role has Administrator permission (grants all permissions)
- `string Name`
- `ulong Permissions`
- `int Position`

**Methods**

- `Task AddChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Adds a channel permission for this role.
- `Task DeleteChannelPermissionOverwriteAsync(DiscordChannel channel, CancellationToken ct = default)` - Deletes all channel permission overwrites for this role.
- `Task DenyChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Denies a channel permission for this role.
- `bool HasPermission(PermissionFlags permission)` - Checks if this role has a specific permission
- `Task ModifyChannelPermissionsAsync(DiscordChannel channel, PermissionFlags? allow = null, PermissionFlags? deny = null, CancellationToken ct = default)` - Modifies channel permissions for this role.
- `Task RemoveChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission, CancellationToken ct = default)` - Removes a channel permission for this role.

### DiscordScheduledEvent

`class`

**Properties**

- `string? Channel_Id`
- `DiscordUser? Creator`
- `string? Creator_Id`
- `string? Description`
- `string? Entity_Id`
- `int? Entity_Type`
- `string Guild_Id`
- `string Id`
- `string? Image`
- `string Name`
- `int? Privacy_Level`
- `DateTimeOffset? Scheduled_End_Time`
- `DateTimeOffset? Scheduled_Start_Time`
- `int? Status`
- `int? User_Count`

### DiscordStageInstance

`class`

**Properties**

- `string Channel_Id`
- `bool? Discoverable_Disabled`
- `string Guild_Id`
- `string? Guild_Scheduled_Event_Id`
- `string Id`
- `int? Privacy_Level`
- `string Topic`

### DiscordSticker

`class`

**Properties**

- `string? Asset`
- `bool? Available`
- `string? Description`
- `int? Format_Type`
- `string? Guild_Id`
- `string Id`
- `string Name`
- `string? Pack_Id`
- `int? Sort_Value`
- `string? Tags`
- `int? Type`
- `DiscordUser? User`

### DiscordUser

`class`

**Properties**

- `int? Accent_Color` - User's banner color (as integer)
- `string? Avatar` - User's avatar hash
- `string? Banner` - User's banner hash
- `bool? Bot` - Whether the user is a bot
- `DateTimeOffset CreatedAt` - When this account was created, read from the timestamp inside its ID.
- `UInt16 Discriminator` - User's 4-digit discriminator (deprecated by Discord, may be 0 for new usernames)
- `string DisplayName` - Gets the display name to show for this user (global_name if available, otherwise username).
- `string FullUsername` - Gets the full username with discriminator if available (e.g., "Username#1234" or just "Username").
- `string? Global_Name` - User's display name (new username system)
- `DiscordGuild[] Guilds` - All guilds the bot shares with this user. Useful for checking mutual servers. Updated when members are cached. Empty array if user not in any cached guilds.
- `ulong Id`
- `bool IsBot` - Returns true if this user is a bot account.
- `bool IsCurrentBot` - Returns true if this user is the currently running bot (checks against DiscordContext.BotUser). Use this to ignore the bot's own messages/events.
- `int? Public_Flags` - User's public flags
- `bool? System` - Whether the user is an Official Discord System user
- `string Username`

**Methods**

- `string? GetAvatarUrl(int size = 256, string format = "png")` - Gets the user's avatar URL. Returns null if no custom avatar.
- `string GetDefaultAvatarUrl()` - Gets the default avatar URL (for users without custom avatars).
- `Task<DiscordMessage?> SendDMAsync(string content, EmbedBuilder? embed = null, CancellationToken ct = default)` - Sends a direct message to this user by creating a DM channel and sending a message.

### DiscordWebhook

`class`

**Properties**

- `string? Application_Id`
- `string? Avatar`
- `string Channel_Id`
- `string? Guild_Id`
- `string Id`
- `string? Name`
- `string? Token`
- `int? Type`
- `string? Url`
- `DiscordUser? User`

### ForumTag

`class`

A tag that can be applied to posts in a forum or media channel.

**Properties**

- `ulong? Emoji_Id`
- `string? Emoji_Name`
- `ulong Id`
- `bool Moderated` - True if only members with Manage Threads can apply this tag.
- `string Name`

### DiscordMessage.MessageType

`static class`

Message type constants

**Properties**

- `const int AutoModerationAction`
- `const int Call`
- `const int ChannelFollowAdd`
- `const int ChannelIconChange`
- `const int ChannelNameChange`
- `const int ChannelPinnedMessage`
- `const int ChatInputCommand`
- `const int ContextMenuCommand`
- `const int Default`
- `const int GuildBoost`
- `const int GuildBoostTier1`
- `const int GuildBoostTier2`
- `const int GuildBoostTier3`
- `const int GuildDiscoveryDisqualified`
- `const int GuildDiscoveryRequalified`
- `const int RecipientAdd`
- `const int RecipientRemove`
- `const int Reply`
- `const int ThreadStarterMessage`
- `const int UserJoin`

### PollAnswer

`class`

One answer in a poll.

**Properties**

- `int Answer_Id`
- `PollMedia Poll_Media`

### PollAnswerCount

`class`

The vote count for one poll answer.

**Properties**

- `int Count`
- `int Id` - The answer's Answer_Id.
- `bool Me_Voted`

### PollMedia

`class`

The text and optional emoji of a poll question or answer.

**Properties**

- `DiscordEmoji? Emoji`
- `string? Text`

### PollResults

`class`

Vote counts for a poll.

**Properties**

- `PollAnswerCount[] Answer_Counts` - Counts per answer. An answer with no entry has no votes.
- `bool Is_Finalized` - True once Discord has finished the final count, after the poll ends.

### Reaction

`class`

Represents a reaction on a message

**Properties**

- `int Count`
- `DiscordEmoji Emoji`
- `bool Me`

### ThreadMetadata

`class`

Thread-specific details of a thread channel.

**Properties**

- `DateTimeOffset? Archive_Timestamp`
- `bool Archived`
- `int Auto_Archive_Duration`
- `bool? Invitable`
- `bool Locked`

---

## SimpleDiscordNet.Primitives

### ActionRow

`class`

**Constructors**

- `ActionRow(params IComponent[] components)`

**Properties**

- `IComponent[] components`
- `int type`

### AllowedMentionsPayload

`class`

**Constructors**

- `AllowedMentionsPayload(string[] parse)`

**Properties**

- `string[] parse`

### AttachmentReference

`class`

**Constructors**

- `AttachmentReference(int id, string filename)`

**Properties**

- `string filename`
- `int id`

### Button

`class`

**Constructors**

- `Button(string label, string customId, int style = 1, bool disabled = false)`
- `Button(string label, string url)`

**Properties**

- `string? custom_id`
- `bool? disabled`
- `string? label`
- `int style`
- `int type`
- `string? url`

### ButtonBuilder

`static class`

Fluent builder for creating Discord buttons with named styles.

**Methods**

- `static Button Danger(string label, string customId, bool disabled = false)` - Creates a danger (red) button.
- `static Button Link(string label, string url)` - Creates a link button that opens a URL.
- `static Button Primary(string label, string customId, bool disabled = false)` - Creates a primary (blurple) button.
- `static Button Secondary(string label, string customId, bool disabled = false)` - Creates a secondary (grey) button.
- `static Button Success(string label, string customId, bool disabled = false)` - Creates a success (green) button.

### ChannelSelect

`class`

**Constructors**

- `ChannelSelect(string customId, IEnumerable<ChannelType>? channelTypes = null, string? placeholder = null, int? min = null, int? max = null, bool disabled = false, IEnumerable<SelectDefaultValue>? defaultValues = null)`

**Properties**

- `int[]? channel_types`
- `string custom_id`
- `SelectDefaultValue[]? default_values`
- `bool? disabled`
- `int? max_values`
- `int? min_values`
- `string? placeholder`
- `bool? required` - In a modal, whether the user must choose. Discord defaults to true.
- `int type`

### Checkbox

`class`

A single yes/no checkbox for a modal. Wrap it in a Label.

**Constructors**

- `Checkbox(string customId, bool? default = null)`

**Properties**

- `string custom_id`
- `bool? default`
- `int type`

### CheckboxGroup

`class`

A multiple-choice list of checkboxes for a modal. Wrap it in a Label.

**Constructors**

- `CheckboxGroup(string customId, IEnumerable<ChoiceOption> options, bool? required = null, int? min = null, int? max = null)`

**Properties**

- `string custom_id`
- `int? max_values`
- `int? min_values`
- `ChoiceOption[] options`
- `bool? required`
- `int type`

### ChoiceOption

`class`

A choice in a RadioGroup or CheckboxGroup.

**Constructors**

- `ChoiceOption(string label, string value, string? description = null, bool? default = null)`

**Properties**

- `bool? default`
- `string? description`
- `string label`
- `string value`

### ComponentType

`enum`

Discord component types

Values: `ActionRow`, `Button`, `StringSelect`, `TextInput`, `UserSelect`, `RoleSelect`, `MentionableSelect`, `ChannelSelect`, `Section`, `TextDisplay`, `Thumbnail`, `MediaGallery`, `File`, `Separator`, `Container`, `Label`, `FileUpload`, `RadioGroup`, `CheckboxGroup`, `Checkbox`

### Container

`class`

Groups components in a box with an optional accent color. Buttons and selects are placed in rows for you.

**Constructors**

- `Container(params IComponent[] components)`

**Properties**

- `int? accent_color`
- `IComponent[] components`
- `bool? spoiler`
- `int type`

**Methods**

- `Container AsSpoiler()` - Hides the container's contents until clicked.
- `Container WithColor(int rgb)` - Sets the accent color from an RGB value such as 0x00FF00.
- `Container WithColor(DiscordColor color)` - Sets the accent color.

### EmojiReference

`class`

**Constructors**

- `EmojiReference(string? name, string? id)`

**Properties**

- `string? id`
- `string? name`

### FileComponent

`class`

Shows a file attached to the same message with MessageBuilder.AddFile.

**Constructors**

- `FileComponent(string fileName, bool spoiler = false)`

**Properties**

- `MediaItem file`
- `bool? spoiler`
- `int type`

### FileUpload

`class`

Lets the user upload files in a modal. Wrap it in a Label.

**Constructors**

- `FileUpload(string customId, bool? required = null, int? min = null, int? max = null, IEnumerable<string>? fileTypes = null)`

**Properties**

- `string custom_id`
- `string[]? file_types`
- `int? max_values`
- `int? min_values`
- `bool? required`
- `int type`

### IComponent

`interface`

**Properties**

- `int type`

### Label

`class`

Gives a modal component a label and optional description.

**Constructors**

- `Label(string label, IComponent component, string? description = null)`

**Properties**

- `IComponent component`
- `string? description`
- `string label`
- `int type`

### MediaGallery

`class`

Shows 1 to 10 images or videos.

**Constructors**

- `MediaGallery(params string[] urls)`
- `MediaGallery(IEnumerable<MediaGalleryItem> items)`

**Properties**

- `MediaGalleryItem[] items`
- `int type`

### MediaGalleryItem

`class`

One entry in a MediaGallery.

**Constructors**

- `MediaGalleryItem(string url, string? description = null, bool spoiler = false)`

**Properties**

- `string? description`
- `MediaItem media`
- `bool? spoiler`

### MediaItem

`class`

A link to an image, video or file. Use attachment://filename for a file on the same message.

**Constructors**

- `MediaItem(string url)`

**Properties**

- `string url`

### MentionableSelect

`class`

**Constructors**

- `MentionableSelect(string customId, string? placeholder = null, int? min = null, int? max = null, bool disabled = false, IEnumerable<SelectDefaultValue>? defaultValues = null)`

**Properties**

- `string custom_id`
- `SelectDefaultValue[]? default_values`
- `bool? disabled`
- `int? max_values`
- `int? min_values`
- `string? placeholder`
- `int type`

### MentionBuilder

`class`

Builder for creating Discord mention strings with proper formatting.

**Methods**

- `MentionBuilder AddChannel(ulong channelId)` - Adds a channel mention.
- `MentionBuilder AddChannel(string channelId)` - Adds a channel mention.
- `MentionBuilder AddEveryone()` - Adds @everyone mention.
- `MentionBuilder AddHere()` - Adds @here mention.
- `MentionBuilder AddRole(ulong roleId)` - Adds a role mention.
- `MentionBuilder AddRole(string roleId)` - Adds a role mention.
- `MentionBuilder AddUser(ulong userId)` - Adds a user mention.
- `MentionBuilder AddUser(string userId)` - Adds a user mention.
- `string BuildMentionString()` - Builds the mention string.
- `MentionBuilder DisableAll()` - Disables all mentions.
- `MentionBuilder DisableEveryone()` - Disables @everyone and @here mentions.
- `MentionBuilder DisableRoles()` - Disables role mentions.
- `MentionBuilder DisableUsers()` - Disables user mentions.
- `static MentionBuilder Everyone()` - Creates a builder that mentions everyone.
- `static MentionBuilder Here()` - Creates a builder that mentions here.
- `static MentionBuilder None()` - Creates a builder with all mentions disabled.
- `static MentionBuilder Role(ulong roleId)` - Creates a builder that mentions a role.
- `static MentionBuilder Role(string roleId)` - Creates a builder that mentions a role.
- `static MentionBuilder User(ulong userId)` - Creates a builder that mentions a user.
- `static MentionBuilder User(string userId)` - Creates a builder that mentions a user.

### MessagePayload

`class`

Strongly-typed message payload for Discord API requests. Used by MessageBuilder to create AoT-compatible message objects without reflection.

**Properties**

- `AllowedMentionsPayload? allowed_mentions`
- `string[]? applied_tags`
- `AttachmentReference[]? attachments`
- `IComponent[]? components`
- `string? content`
- `Embed[]? embeds`
- `int? flags` - Message flags the builder needs, such as the Components V2 flag.
- `MessageReference? message_reference`
- `PollRequest? poll`
- `string? thread_name`

### PermissionBuilder

`class`

Builder for creating Discord permission overwrite objects for channel management. Supports both role and member permission overwrites.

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

### PollAnswerRequest

`class`

**Properties**

- `PollMediaRequest poll_media`

### PollBuilder

`class`

Builds a poll for a message.

**Constructors**

- `PollBuilder(string question)`

**Methods**

- `PollBuilder AddAnswer(string text, string? emoji = null)` - Adds an answer, optionally with a standard emoji such as "🍕".
- `PollBuilder AllowMultipleAnswers(bool allow = true)` - Lets people pick more than one answer.
- `PollBuilder WithDuration(int hours)` - Sets how many hours the poll stays open, up to 32 days. Discord defaults to 24 hours.

### PollMediaRequest

`class`

**Properties**

- `EmojiReference? emoji`
- `string? text`

### PollRequest

`class`

**Properties**

- `bool? allow_multiselect`
- `PollAnswerRequest[] answers`
- `int? duration`
- `PollMediaRequest question`

### RadioGroup

`class`

A single-choice list for a modal. Wrap it in a Label.

**Constructors**

- `RadioGroup(string customId, IEnumerable<ChoiceOption> options, bool? required = null)`

**Properties**

- `string custom_id`
- `ChoiceOption[] options`
- `bool? required`
- `int type`

### RoleSelect

`class`

**Constructors**

- `RoleSelect(string customId, string? placeholder = null, int? min = null, int? max = null, bool disabled = false, IEnumerable<SelectDefaultValue>? defaultValues = null)`

**Properties**

- `string custom_id`
- `SelectDefaultValue[]? default_values`
- `bool? disabled`
- `int? max_values`
- `int? min_values`
- `string? placeholder`
- `bool? required` - In a modal, whether the user must choose. Discord defaults to true.
- `int type`

### Section

`class`

Text with a button or thumbnail beside it.

**Constructors**

- `Section(string text, IComponent accessory)`
- `Section(IEnumerable<string> lines, IComponent accessory)`

**Properties**

- `IComponent accessory`
- `IComponent[] components`
- `int type`

### SelectDefaultValue

`class`

Represents a default value for entity select menus (user, role, channel)

**Constructors**

- `SelectDefaultValue(string id, string type)`

**Properties**

- `string id`
- `string type`

**Methods**

- `static SelectDefaultValue Channel(string channelId)`
- `static SelectDefaultValue Channel(ulong channelId)`
- `static SelectDefaultValue Role(string roleId)`
- `static SelectDefaultValue Role(ulong roleId)`
- `static SelectDefaultValue User(string userId)`
- `static SelectDefaultValue User(ulong userId)`

### SelectOption

`class`

**Constructors**

- `SelectOption(string label, string value, string? description = null, bool? default = null, string? emojiName = null, string? emojiId = null)`

**Properties**

- `bool? default`
- `string? description`
- `object? emoji`
- `string label`
- `string value`

### Separator

`class`

Adds space between components, with an optional divider line.

**Constructors**

- `Separator(bool divider = true, bool largeSpacing = false)`

**Properties**

- `bool? divider`
- `int? spacing`
- `int type`

### StringSelect

`class`

**Constructors**

- `StringSelect(string customId, IEnumerable<SelectOption> options, string? placeholder = null, int? min = null, int? max = null, bool disabled = false)`

**Properties**

- `string custom_id`
- `bool? disabled`
- `int? max_values`
- `int? min_values`
- `SelectOption[] options`
- `string? placeholder`
- `bool? required` - In a modal, whether the user must choose. Discord defaults to true.
- `int type`

### TextDisplay

`class`

Markdown text.

**Constructors**

- `TextDisplay(string content)`

**Properties**

- `string content`
- `int type`

### TextInput

`class`

**Constructors**

- `TextInput(string customId, string? label = null, int style = 1, int? minLength = null, int? maxLength = null, bool? required = null, string? value = null, string? placeholder = null)`

**Properties**

- `string custom_id`
- `string? label`
- `int? max_length`
- `int? min_length`
- `string? placeholder`
- `bool? required`
- `int style`
- `int type`
- `string? value`

### Thumbnail

`class`

A small image, used as the accessory of a Section.

**Constructors**

- `Thumbnail(string url, string? description = null, bool spoiler = false)`

**Properties**

- `string? description`
- `MediaItem media`
- `bool? spoiler`
- `int type`

### UserSelect

`class`

**Constructors**

- `UserSelect(string customId, string? placeholder = null, int? min = null, int? max = null, bool disabled = false, IEnumerable<SelectDefaultValue>? defaultValues = null)`

**Properties**

- `string custom_id`
- `SelectDefaultValue[]? default_values`
- `bool? disabled`
- `int? max_values`
- `int? min_values`
- `string? placeholder`
- `bool? required` - In a modal, whether the user must choose. Discord defaults to true.
- `int type`

---

## SimpleDiscordNet.Events

### Activity

`class`

Represents a Discord activity.

**Properties**

- `DateTimeOffset? CreatedAt` - Timestamp when activity started.
- `string Name` - Activity name.
- `int Type` - Activity type (0-5).
- `string? Url` - Stream URL, if type is streaming.

### AuditLogEvent

`class`

Event payload for audit log entries. Fired when a new audit log entry is created (requires GUILD_MODERATION intent).

**Properties**

- `AuditLogAction Action` - Convenience property for the action type as an enum.
- `DiscordAuditLogEntry Entry` - The audit log entry that was created.
- `DiscordGuild Guild` - The guild where this audit log entry was created.
- `bool HasReason` - Returns true if this action has a reason provided.
- `DiscordUser? TargetUser` - The target user, if the action was performed on a user and available in cache.
- `DiscordUser? User` - The user who performed the action, if available in cache.

### AutoModerationActionExecutionEvent

`class`

Gateway payload for AUTO_MODERATION_ACTION_EXECUTION dispatch.

**Properties**

- `object? Action` - The action that was executed.
- `ulong ChannelId` - The ID of the channel where the action was triggered.
- `ulong GuildId` - The guild ID where the action was executed.
- `ulong? MessageId` - The ID of the message that triggered the action (if any).
- `ulong RuleId` - The ID of the auto moderation rule that triggered the action.
- `ulong UserId` - The ID of the user who triggered the action.

### AutoModerationRuleCreatedEvent

`class`

Gateway payload for AUTO_MODERATION_RULE_CREATE dispatch.

**Properties**

- `ulong GuildId` - The guild ID where the rule was created.
- `object? Rule` - The rule data (partial).
- `ulong RuleId` - The ID of the auto moderation rule.

### AutoModerationRuleDeletedEvent

`class`

Gateway payload for AUTO_MODERATION_RULE_DELETE dispatch.

**Properties**

- `ulong GuildId` - The guild ID where the rule was deleted.
- `object? Rule` - The rule data before deletion (partial).
- `ulong RuleId` - The ID of the auto moderation rule.

### AutoModerationRuleUpdatedEvent

`class`

Gateway payload for AUTO_MODERATION_RULE_UPDATE dispatch.

**Properties**

- `ulong GuildId` - The guild ID where the rule was updated.
- `object? Rule` - The updated rule data (partial).
- `ulong RuleId` - The ID of the auto moderation rule.

### BanEvent

`class`

Payload for ban-related events. Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordGuild Guild` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `DiscordMember? Member` - The member entity from cache at the time of the event, if they were cached before the ban. Represents a point-in-time view captured when the event occurred.
- `DiscordUser User` - The user entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

### BotUserEvent

`class`

Payload for bot user update events. Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordUser? BeforeUpdate` - The previous state of the user before the update, if available in cache. Represents a point-in-time view captured before the update occurred.
- `bool HasBeforeUpdate` - Returns true if we have the before state available.
- `DiscordUser User` - The user entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

### ChannelEvent

`class`

Payload for channel-related events, including the channel and its guild. Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordChannel? BeforeUpdate` - The previous state of the channel before the update. Only populated for ChannelUpdated events when the channel was previously cached. Null for ChannelCreated and ChannelDeleted events.
- `DiscordChannel Channel` - The channel entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `DiscordGuild Guild` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate` - Returns true if this is an update event with before state available.

### ChannelPinsUpdateEvent

`class`

Raised when a message is pinned or unpinned. Discord doesn't send this when a pinned message is deleted.

**Properties**

- `ulong ChannelId`
- `ulong? GuildId` - The guild, or null in a DM.
- `DateTimeOffset? LastPinTimestamp` - When the most recent pin was made, or null if the channel has no pins left.

### DirectMessageEvent

`class`

Event payload for direct (DM) messages. Provides the raw message and a convenient context that allows responding via REST.

**Properties**

- `CommandContext Context`
- `MessageCreateEventRaw Message`

### DiscordEvents

`static class`

Global static event hub for Discord bot events. Consumers can subscribe from any project without holding a DiscordBot instance.

**Events**

- `static EventHandler<AuditLogEvent> AuditLogEntryCreated` - Fired when a new audit log entry is created in a guild. Requires GUILD_MODERATION intent.
- `static EventHandler<AutoModerationActionExecutionEvent> AutoModerationActionExecution` - Fired when an auto-moderation action is executed. Requires GUILD_MODERATION intent.
- `static EventHandler<AutoModerationRuleCreatedEvent> AutoModerationRuleCreated` - Fired when an auto-moderation rule is created. Requires GUILD_MODERATION intent.
- `static EventHandler<AutoModerationRuleDeletedEvent> AutoModerationRuleDeleted` - Fired when an auto-moderation rule is deleted. Requires GUILD_MODERATION intent.
- `static EventHandler<AutoModerationRuleUpdatedEvent> AutoModerationRuleUpdated` - Fired when an auto-moderation rule is updated. Requires GUILD_MODERATION intent.
- `static EventHandler<BanEvent> BanAdded` - Fired when a member is banned from a guild. Requires GUILD_MODERATION intent.
- `static EventHandler<BanEvent> BanRemoved` - Fired when a member is unbanned from a guild. Requires GUILD_MODERATION intent.
- `static EventHandler<BotUserEvent> BotUserUpdated` - Fired when the bot's user information is updated.
- `static EventHandler<ChannelEvent> ChannelCreated` - Fired when a channel is created in a guild.
- `static EventHandler<ChannelEvent> ChannelDeleted` - Fired when a channel is deleted from a guild.
- `static EventHandler<ChannelPinsUpdateEvent> ChannelPinsUpdated` - Raised when a message is pinned or unpinned.
- `static EventHandler<ChannelEvent> ChannelUpdated` - Fired when a channel is updated in a guild.
- `static EventHandler Connected` - Fired when the bot successfully connects to Discord's gateway.
- `static EventHandler<DirectMessageEvent> DirectMessageReceived` - Fired when a direct message is received.
- `static EventHandler<Exception> Disconnected` - Fired when the bot disconnects from Discord's gateway.
- `static EventHandler<Exception> Error` - Fired when an error occurs in the bot.
- `static EventHandler<GatewayRateLimitedEvent> GatewayRateLimited` - Raised when Discord rejects a gateway request for being too frequent.
- `static EventHandler<GuildEvent> GuildAdded` - Fired when the bot joins a guild or receives GUILD_CREATE from Discord.
- `static EventHandler<GuildEmojisUpdateEvent> GuildEmojisUpdated` - Fired when a guild's emojis are updated.
- `static EventHandler<GuildIntegrationsUpdateEvent> GuildIntegrationsUpdated` - Fired when a guild's integrations are updated.
- `static EventHandler<GuildJoinRequestCreatedEvent> GuildJoinRequestCreated` - Fired when a guild join request is created.
- `static EventHandler<GuildJoinRequestDeletedEvent> GuildJoinRequestDeleted` - Fired when a guild join request is deleted.
- `static EventHandler<GuildJoinRequestUpdatedEvent> GuildJoinRequestUpdated` - Fired when a guild join request is updated.
- `static EventHandler<GuildMembersChunkEvent> GuildMembersChunk` - Fired when a chunk of guild members is received via REQUEST_GUILD_MEMBERS. Requires GUILD_MEMBERS intent.
- `static EventHandler<GuildEvent> GuildReady` - Fired when a guild is fully loaded with all members, channels, roles, and emojis. Only fires when AutoLoadFullGuildData is enabled (default).
- `static EventHandler<string> GuildRemoved` - Fired when the bot leaves or is removed from a guild. Event argument is the guild ID.
- `static EventHandler<GuildScheduledEventCreatedEvent> GuildScheduledEventCreated` - Fired when a guild scheduled event is created.
- `static EventHandler<GuildScheduledEventDeletedEvent> GuildScheduledEventDeleted` - Fired when a guild scheduled event is deleted.
- `static EventHandler<GuildScheduledEventUpdatedEvent> GuildScheduledEventUpdated` - Fired when a guild scheduled event is updated.
- `static EventHandler<GuildScheduledEventUserAddedEvent> GuildScheduledEventUserAdded` - Fired when a user subscribes to a guild scheduled event.
- `static EventHandler<GuildScheduledEventUserRemovedEvent> GuildScheduledEventUserRemoved` - Fired when a user unsubscribes from a guild scheduled event.
- `static EventHandler<GuildEvent> GuildUpdated` - Fired when a guild's information is updated.
- `static EventHandler<IntegrationCreatedEvent> IntegrationCreated` - Fired when a guild integration is created.
- `static EventHandler<IntegrationDeletedEvent> IntegrationDeleted` - Fired when a guild integration is deleted.
- `static EventHandler<IntegrationUpdatedEvent> IntegrationUpdated` - Fired when a guild integration is updated.
- `static EventHandler<InteractionCreateEvent> InteractionCreated` - Fired when an interaction (slash command, button, select menu, etc) is created.
- `static EventHandler<InviteCreateEvent> InviteCreated` - Fired when an invite is created. Requires GUILD_INVITES intent.
- `static EventHandler<InviteDeleteEvent> InviteDeleted` - Fired when an invite is deleted. Requires GUILD_INVITES intent.
- `static EventHandler<LogMessage> Log` - Fired when the bot logs a message.
- `static EventHandler<MemberEvent> MemberJoined` - Fired when a member joins a guild. Requires GUILD_MEMBERS intent.
- `static EventHandler<MemberEvent> MemberLeft` - Fired when a member leaves a guild (includes kicks and bans). Requires GUILD_MEMBERS intent.
- `static EventHandler<MemberEvent> MemberUpdated` - Fired when a member's information is updated (nickname, roles, etc). Requires GUILD_MEMBERS intent.
- `static EventHandler<MessageCreateEvent> MessageCreated` - Fired when a message is created in any channel the bot can see.
- `static EventHandler<MessageEvent> MessageDeleted` - Fired when a message is deleted.
- `static EventHandler<MessageEvent> MessagesBulkDeleted` - Fired when multiple messages are deleted at once (bulk delete).
- `static EventHandler<MessageUpdateEvent> MessageUpdated` - Fired when a message is edited.
- `static EventHandler<PollVoteAddedEvent> PollVoteAdded` - Fired when a vote is added to a poll.
- `static EventHandler<PollVoteRemovedEvent> PollVoteRemoved` - Fired when a vote is removed from a poll.
- `static EventHandler<PresenceUpdateEvent> PresenceUpdated` - Fired when a user's presence updates (status, activity, etc). Requires GUILD_PRESENCES intent.
- `static EventHandler<ReactionEvent> ReactionAdded` - Fired when a reaction is added to a message.
- `static EventHandler<ReactionEvent> ReactionRemoved` - Fired when a reaction is removed from a message.
- `static EventHandler<MessageEvent> ReactionsCleared` - Fired when all reactions are removed from a message.
- `static EventHandler<ReactionEvent> ReactionsClearedForEmoji` - Fired when all reactions for a specific emoji are removed from a message.
- `static EventHandler<RoleEvent> RoleCreated` - Fired when a role is created in a guild.
- `static EventHandler<RoleEvent> RoleDeleted` - Fired when a role is deleted from a guild.
- `static EventHandler<RoleEvent> RoleUpdated` - Fired when a role is updated in a guild.
- `static EventHandler SessionResumed` - Fired when the bot successfully resumes a gateway session after a disconnect.
- `static EventHandler<StageInstanceCreatedEvent> StageInstanceCreated` - Fired when a stage instance is created.
- `static EventHandler<StageInstanceDeletedEvent> StageInstanceDeleted` - Fired when a stage instance is deleted.
- `static EventHandler<StageInstanceUpdatedEvent> StageInstanceUpdated` - Fired when a stage instance is updated.
- `static EventHandler<ThreadEvent> ThreadCreated` - Fired when a thread is created in a guild.
- `static EventHandler<ThreadEvent> ThreadDeleted` - Fired when a thread is deleted from a guild.
- `static EventHandler<ThreadListSyncEvent> ThreadListSynced` - Raised when the bot gains access to a channel and receives its active threads.
- `static EventHandler<ThreadMembersUpdateEvent> ThreadMembersUpdated` - Raised when people are added to or removed from a thread.
- `static EventHandler<ThreadMemberUpdateEvent> ThreadMemberUpdated` - Raised when the bot's own membership of a thread changes.
- `static EventHandler<ThreadEvent> ThreadUpdated` - Fired when a thread is updated in a guild.
- `static EventHandler<TypingStartEvent> TypingStarted` - Fired when a user starts typing in a channel. Requires GUILD_MESSAGE_TYPING or DM_MESSAGE_TYPING intent.
- `static EventHandler<VoiceServerUpdateEvent> VoiceServerUpdated` - Fired when a voice server is updated for a guild.
- `static EventHandler<VoiceStateUpdateEvent> VoiceStateUpdated` - Fired when a user's voice state changes (joins/leaves/mutes/deafens). Requires GUILD_VOICE_STATES intent.
- `static EventHandler<WebhooksUpdateEvent> WebhooksUpdated` - Fired when a channel's webhooks are updated.

**Methods**

- `static void UnsubscribeAll()` - Clears every subscriber from every static event on this class. Use this only during controlled shutdown or DI container disposal to break strong references that would otherwise prevent GC.

### EntityChange\<T>

`class`

Represents a before/after snapshot of an entity change. Used for update events to provide both the previous and current state.

**Properties**

- `T After` - The state of the entity after the change.
- `T Before` - The state of the entity before the change. May be null if not cached.
- `bool HasBefore` - Returns true if we have the before state available.

### GatewayRateLimitedEvent

`class`

Raised when Discord rejects a gateway request for being too frequent. The library retries member requests by itself, so this is mainly for monitoring.

**Properties**

- `ulong? GuildId` - The guild, for member requests.
- `int Opcode` - The gateway opcode that was limited. 8 is a member request.
- `TimeSpan RetryAfter`

### GuildEmojisUpdateEvent

`class`

Public event payload for GUILD_EMOJIS_UPDATE dispatch.

**Properties**

- `DiscordEmoji[] Emojis`
- `ulong GuildId`

### GuildEvent

`class`

Payload for guild-related events. Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordGuild? BeforeUpdate` - The previous state of the guild before the update. Only populated for GuildUpdated events when the guild was previously cached. Null for GuildAdded and GuildRemoved events.
- `DiscordGuild Guild` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate` - Returns true if this is an update event with before state available.

### GuildIntegrationsUpdateEvent

`class`

Gateway payload for GUILD_INTEGRATIONS_UPDATE dispatch.

**Properties**

- `ulong GuildId` - The guild ID where integrations were updated.

### GuildJoinRequestCreatedEvent

`class`

Gateway payload for GUILD_JOIN_REQUEST_CREATE dispatch.

**Properties**

- `ulong GuildId` - The guild ID where the join request was created.
- `string Status` - The status of the join request.
- `ulong UserId` - The ID of the user who created the join request.

### GuildJoinRequestDeletedEvent

`class`

Gateway payload for GUILD_JOIN_REQUEST_DELETE dispatch.

**Properties**

- `ulong GuildId` - The guild ID where the join request was deleted.
- `ulong UserId` - The ID of the user whose join request was deleted.

### GuildJoinRequestUpdatedEvent

`class`

Gateway payload for GUILD_JOIN_REQUEST_UPDATE dispatch.

**Properties**

- `ulong GuildId` - The guild ID where the join request was updated.
- `string Status` - The updated status of the join request.
- `ulong UserId` - The ID of the user whose join request was updated.

### GuildMembersChunkEvent

`class`

Gateway payload for GUILD_MEMBERS_CHUNK dispatch. Contains a chunk of members from REQUEST_GUILD_MEMBERS.

**Properties**

- `int ChunkCount`
- `int ChunkIndex`
- `DiscordGuild? Guild` - The guild associated with this chunk, if available in cache.
- `ulong GuildId`
- `DiscordMember[] Members`

### GuildScheduledEventCreatedEvent

`class`

Gateway payload for GUILD_SCHEDULED_EVENT_CREATE dispatch.

**Properties**

- `ulong? ChannelId` - The channel ID where the event will take place (if applicable).
- `string? Description` - The description of the scheduled event.
- `DateTimeOffset? EndTime` - The end time of the scheduled event (if applicable).
- `ulong EventId` - The ID of the scheduled event.
- `ulong GuildId` - The guild ID where the scheduled event was created.
- `string Name` - The name of the scheduled event.
- `DateTimeOffset StartTime` - The start time of the scheduled event.

### GuildScheduledEventDeletedEvent

`class`

Gateway payload for GUILD_SCHEDULED_EVENT_DELETE dispatch.

**Properties**

- `ulong? ChannelId` - The channel ID where the event was scheduled (if applicable).
- `string? Description` - The description of the scheduled event before deletion.
- `ulong EventId` - The ID of the scheduled event.
- `ulong GuildId` - The guild ID where the scheduled event was deleted.
- `string Name` - The name of the scheduled event before deletion.

### GuildScheduledEventUpdatedEvent

`class`

Gateway payload for GUILD_SCHEDULED_EVENT_UPDATE dispatch.

**Properties**

- `ulong? ChannelId` - The updated channel ID where the event will take place (if applicable).
- `string? Description` - The updated description of the scheduled event.
- `DateTimeOffset? EndTime` - The updated end time of the scheduled event (if applicable).
- `ulong EventId` - The ID of the scheduled event.
- `ulong GuildId` - The guild ID where the scheduled event was updated.
- `string Name` - The updated name of the scheduled event.
- `DateTimeOffset StartTime` - The updated start time of the scheduled event.

### GuildScheduledEventUserAddedEvent

`class`

Gateway payload for GUILD_SCHEDULED_EVENT_USER_ADD dispatch.

**Properties**

- `ulong EventId` - The ID of the scheduled event.
- `ulong GuildId` - The guild ID where the scheduled event is located.
- `ulong UserId` - The ID of the user who was added to the event.

### GuildScheduledEventUserRemovedEvent

`class`

Gateway payload for GUILD_SCHEDULED_EVENT_USER_REMOVE dispatch.

**Properties**

- `ulong EventId` - The ID of the scheduled event.
- `ulong GuildId` - The guild ID where the scheduled event is located.
- `ulong UserId` - The ID of the user who was removed from the event.

### IntegrationCreatedEvent

`class`

Gateway payload for INTEGRATION_CREATE dispatch.

**Properties**

- `bool Enabled` - Whether the integration is enabled.
- `ulong GuildId` - The guild ID where the integration was created.
- `ulong IntegrationId` - The ID of the integration.
- `string Name` - The name of the integration.
- `string Type` - The type of the integration (e.g., twitch, youtube).

### IntegrationDeletedEvent

`class`

Gateway payload for INTEGRATION_DELETE dispatch.

**Properties**

- `ulong? ApplicationId` - The application ID associated with the integration (if any).
- `ulong GuildId` - The guild ID where the integration was deleted.
- `ulong IntegrationId` - The ID of the integration.

### IntegrationUpdatedEvent

`class`

Gateway payload for INTEGRATION_UPDATE dispatch.

**Properties**

- `bool Enabled` - Whether the integration is enabled.
- `ulong GuildId` - The guild ID where the integration was updated.
- `ulong IntegrationId` - The ID of the integration.
- `string Name` - The updated name of the integration.
- `string Type` - The updated type of the integration.

### InviteCreateEvent

`class`

Gateway payload for INVITE_CREATE dispatch.

**Properties**

- `ulong ChannelId` - The channel ID where the invite was created.
- `string Code` - The invite code.
- `DateTimeOffset CreatedAt` - When the invite was created.
- `ulong GuildId` - The guild ID where the invite was created.
- `DiscordUser Inviter` - The user who created the invite.
- `int? MaxAge` - Duration in seconds after which the invite expires.
- `int? MaxUses` - Number of times the invite can be used.
- `bool Temporary` - Whether the invite is temporary (invited users kicked after disconnect).

### InviteDeleteEvent

`class`

Gateway payload for INVITE_DELETE dispatch.

**Properties**

- `ulong ChannelId` - The channel ID where the invite was deleted.
- `string Code` - The invite code.
- `ulong GuildId` - The guild ID where the invite was deleted.

### MemberEvent

`class`

Payload for member-related events, including the member, user, and guild. Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordMember? BeforeUpdate` - The previous state of the member before the update. Only populated for MemberUpdated events when the member was previously cached. Null for MemberJoined and MemberLeft events.
- `DiscordGuild Guild` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate` - Returns true if this is an update event with before state available.
- `DiscordMember Member` - The member entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `DiscordUser User` - The user entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

### MessageEvent

`class`

Payload for message delete events. Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordChannel? Channel` - The channel entity from cache at the time of the event, if available. Represents a point-in-time view captured when the event occurred.
- `ulong ChannelId`
- `DiscordMessage? DeletedMessage` - The message that was deleted, if it was previously cached. For bulk deletes, this will be null. Note: Messages are not typically cached long-term, so this is often null.
- `DiscordGuild? Guild` - The guild entity from cache at the time of the event, if available and this was a guild message. Represents a point-in-time view captured when the event occurred.
- `ulong? GuildId`
- `ulong MessageId`

### MessageUpdateEvent

`class`

Payload for message update events. Contains point-in-time data captured when the event occurred. Discord only sends partial data for message updates, so Before may not have complete data.

**Properties**

- `DiscordMessage? BeforeUpdate` - The previous state of the message before the update, if it was previously cached. Note: Discord doesn't cache all messages, so this may be null even if the message existed.
- `DiscordChannel? Channel` - The channel entity from cache at the time of the event, if available. Represents a point-in-time view captured when the event occurred.
- `ulong ChannelId`
- `string? Content` - Updated content, if changed. Discord sends partial updates.
- `DateTimeOffset? EditedTimestamp` - Edited timestamp.
- `DiscordGuild? Guild` - The guild entity from cache at the time of the event, if available and this is a guild message. Represents a point-in-time view captured when the event occurred.
- `ulong? GuildId`
- `bool HasBeforeUpdate` - Returns true if we have the before state available.
- `ulong MessageId`

### PollVoteAddedEvent

`class`

Gateway payload for MESSAGE_POLL_VOTE_ADD dispatch.

**Properties**

- `ulong AnswerId` - The ID of the poll answer that was voted for.
- `ulong ChannelId` - The channel ID where the vote was added.
- `ulong? GuildId` - The guild ID where the vote was added (if any).
- `ulong MessageId` - The message ID containing the poll.
- `ulong UserId` - The ID of the user who voted.

### PollVoteRemovedEvent

`class`

Gateway payload for MESSAGE_POLL_VOTE_REMOVE dispatch.

**Properties**

- `ulong AnswerId` - The ID of the poll answer that was removed.
- `ulong ChannelId` - The channel ID where the vote was removed.
- `ulong? GuildId` - The guild ID where the vote was removed (if any).
- `ulong MessageId` - The message ID containing the poll.
- `ulong UserId` - The ID of the user who removed their vote.

### PresenceUpdateEvent

`class`

Gateway payload for PRESENCE_UPDATE dispatch.

**Properties**

- `Activity[] Activities` - The user's current activities.
- `ulong GuildId` - The guild ID where the presence was updated.
- `DateTimeOffset? Since` - When the user started their current activity.
- `string Status` - The user's new status (online, idle, dnd, offline).
- `DiscordUser User` - The user whose presence changed.

### ReactionEvent

`class`

Payload for reaction events. Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordChannel? Channel` - The channel entity from cache at the time of the event, if available. Represents a point-in-time view captured when the event occurred.
- `ulong ChannelId`
- `DiscordEmoji Emoji`
- `DiscordGuild? Guild` - The guild entity from cache at the time of the event, if available and this is a guild message. Represents a point-in-time view captured when the event occurred.
- `ulong? GuildId`
- `ulong MessageId`
- `ulong UserId`

### RoleEvent

`class`

Payload for role-related events. Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordRole? BeforeUpdate` - The previous state of the role before the update. Only populated for RoleUpdated events when the role was previously cached. Null for RoleCreated and RoleDeleted events.
- `DiscordGuild Guild` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate` - Returns true if this is an update event with before state available.
- `DiscordRole Role` - The role entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

### StageInstanceCreatedEvent

`class`

Gateway payload for STAGE_INSTANCE_CREATE dispatch.

**Properties**

- `ulong ChannelId` - The channel ID where the stage instance is located.
- `ulong GuildId` - The guild ID where the stage instance was created.
- `int PrivacyLevel` - The privacy level of the stage instance.
- `ulong StageInstanceId` - The ID of the stage instance.
- `string? Topic` - The topic of the stage instance.

### StageInstanceDeletedEvent

`class`

Gateway payload for STAGE_INSTANCE_DELETE dispatch.

**Properties**

- `ulong ChannelId` - The channel ID where the stage instance was located.
- `ulong GuildId` - The guild ID where the stage instance was deleted.
- `int PrivacyLevel` - The privacy level of the stage instance before deletion.
- `ulong StageInstanceId` - The ID of the stage instance.
- `string? Topic` - The topic of the stage instance before deletion.

### StageInstanceUpdatedEvent

`class`

Gateway payload for STAGE_INSTANCE_UPDATE dispatch.

**Properties**

- `ulong ChannelId` - The channel ID where the stage instance is located.
- `ulong GuildId` - The guild ID where the stage instance was updated.
- `int PrivacyLevel` - The updated privacy level of the stage instance.
- `ulong StageInstanceId` - The ID of the stage instance.
- `string? Topic` - The updated topic of the stage instance.

### ThreadEvent

`class`

Payload for thread-related events. Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordChannel? BeforeUpdate` - The previous state of the thread before the update. Only populated for ThreadUpdated events when the thread was previously cached. Null for ThreadCreated and ThreadDeleted events.
- `DiscordGuild Guild` - The guild entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.
- `bool HasBeforeUpdate` - Returns true if this is an update event with before state available.
- `DiscordChannel Thread` - The thread (channel) entity from cache at the time of the event. Represents a point-in-time view captured when the event occurred.

### ThreadListSyncEvent

`class`

Raised when the bot gains access to a channel and receives its active threads.

**Properties**

- `ulong[]? ChannelIds` - The parent channels that were synced. Null means the entire guild.
- `ulong GuildId`
- `DiscordChannel[] Threads`

### ThreadMembersUpdateEvent

`class`

Raised when people are added to or removed from a thread. Without the GuildMembers intent, this only fires when the bot itself was added or removed.

**Properties**

- `ulong[] AddedUserIds`
- `ulong GuildId`
- `int MemberCount` - Approximate member count, capped at 50 by Discord.
- `ulong[] RemovedUserIds`
- `ulong ThreadId`

### ThreadMemberUpdateEvent

`class`

Raised when the bot's own membership of a thread changes.

**Properties**

- `ulong GuildId`
- `ulong ThreadId`
- `ulong UserId`

### TypingStartEvent

`class`

Gateway payload for TYPING_START dispatch.

**Properties**

- `ulong ChannelId` - The channel ID where the user started typing.
- `ulong? GuildId` - The guild ID if typing occurred in a guild channel.
- `DiscordMember? Member` - Member object if typing occurred in a guild.
- `int Timestamp` - Unix timestamp (in seconds) when the user started typing.
- `ulong UserId` - The user ID who started typing.

### VoiceServerUpdateEvent

`class`

Gateway payload for VOICE_SERVER_UPDATE dispatch.

**Properties**

- `string Endpoint` - The voice server endpoint URL.
- `ulong GuildId` - The guild ID where the voice server was updated.
- `string Token` - The authentication token for the voice server.

### VoiceStateUpdateEvent

`class`

Gateway payload for VOICE_STATE_UPDATE dispatch.

**Properties**

- `ulong? ChannelId` - The channel ID where the user is connected (null if disconnected).
- `bool Deaf` - Whether the user is server deafened.
- `ulong GuildId` - The guild ID where the voice state was updated.
- `bool Mute` - Whether the user is server muted.
- `DateTimeOffset? RequestToSpeakTimestamp` - When the user requested to speak (nullable).
- `bool SelfDeaf` - Whether the user is self deafened.
- `bool SelfMute` - Whether the user is self muted.
- `string SessionId` - Session ID for the voice connection.
- `bool Suppress` - Whether the user is suppressed (priority speaker).
- `ulong UserId` - The user ID whose voice state changed.

### WebhooksUpdateEvent

`class`

Gateway payload for WEBHOOKS_UPDATE dispatch.

**Properties**

- `ulong ChannelId` - The channel ID where webhooks were updated.
- `ulong GuildId` - The guild ID where webhooks were updated.

---

## SimpleDiscordNet.Models

### ApplicationCommandData

`class`

**Properties**

- `string Name`
- `IReadOnlyList<InteractionOption> Options`
- `ResolvedData? Resolved`
- `string? Subcommand`
- `string? SubcommandGroup`
- `string? TargetId`

### ApplicationCommandDefinition

`class`

Minimal definition model for Discord application commands used for sync (guild-scoped during development). Supports both subcommands (nested options) and command parameters (type 3-11).

**Properties**

- `bool? autocomplete`
- `int[]? channel_types`
- `CommandChoice[]? choices`
- `int[]? contexts`
- `string? default_member_permissions`
- `string description`
- `Dictionary<string, string>? description_localizations`
- `int[]? integration_types`
- `int? max_length`
- `double? max_value`
- `int? min_length`
- `double? min_value`
- `string name`
- `Dictionary<string, string>? name_localizations`
- `ApplicationCommandDefinition[]? options`
- `bool? required`
- `int type`

### ApplicationInfo

`class`

**Properties**

- `string Id`
- `ApplicationUser? Owner` - The app's owner. Check Team first, because a team-owned app reports a placeholder here.
- `ApplicationTeam? Team` - The team that owns the app, if any.

### ApplicationTeam

`class`

**Properties**

- `ApplicationTeamMember[] Members`
- `ulong Owner_User_Id`

### ApplicationTeamMember

`class`

**Properties**

- `string? Role` - admin, developer or read_only. Discord doesn't list the team's owner here as a role.
- `ApplicationUser User`

### ApplicationUser

`class`

**Properties**

- `ulong Id`

### Author

`class`

Minimal author information from gateway events.

**Properties**

- `bool? Bot`
- `ulong Id`
- `string Username`

### CommandChoice

`class`

**Properties**

- `string name`
- `JsonElement? value`

**Methods**

- `static CommandChoice Create(string name, string value)` - Creates a choice with a text value.
- `static CommandChoice Create(string name, double value)` - Creates a choice with a number value.

### Embed

`class`

Public Embed model that can be passed to any API. You can also use EmbedBuilder.

**Properties**

- `EmbedAuthor? author`
- `int? color`
- `string? description`
- `EmbedField[]? fields`
- `EmbedFooter? footer`
- `EmbedImage? image`
- `EmbedThumbnail? thumbnail`
- `DateTimeOffset? timestamp`
- `string? title`
- `string? url`

### EmbedAuthor

`class`

**Properties**

- `string? icon_url`
- `string? name`
- `string? url`

### EmbedField

`class`

**Properties**

- `bool? inline`
- `string? name`
- `string? value`

### EmbedFooter

`class`

**Properties**

- `string? icon_url`
- `string? text`

### EmbedImage

`class`

**Properties**

- `int? height`
- `string? url`
- `int? width`

### EmbedThumbnail

`class`

**Properties**

- `int? height`
- `string? url`
- `int? width`

### InteractionCreateEvent

`class`

**Properties**

- `string ApplicationId`
- `ulong? AppPermissions` - The permissions the bot has where this interaction happened.
- `Author? Author`
- `string? ChannelId`
- `MessageComponentData? Component`
- `ApplicationCommandData? Data`
- `DiscordGuild? Guild`
- `string? GuildId`
- `string Id`
- `DiscordMember? Member`
- `ModalSubmitData? Modal`
- `int? ShardId`
- `string Token`
- `InteractionType Type`

### InteractionOption

`class`

**Properties**

- `bool? Boolean`
- `bool? Focused`
- `long? Integer`
- `string Name`
- `double? Number`
- `IReadOnlyList<InteractionOption> Options`
- `string? String`

### InteractionType

`enum`

Values: `Ping`, `ApplicationCommand`, `MessageComponent`, `ApplicationCommandAutocomplete`, `ModalSubmit`

### MessageComponentData

`class`

**Properties**

- `int ComponentType`
- `string CustomId`
- `string? MessageId`
- `ResolvedData? Resolved`
- `string[]? Values`

### MessageCreateEvent

`class`

Event raised when a message is created in any channel (guild or DM). Contains point-in-time data captured when the event occurred.

**Properties**

- `DiscordUser Author`
- `DiscordChannel Channel`
- `string Content`
- `DiscordGuild? Guild`
- `ulong Id`

### MessageCreateEventRaw

`class`

Raw gateway event model - used internally but exposed in DM contexts.

**Properties**

- `Author Author`
- `DiscordUser? AuthorUser` - The full author object from the event, including avatar and display name.
- `string ChannelId`
- `string Content`
- `string? GuildId`
- `string Id`

### ModalSubmitData

`class`

**Properties**

- `string CustomId`
- `IReadOnlyList<TextInputValue> Inputs`
- `ResolvedData? Resolved` - Discord's data for uploaded files and chosen entities.

### ResolvedData

`class`

Contains entities Discord resolved for an interaction: entity select menus, command options, and context menu targets

**Properties**

- `Dictionary<string, Attachment>? Attachments`
- `Dictionary<string, DiscordChannel>? Channels`
- `Dictionary<string, DiscordMember>? Members`
- `Dictionary<string, DiscordMessage>? Messages`
- `Dictionary<string, DiscordRole>? Roles`
- `Dictionary<string, DiscordUser>? Users`

### TextInputValue

`class`

**Properties**

- `string CustomId`
- `string? Value`
- `IReadOnlyList<string> Values` - The chosen values or uploaded file IDs, for fields that send a list.

---

## SimpleDiscordNet.Extensions

### DiscordFormatting

`static class`

Helper methods for Discord markdown formatting. Makes it easy for beginners to format text properly.

**Methods**

- `static string Bold(string text)` - Makes text bold in Discord.
- `static string Bold(ReadOnlySpan<char> text)` - Makes text bold in Discord (span overload for zero-allocation formatting).
- `static string BulletList(params string[] items)` - Creates a bulleted list.
- `static string Code(string text)` - Makes text appear as inline code in Discord.
- `static string Code(ReadOnlySpan<char> text)` - Makes text appear as inline code in Discord (span overload for zero-allocation formatting).
- `static string CodeBlock(string text, string? language = null)` - Makes text appear as a code block in Discord with optional language syntax highlighting.
- `static string Italic(string text)` - Makes text italic in Discord.
- `static string Italic(ReadOnlySpan<char> text)` - Makes text italic in Discord (span overload for zero-allocation formatting).
- `static string Link(string text, string url)` - Creates a clickable link.
- `static string MentionChannel(string channelId)` - Mentions a channel by ID.
- `static string MentionChannel(ReadOnlySpan<char> channelId)` - Mentions a channel by ID (span overload for zero-allocation formatting).
- `static string MentionRole(string roleId)` - Mentions a role by ID.
- `static string MentionRole(ReadOnlySpan<char> roleId)` - Mentions a role by ID (span overload for zero-allocation formatting).
- `static string MentionUser(string userId)` - Mentions a user by ID.
- `static string MentionUser(ReadOnlySpan<char> userId)` - Mentions a user by ID (span overload for zero-allocation formatting).
- `static string NumberedList(params string[] items)` - Creates a numbered list.
- `static string Quote(string text)` - Creates a Discord quote/blockquote.
- `static string Quote(ReadOnlySpan<char> text)` - Creates a Discord quote/blockquote (span overload for zero-allocation formatting).
- `static string Spoiler(string text)` - Creates a spoiler (hidden until clicked).
- `static string Spoiler(ReadOnlySpan<char> text)` - Creates a spoiler (hidden until clicked) (span overload for zero-allocation formatting).
- `static string Strikethrough(string text)` - Makes text strikethrough in Discord.
- `static string Strikethrough(ReadOnlySpan<char> text)` - Makes text strikethrough in Discord (span overload for zero-allocation formatting).
- `static string Timestamp(DateTimeOffset time, TimestampStyle style = TimestampStyle.ShortDateTime)` - Formats a Discord timestamp that shows in user's local time.
- `static string Timestamp(long unixSeconds, TimestampStyle style = TimestampStyle.ShortDateTime)` - Formats a Discord timestamp that shows in user's local time (span-optimized overload).
- `static string Underline(string text)` - Makes text underlined in Discord.
- `static string Underline(ReadOnlySpan<char> text)` - Makes text underlined in Discord (span overload for zero-allocation formatting).

### MessagingExtensions

`static class`

Extension methods for easy messaging via Channels.

**Methods**

- `Task SendMessageAsync(this DiscordChannel channel, IDiscordBot bot, string content, CancellationToken ct = default)` - Sends a message to this channel. Requires access to the bot instance.

### PermissionExtensions

`static class`

Extension methods for working with Discord permissions. Makes it easier for beginners to check permissions.

**Methods**

- `bool CanBanMembers(this DiscordRole role)`
- `bool CanKickMembers(this DiscordRole role)`
- `bool CanManageMessages(this DiscordRole role)`
- `ulong GetPermissions(this DiscordMember member)`
- `bool HasPermission(this DiscordRole role, PermissionFlags permission)`
- `bool HasPermission(this DiscordMember member, PermissionFlags permission)`
- `bool IsAdmin(this DiscordRole role)`
- `bool IsAdmin(this DiscordMember member)`

### TimestampStyle

`enum`

Discord timestamp formatting styles.

Values: `LongDate`, `LongDateTime`, `Relative`, `LongTime`, `ShortDate`, `ShortDateTime`, `ShortTime`

---

## SimpleDiscordNet.Rest

### RateLimitBucketInfo

`class`

Snapshot of a rate limit bucket's current state.

**Properties**

- `string BucketId`
- `bool IsGlobal`
- `bool IsRateLimited` - Whether this bucket is currently rate limited.
- `int Limit`
- `int Remaining`
- `double RemainingPercentage` - Calculate the percentage of rate limit remaining.
- `DateTimeOffset ResetAt`
- `string Route`
- `DateTimeOffset Timestamp`
- `TimeSpan TimeUntilReset` - Time until the rate limit resets.
- `long Total429s`
- `long TotalRequests`
- `long TotalWaits`

### RateLimitBucketUpdateEvent

`class`

Event raised when a rate limit bucket is updated with new information from Discord.

**Properties**

- `string BucketId`
- `bool IsGlobal`
- `int Limit`
- `int Remaining`
- `DateTimeOffset ResetAt`
- `string Route`
- `DateTimeOffset Timestamp`

### RateLimitEventManager

`static class`

Global event manager for rate limit events. Provides events for monitoring and responding to rate limit activity.

**Events**

- `static EventHandler<RateLimitBucketUpdateEvent> BucketUpdated` - Raised when a rate limit bucket is updated with fresh data from Discord.
- `static EventHandler<RateLimitPreEmptiveWaitEvent> PreEmptiveWait` - Raised when the limiter proactively waits to avoid hitting rate limits.
- `static EventHandler<RateLimitHitEvent> RateLimitHit` - Raised when a 429 (Too Many Requests) response is received.
- `static EventHandler<RateLimitRequestQueuedEvent> RequestQueued` - Raised when a request is queued due to global rate limiting.

### RateLimitHitEvent

`class`

Event raised when a rate limit is hit (429 response received).

**Properties**

- `string BucketId`
- `bool IsGlobal`
- `int Limit`
- `DateTimeOffset ResetAt`
- `TimeSpan RetryAfter`
- `string Route`
- `DateTimeOffset Timestamp`
- `long Total429Count`

### RateLimitPreEmptiveWaitEvent

`class`

Event raised when the rate limiter proactively waits before making a request. This prevents 429 responses by respecting the rate limit window.

**Properties**

- `string BucketId`
- `bool IsGlobal`
- `int Limit`
- `int Remaining`
- `DateTimeOffset ResetAt`
- `string Route`
- `DateTimeOffset Timestamp`
- `TimeSpan WaitDuration`

### RateLimitRequestQueuedEvent

`class`

Event raised when a request is enqueued due to global rate limiting.

**Properties**

- `int QueueLength`
- `int QueuePosition`
- `string Route`
- `DateTimeOffset Timestamp`

---

## SimpleDiscordNet.Gateway

### ActivityType

`enum`

Values: `Game`, `Streaming`, `Listening`, `Watching`, `Competing`

### BotActivity

`class`

**Constructors**

- `BotActivity(string name, ActivityType type, string? url = null)`

**Properties**

- `string name`
- `int type`
- `string? url`

**Methods**

- `static BotActivity Competing(string name)`
- `static BotActivity Game(string name)`
- `static BotActivity Listening(string name)`
- `static BotActivity Streaming(string name, string url)`
- `static BotActivity Watching(string name)`

### PresenceStatus

`enum`

Values: `Online`, `Idle`, `DoNotDisturb`, `Invisible`

---

## SimpleDiscordNet.Collections

### ObservableConcurrentDictionary\<TKey, TValue>

`class`

Thread-safe observable wrapper around ConcurrentDictionary that supports UI binding and batch operations to prevent UI thrashing on large updates.

**Constructors**

- `ObservableConcurrentDictionary(SynchronizationContext? synchronizationContext)`
- `ObservableConcurrentDictionary(IEqualityComparer<TKey> comparer)`
- `ObservableConcurrentDictionary(IEqualityComparer<TKey> comparer, SynchronizationContext? synchronizationContext)`

**Properties**

- `int Count` - Gets the number of key/value pairs in the dictionary.
- `IEnumerable<TKey> Keys` - Gets all keys in the dictionary.
- `IEnumerable<TValue> Values` - Gets all values in the dictionary.

**Events**

- `NotifyCollectionChangedEventHandler CollectionChanged`
- `PropertyChangedEventHandler PropertyChanged`

**Methods**

- `TValue AddOrUpdate(TKey key, TValue addValue, Func<TKey, TValue, TValue> updateValueFactory)` - Adds a key/value pair if the key does not exist, or updates it if it does. Returns the new value.
- `TValue AddOrUpdate(TKey key, Func<TKey, TValue> addValueFactory, Func<TKey, TValue, TValue> updateValueFactory)` - Adds a key/value pair if the key does not exist, or updates it if it does. Returns the new value.
- `void AddOrUpdateRange(IEnumerable<KeyValuePair<TKey, TValue>> items)` - Adds or updates multiple key/value pairs in a single batch operation. Only one collection change notification is raised after all items are processed.
- `void BeginBatchUpdate()` - Begins a batch update operation. Collection change notifications are suppressed until EndBatchUpdate() is called. Can be nested.
- `void Clear()` - Clears all items from the dictionary.
- `bool ContainsKey(TKey key)` - Determines whether the dictionary contains the specified key.
- `void EndBatchUpdate()` - Ends a batch update operation. If this was the outermost batch operation, a single Reset notification is raised if any changes occurred.
- `IEnumerator<KeyValuePair<TKey, TValue>> GetEnumerator()`
- `TValue GetOrAdd(TKey key, Func<TKey, TValue> valueFactory)` - Gets the value associated with the specified key, or adds it using the factory if not found.
- `TValue GetOrAdd(TKey key, TValue value)` - Gets the value associated with the specified key, or adds it if not found.
- `void RemoveRange(IEnumerable<TKey> keys)` - Removes multiple keys in a single batch operation. Only one collection change notification is raised after all items are processed.
- `void ReplaceAll(IEnumerable<KeyValuePair<TKey, TValue>> items)` - Clears the dictionary and replaces it with new items in a single batch operation. Only one collection change notification is raised after completion.
- `bool TryAdd(TKey key, TValue value)` - Attempts to add the specified key and value.
- `bool TryGetValue(TKey key, out TValue value)` - Attempts to get the value associated with the specified key.
- `bool TryRemove(TKey key, out TValue value)` - Attempts to remove the value with the specified key.

### ObservableConcurrentList\<T>

`class`

Thread-safe observable list that supports UI binding and batch operations. Uses ReaderWriterLockSlim for efficient concurrent reads.

**Constructors**

- `ObservableConcurrentList(SynchronizationContext? synchronizationContext)`
- `ObservableConcurrentList(int capacity)`
- `ObservableConcurrentList(int capacity, SynchronizationContext? synchronizationContext)`

**Properties**

- `int Count` - Gets the number of items in the list.

**Events**

- `NotifyCollectionChangedEventHandler CollectionChanged`
- `PropertyChangedEventHandler PropertyChanged`

**Methods**

- `void Add(T item)` - Adds an item to the end of the list.
- `bool AddOrUpdate(Predicate<T> match, T newItem)` - Atomically checks for existence using the predicate and either updates the existing item or adds the new item. Returns true if an existing item was updated, false if the item was newly added.
- `void AddRange(IEnumerable<T> items)` - Adds multiple items to the list in a single batch operation. Only one collection change notification is raised after all items are added.
- `void BeginBatchUpdate()` - Begins a batch update operation. Collection change notifications are suppressed until EndBatchUpdate() is called. Can be nested.
- `void Clear()` - Clears all items from the list.
- `bool Contains(T item)` - Determines whether the list contains the specified item.
- `void Dispose()`
- `void EndBatchUpdate()` - Ends a batch update operation. If this was the outermost batch operation, a single Reset notification is raised if any changes occurred.
- `int FindIndex(Func<T, bool> predicate)` - Finds the index of the first item that matches the predicate. Returns -1 if no match is found.
- `T FirstOrDefault(Func<T, bool> predicate)` - Returns the first item that matches the predicate, or default if not found.
- `IEnumerator<T> GetEnumerator()`
- `bool Remove(T item)` - Removes the first occurrence of the specified item. Returns true if the item was found and removed.
- `bool Remove(Predicate<T> match)` - Removes the first item matching the predicate atomically under a write lock. Returns true if an item was removed, false if no match was found.
- `void RemoveAt(int index)` - Removes the item at the specified index.
- `void RemoveRange(IEnumerable<T> items)` - Removes multiple items in a single batch operation. Only one collection change notification is raised after all items are removed.
- `void ReplaceAll(IEnumerable<T> items)` - Clears the list and replaces it with new items in a single batch operation. Only one collection change notification is raised after completion.
- `T[] ToArray()` - Copies the list to a new array.
- `bool Update(Func<T, bool> predicate, T newValue)` - Updates an item at the specified index found by a predicate. Returns true if an item was found and updated.

---

## SimpleDiscordNet.Logging

### LogLevel

`enum`

Values: `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical`

### LogMessage

`class`

**Constructors**

- `LogMessage(DateTimeOffset Timestamp, LogLevel Level, string Message, Exception? Exception = null)`

**Properties**

- `Exception? Exception`
- `LogLevel Level`
- `string Message`
- `DateTimeOffset Timestamp`

### NativeLogger

`class`

**Constructors**

- `NativeLogger(LogLevel minimumLevel, Action<LogMessage>? sink = null)` - Creates a logger with the given minimum level and optional sink callback.

**Events**

- `EventHandler<LogMessage> Logged`

**Methods**

- `void Log(LogLevel level, string message, Exception? exception = null)` - Writes a log message if the level meets the configured minimum.

---

## SimpleDiscordNet.Sharding

### ShardCalculator

`static class`

Utility for calculating which shard a guild belongs to using Discord's formula. Uses span-based operations for zero-allocation calculations.

**Methods**

- `static int CalculateShardId(ReadOnlySpan<char> guildId, int totalShards)` - Calculates which shard a guild belongs to using Discord's formula: (guild_id >> 22) % num_shards. Uses ReadOnlySpan for zero-allocation parsing.
- `static int CalculateShardId(string guildId, int totalShards)` - Calculates which shard a guild belongs to (string overload).

### ShardContextAttribute

`class` : `Attribute`

Attribute to inject shard information into command handler parameters. The source generator automatically provides the shard handling the interaction.

### ShardInfo

`class`

Provides information about a single shard connection. Accessible via [ShardContext] attribute in commands or bot.Shards property.

**Properties**

- `int CommandsPerSecond` - Commands per second being processed by this shard.
- `int EventsPerSecond` - Current events per second being processed by this shard. Includes message creates, updates, reactions, etc.
- `int GuildCount` - Number of guilds (servers) this shard currently handles.
- `IReadOnlyList<string> GuildIds` - Read-only list of guild IDs assigned to this shard.
- `string? HostUrl` - URL of the process/machine hosting this shard (distributed mode only). Null in single-process mode.
- `int Id` - This shard's unique ID (0-indexed).
- `int Latency` - Discord gateway latency in milliseconds (round-trip time for heartbeat). Lower is better. Typical values: 30-100ms.
- `ShardStatus Status` - Current connection status of this shard.
- `int Total` - Total number of shards across all processes.

### ShardMode

`enum`

Sharding mode for the Discord bot.

Values: `SingleProcess`, `Distributed`

### ShardStatus

`enum`

Current connection status of a shard.

Values: `Disconnected`, `Connecting`, `Connected`, `Ready`, `Reconnecting`, `Failed`

---

## SimpleDiscordNet.Models.Requests

### MessageReference

`class`

**Properties**

- `string? channel_id`
- `bool? fail_if_not_exists`
- `string? guild_id`
- `string? message_id`
- `int? type` - 0 for a reply, 1 for a forward.

### ModifyGuildMemberRequest

`class`

Request payload for modifying a guild member.

**Properties**

- `ulong? channel_id` - ID of channel to move member to (if they are connected to voice).
- `string? communication_disabled_until` - When the member's timeout will expire (ISO8601 timestamp). Set to null to remove timeout.
- `bool? deaf` - Whether the member is deafened in voice channels.
- `int? flags` - Member flags (bit set).
- `bool? mute` - Whether the member is muted in voice channels.
- `string? nick` - The member's nickname.
- `ulong[]? roles` - Array of role IDs the member is assigned.
