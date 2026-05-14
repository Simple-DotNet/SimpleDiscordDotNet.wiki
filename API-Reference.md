# API Reference

Complete API documentation for SimpleDiscordNet.

> **Performance Note:** SimpleDiscordNet is memory-optimized with Span<T> and Memory<T> APIs, achieving 30-50% less GC pressure. See [Performance Optimizations](Performance-Optimizations) for details.

## Core Classes

### DiscordBot

The main bot client.

**Namespace:** `SimpleDiscordNet.Core`

#### Constructor

```csharp
public DiscordBot(DiscordBotOptions options)
```

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `BotUser` | `DiscordUser?` | The bot's user object |
| `Permissions` | `ICommandPermissions` | **🆕 v1.8.0:** Manage custom per-guild command permissions |

#### Methods

```csharp
Task StartAsync()
Task StopAsync()
Task<Guild> GetGuildAsync(ulong guildId, bool useCache = true)
Task<Channel> GetChannelAsync(ulong channelId, bool useCache = true)
Task<User> GetUserAsync(ulong userId, bool useCache = true)
Task<Member> GetGuildMemberAsync(ulong guildId, ulong userId, bool useCache = true)
Task<IEnumerable<Channel>> GetGuildChannelsAsync(ulong guildId, bool useCache = true)
Task<IEnumerable<Role>> GetGuildRolesAsync(ulong guildId, bool useCache = true)
```

#### 🆕 v1.9.0: Presence & Status

```csharp
Task SetStatusAsync(PresenceStatus status)                     // online, idle, dnd, invisible
Task SetStatusAsync(string status)                             // "online", "dnd", "idle", "invisible"
Task SetGameAsync(string name)                                 // "Playing {name}"
Task SetWatchingAsync(string name)                             // "Watching {name}"
Task SetListeningAsync(string name)                            // "Listening to {name}"
Task SetStreamingAsync(string name, string url)                // "Streaming {name}"
Task SetCompetingAsync(string name)                            // "Competing in {name}"
Task SetPresenceAsync(string status, BotActivity[]? activities)
```

#### 🆕 v1.9.0: Commands

```csharp
Task SyncGlobalCommandsAsync(CancellationToken ct = default)   // Register globally (up to 1hr to propagate)
Task SyncSlashCommandsAsync(IEnumerable<string> guildIds)      // Register per-guild (instant)
```

#### 🆕 v1.9.0: Guild Management

```csharp
Task<DiscordGuild?> ModifyGuildAsync(string guildId, string? name = null, ...)
Task<int?> PruneMembersAsync(string guildId, int days = 7, string[]? includeRoles = null)
Task<int?> GetPruneCountAsync(string guildId, int days = 7, string[]? includeRoles = null)
Task LeaveGuildAsync(string guildId, CancellationToken ct = default)
```

#### 🆕 v1.9.0: Webhooks, Emojis, Stickers, Invites

```csharp
// Webhooks
Task CreateWebhookAsync(string channelId, string name, string? avatarUrl = null)
Task<IEnumerable<DiscordWebhook>> GetChannelWebhooksAsync(string channelId)
Task<IEnumerable<DiscordWebhook>> GetGuildWebhooksAsync(string guildId)
Task ModifyWebhookAsync(string webhookId, string? name = null, string? avatarUrl = null)
Task DeleteWebhookAsync(string webhookId)

// Emojis
Task<DiscordEmoji?> CreateEmojiAsync(string guildId, string name, string imageBase64)
Task<DiscordEmoji?> ModifyEmojiAsync(string guildId, string emojiId, string? name = null)
Task DeleteEmojiAsync(string guildId, string emojiId)

// Stickers
Task<IEnumerable<DiscordSticker>> GetGuildStickersAsync(string guildId)
Task<DiscordSticker?> CreateStickerAsync(string guildId, string name, string description, string tags, string fileData)
Task DeleteStickerAsync(string guildId, string stickerId)

// Invites
Task<DiscordInvite?> CreateInviteAsync(string channelId, int? maxAge = null, int? maxUses = null)
Task<IEnumerable<DiscordInvite>> GetChannelInvitesAsync(string channelId)
Task<IEnumerable<DiscordInvite>> GetGuildInvitesAsync(string guildId)
```

#### 🆕 v1.9.0: Bot User & Interaction Followups

```csharp
Task<DiscordUser?> ModifyCurrentUserAsync(string? username = null, string? avatarBase64 = null)

// Interaction followup management (on InteractionContext)
Task<DiscordMessage?> GetOriginalResponseAsync()
Task<DiscordMessage?> EditOriginalResponseAsync(string content = "", EmbedBuilder? embed = null)
Task DeleteOriginalResponseAsync()
Task<DiscordMessage?> EditFollowupAsync(string messageId, string content = "", EmbedBuilder? embed = null)
Task DeleteFollowupAsync(string messageId)
```

#### 🆕 v1.9.0: Stage Instances, Scheduled Events, Auto-Mod

```csharp
// Stage instances
Task<DiscordStageInstance?> CreateStageInstanceAsync(string channelId, string topic, int? privacyLevel = null)
Task<DiscordStageInstance?> ModifyStageInstanceAsync(string channelId, string? topic = null)
Task DeleteStageInstanceAsync(string channelId)

// Scheduled events
Task<DiscordScheduledEvent?> CreateScheduledEventAsync(string guildId, object eventPayload)
Task<DiscordScheduledEvent?> ModifyScheduledEventAsync(string guildId, string eventId, object eventPayload)
Task DeleteScheduledEventAsync(string guildId, string eventId)

// Auto-moderation
Task<IEnumerable<DiscordAutoModerationRule>> GetAutoModerationRulesAsync(string guildId)
Task<DiscordAutoModerationRule?> CreateAutoModerationRuleAsync(string guildId, object rulePayload)
Task<DiscordAutoModerationRule?> ModifyAutoModerationRuleAsync(string guildId, string ruleId, object rulePayload)
Task DeleteAutoModerationRuleAsync(string guildId, string ruleId)
```

### DiscordBotOptions

Configuration options for the bot.

**Namespace:** `SimpleDiscordNet.Core`

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `Token` | `string` | Yes | Bot token |
| `Intents` | `DiscordIntents` | Yes | Gateway intents |
| `JsonOptions` | `JsonSerializerOptions` | No | JSON serialization options |
| `TimeProvider` | `TimeProvider?` | No | Time provider for testing |
| `PreloadGuilds` | `bool` | No | Preload guilds on start (default: true) |
| `PreloadChannels` | `bool` | No | Preload channels on start (default: true) |
| `PreloadMembers` | `bool` | No | Preload members on start (default: false) |
| `AutoLoadFullGuildData` | `bool` | No | Auto-load complete guild data after GUILD_CREATE (default: true) |
| `DevelopmentMode` | `bool` | No | Enable development mode with instant command sync (default: false) |
| `DevelopmentGuildIds` | `List<string>` | No | Guild IDs for development mode command sync |
| `SynchronizationContext` | `SynchronizationContext?` | No | **🆕 v1.6.0:** Context for UI thread marshaling of observable collection notifications |
| `LogSink` | `Action<LogMessage>?` | No | Custom log sink for mirroring logs |
| `MinimumLogLevel` | `LogLevel` | No | Minimum log level to emit (default: Trace) |

## Commands

### CommandService

Handles command registration and execution.

**Namespace:** `SimpleDiscordNet.Commands`

#### Constructor

```csharp
public CommandService(IDiscordBot bot)
```

#### Methods

```csharp
void RegisterCommands(Assembly assembly)
Task SyncCommandsAsync(ulong? guildId = null)
Task<IEnumerable<ApplicationCommand>> GetGlobalCommandsAsync()
Task<IEnumerable<ApplicationCommand>> GetGuildCommandsAsync(ulong guildId)
```

### Attributes

#### SlashCommandAttribute

Define a slash command.

```csharp
[SlashCommand(string name, string description)]
```

#### SlashCommandGroupAttribute

Define a command group.

```csharp
[SlashCommandGroup(string name, string description)]
```

#### SlashCommandSubGroupAttribute

**🆕 v1.8.3:** Define a subcommand group (requires a top-level group).

```csharp
[SlashCommandSubGroup(string name, string description)]
```

#### NoDeferAttribute

Disable automatic deferral for a command.

```csharp
[NoDefer]
```

#### EphemeralAttribute

Make responses ephemeral (private).

```csharp
[Ephemeral]
```

#### UserContextMenuAttribute 🆕 v1.9.0

Define a user context menu command (right-click user).

```csharp
[UserContextMenu(string name)]
```

#### MessageContextMenuAttribute 🆕 v1.9.0

Define a message context menu command (right-click message).

```csharp
[MessageContextMenu(string name)]
```

#### AutocompleteAttribute 🆕 v1.9.0

Define an autocomplete handler for a command option.

```csharp
[Autocomplete(string commandName, string optionName)]
```

**Example:**
```csharp
[Autocomplete("search", "query")]
public IEnumerable<CommandChoice> SearchAutocomplete(InteractionContext ctx)
{
    string partial = ctx.GetOption("query") ?? "";
    return Database.Search(partial).Select(r => new CommandChoice { name = r.Name, value = r.Value });
}
```

---

```csharp
[RequirePermissions(PermissionFlags permissions)]
```

**Example:**
```csharp
[RequirePermissions(PermissionFlags.BanMembers)]
[SlashCommand("ban", "Ban a user")]
public async Task BanCommand(InteractionContext ctx, DiscordUser user)
{
    await ctx.RespondAsync($"Banning {user.Username}...");
}
```

See **[Command Permissions](Permissions)** for complete guide.

#### CommandOptionAttribute

Define command parameter options with constraints.

**Namespace:** `SimpleDiscordNet.Commands`

```csharp
[CommandOption(string name, string description)]
```

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `Name` | `string` | Option name (lowercase, 1-32 chars) |
| `Description` | `string` | Option description |
| `Required` | `bool?` | Override required/optional behavior |
| `MinLength` | `int?` | Minimum string length (STRING type) |
| `MaxLength` | `int?` | Maximum string length (STRING type) |
| `MinValue` | `double?` | Minimum numeric value (INTEGER/NUMBER types) |
| `MaxValue` | `double?` | Maximum numeric value (INTEGER/NUMBER types) |
| `ChannelTypes` | `string?` | Comma-separated channel type IDs (CHANNEL type) |
| `Choices` | `string?` | Predefined choices in format "Display:value,Display2:value2" |
| `Autocomplete` | `bool` | Enable autocomplete (requires handler) |

**Supported Parameter Types:**
- `string` → Discord STRING (type 3)
- `int`, `long`, `ulong` → Discord INTEGER (type 4) - **v1.4.3:** Added `ulong` support
- `bool` → Discord BOOLEAN (type 5)
- `User` → Discord USER (type 6)
- `Channel` → Discord CHANNEL (type 7)
- `Role` → Discord ROLE (type 8)
- `double`, `float` → Discord NUMBER (type 10)

**Note (v1.4.3+):** The `[CommandOption]` attribute is now **optional**. Parameters without it will be auto-detected from the method signature, using the parameter name as the option name and "option" as the description.

**Example:**

```csharp
[SlashCommand("profile", "Update profile")]
public async Task ProfileAsync(
    InteractionContext ctx,
    [CommandOption("name", "Display name", MinLength = 2, MaxLength = 32)]
    string name,
    [CommandOption("age", "Your age", MinValue = 13, MaxValue = 120)]
    int age,
    [CommandOption("size", "T-shirt size", Choices = "Small:S,Medium:M,Large:L")]
    string size)
{
    await ctx.RespondAsync($"Profile: {name}, {age}, {size}");
}
```

#### CommandChoiceAttribute

Define individual choices for command options (alternative to Choices property).

**Namespace:** `SimpleDiscordNet.Commands`

```csharp
[CommandChoice(string name, object value)]
```

**Parameters:**
- `name` - Display name shown to user (1-100 chars)
- `value` - Actual value sent to command (must match parameter type: string, int, long, or double)

**Usage:**
- Use `[AttributeUsage(AllowMultiple = true)]` to add multiple choices
- Takes precedence over `Choices` property if both are specified
- Limited to 25 choices maximum per option

**Example:**

```csharp
[SlashCommand("greet", "Greet someone")]
public async Task GreetAsync(
    InteractionContext ctx,
    [CommandOption("style", "Greeting style")]
    [CommandChoice("Formal", "formal")]
    [CommandChoice("Casual", "casual")]
    [CommandChoice("Enthusiastic", "enthusiastic")]
    string style = "casual")
{
    await ctx.RespondAsync($"Hello! (Style: {style})");
}
```

### InteractionContext

Context for command execution with direct access to entities.

**Namespace:** `SimpleDiscordNet.Commands`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `InteractionId` | `string` | Unique interaction identifier |
| `InteractionToken` | `string` | Token for followup messages |
| `ApplicationId` | `string` | Bot's application ID |
| `GuildId` | `string?` | Guild ID (null in DMs) |
| `ChannelId` | `string?` | Channel ID where interaction occurred |
| `User` | `DiscordUser?` | The user who triggered this interaction |
| `Member` | `DiscordMember?` | **v1.4.0:** Member object (null in DMs) |
| `Guild` | `DiscordGuild?` | **v1.4.0:** Guild object (null in DMs) |
| `Channel` | `DiscordChannel?` | Current channel (from cache) |
| `ShardId` | `int?` | Shard ID if using sharding |

#### Response Methods

```csharp
// Basic responses
Task RespondAsync(string content = "", EmbedBuilder? embed = null,
    bool ephemeral = false, string? fileName = null,
    ReadOnlyMemory<byte>? fileData = null, CancellationToken ct = default)
Task RespondAsync(MessageBuilder builder, bool ephemeral = false, CancellationToken ct = default)

// Deferred / followup
Task DeferAsync(bool ephemeral = false, CancellationToken ct = default)
Task FollowupAsync(string content = "", EmbedBuilder? embed = null,
    bool? ephemeral = null, CancellationToken ct = default)
Task FollowupAsync(MessageBuilder builder, bool? ephemeral = null, CancellationToken ct = default)  // 🆕 v1.10.9

// Edit responses
Task<DiscordMessage?> EditOriginalResponseAsync(string content = "", EmbedBuilder? embed = null,
    CancellationToken ct = default)
Task<DiscordMessage?> EditOriginalResponseAsync(MessageBuilder builder, CancellationToken ct = default)  // 🆕 v1.10.9
Task<DiscordMessage?> EditFollowupAsync(string messageId, string content = "",
    EmbedBuilder? embed = null, CancellationToken ct = default)
Task<DiscordMessage?> EditFollowupAsync(string messageId, MessageBuilder builder,
    CancellationToken ct = default)  // 🆕 v1.10.9

// Delete
Task DeleteOriginalResponseAsync(CancellationToken ct = default)
Task DeleteFollowupAsync(string messageId, CancellationToken ct = default)

// Update component messages
Task UpdateMessageAsync(string content, IEnumerable<IComponent>? components = null,
    string? fileName = null, ReadOnlyMemory<byte>? fileData = null,
    CancellationToken ct = default)  // 🆕 v1.10.9: file params
Task UpdateMessageAsync(MessageBuilder builder, CancellationToken ct = default)

// Convenience aliases
Task ReplyAsync(string content, bool ephemeral = false, CancellationToken ct = default)
Task ReplyEphemeralAsync(string content = "", EmbedBuilder? embed = null, CancellationToken ct = default)
Task ReplyWithEmbedAsync(string content = "", EmbedBuilder? embed = null,
    bool ephemeral = false, CancellationToken ct = default)
Task ReplyWithButtonsAsync(string content, params Button[] buttons)
```

**🆕 v1.10.9 File Attachment Notes:**
- `RespondAsync` and `UpdateMessageAsync` auto-defer when files are present (Discord doesn't support files on type 4/7 callbacks)
- `FollowupAsync` and `EditFollowupAsync` with `MessageBuilder` support multipart file uploads
- Use `MessageBuilder.AddFile(fileName, bytes)` for multiple files
- Use `fileName`/`fileData` params on string-based methods for a single file

**Component Helpers:**
```csharp
string? GetSelectedValue()                          // Get first selected value from select menu
IReadOnlyList<string> SelectedValues { get; }       // All selected values

// 🆕 v1.5.0: Resolved entity access
IEnumerable<DiscordUser> GetResolvedUsers()         // All users from user select
IEnumerable<DiscordMember> GetResolvedMembers()     // All members from user select
IEnumerable<DiscordRole> GetResolvedRoles()         // All roles from role select
IEnumerable<DiscordChannel> GetResolvedChannels()   // All channels from channel select

DiscordUser? GetResolvedUser(string userId)         // Specific user by ID
DiscordMember? GetResolvedMember(string userId)     // Specific member by ID
DiscordRole? GetResolvedRole(string roleId)         // Specific role by ID
DiscordChannel? GetResolvedChannel(string channelId) // Specific channel by ID

bool IsSelectMenu()                                  // Check if select menu interaction
bool IsButton()                                      // Check if button interaction
int? GetComponentType()                              // Get component type (2=button, 3-8=selects)
```

**Modal Helpers:**
```csharp
string? GetModalValue(string customId)              // Get text input value from modal
Task OpenModalAsync(string customId, string title, params IComponent[] actionRows)
```

## 🆕 v1.8.0: Command Permissions

### ICommandPermissions

Interface for managing custom per-guild command permissions at runtime.

**Namespace:** `SimpleDiscordNet.Commands`

#### Methods

```csharp
// Register custom permission check for command in guild
void RegisterGuildRule(string guildId, string commandName,
    Func<InteractionContext, bool> permissionCheck);

// Remove rules for specific command in guild
void ClearGuildRule(string guildId, string commandName);

// Remove all rules for guild
void ClearAllGuildRules(string guildId);

// Check if user has permission (called automatically by framework)
bool CheckPermission(string? guildId, string commandName,
    InteractionContext context);
```

#### Access via DiscordBot

```csharp
ICommandPermissions permissions = bot.Permissions;
```

#### Example Usage

```csharp
// Simple role check
bot.Permissions.RegisterGuildRule("123456789", "ban", ctx =>
    ctx.Member?.Roles.Any(r => r.Id == "moderator_role") ?? false);

// Complex logic
bot.Permissions.RegisterGuildRule("123456789", "admin", ctx =>
{
    bool hasRole = ctx.Member?.Roles.Any(r => r.Name == "Admin") ?? false;
    bool accountOld = (DateTimeOffset.UtcNow - ctx.User.CreatedAt).TotalDays >= 30;
    return hasRole && accountOld;
});

// Load from database
var guildConfigs = await database.GetGuildConfigsAsync();
foreach (var config in guildConfigs)
{
    var allowedRoles = config.ModeratorRoleIds.ToHashSet();
    bot.Permissions.RegisterGuildRule(config.GuildId, "ban", ctx =>
        ctx.Member?.Roles.Any(r => allowedRoles.Contains(r.Id)) ?? false);
}
```

See **[Command Permissions](Permissions)** for complete documentation.

---

## Entities

### Guild

Represents a Discord guild (server).

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `ulong` | Guild ID |
| `Name` | `string` | Guild name |
| `IconUrl` | `string` | Guild icon URL |
| `Owner` | `User` | Guild owner |
| `OwnerId` | `ulong` | Owner's user ID |
| `MemberCount` | `int` | Total member count |
| `Channels` | `IReadOnlyList<Channel>` | All channels |
| `Roles` | `IReadOnlyList<Role>` | All roles |
| `CreatedAt` | `DateTimeOffset` | When guild was created |

#### Methods

```csharp
Task<Member> GetMemberAsync(ulong userId, bool useCache = true)
Task<Channel> GetChannelAsync(ulong channelId, bool useCache = true)
Task<Role> GetRoleAsync(ulong roleId, bool useCache = true)
Task<IEnumerable<Member>> GetMembersAsync()
Task<Channel> CreateChannelAsync(string name, ChannelType type)
Task<Role> CreateRoleAsync(string name, DiscordColor color, PermissionFlags permissions)
Task LeaveAsync()
```

### Channel

Represents a Discord channel.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `ulong` | Channel ID |
| `Name` | `string` | Channel name |
| `Type` | `ChannelType` | Channel type |
| `GuildId` | `ulong?` | Guild ID (null for DMs) |
| `Position` | `int` | Channel position |
| `Topic` | `string` | Channel topic |

#### Methods

**Basic Operations:**
```csharp
Task<Message> SendMessageAsync(string content = null, Embed embed = null)
Task<Message> SendMessageAsync(MessageBuilder builder)
Task<Message> GetMessageAsync(ulong messageId)
Task DeleteAsync()
Task ModifyAsync(string name = null, string topic = null, int? position = null)
```

**🆕 v1.5.0: Message Operations:**
```csharp
Task<IEnumerable<DiscordMessage>> GetMessagesAsync(int limit, string? before = null, string? after = null)
Task BulkDeleteMessagesAsync(int count)  // Delete 2-100 recent messages (< 14 days old)
```

**Permission Management (v1.4.3+):**
```csharp
// Add/remove single permissions
Task AddPermissionAsync(ulong targetId, PermissionFlags permission, bool isRole = true)
Task RemovePermissionAsync(ulong targetId, PermissionFlags permission, bool isRole = true)
Task DenyPermissionAsync(ulong targetId, PermissionFlags permission, bool isRole = true)

// Modify multiple permissions
Task ModifyPermissionsAsync(ulong targetId, PermissionFlags? allow = null, PermissionFlags? deny = null, bool isRole = true)

// Delete all overwrites
Task DeletePermissionOverwriteAsync(ulong targetId)

// Read permissions
ChannelPermissionOverwrite? GetOverwrite(ulong id)
IEnumerable<ChannelPermissionOverwrite> GetRoleOverwrites()
IEnumerable<ChannelPermissionOverwrite> GetMemberOverwrites()
```

### User

Represents a Discord user.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `ulong` | User ID |
| `Username` | `string` | Username |
| `Discriminator` | `string` | User discriminator |
| `AvatarUrl` | `string` | Avatar URL |
| `IsBot` | `bool` | Whether user is a bot |
| `CreatedAt` | `DateTimeOffset` | When account was created |
| `Mention` | `string` | User mention string |

#### Methods

```csharp
Task<Channel> CreateDmAsync()
Task<Message> SendMessageAsync(string content = null, Embed embed = null)
```

### Member

Represents a guild member.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `User` | `User` | User object |
| `Guild` | `Guild` | Parent guild |
| `Nickname` | `string` | Member nickname |
| `Roles` | `IReadOnlyList<Role>` | Member roles |
| `JoinedAt` | `DateTimeOffset` | When member joined |
| `Permissions` | `PermissionFlags` | Member permissions |

#### Methods

**Role Management:**
```csharp
Task AddRoleAsync(Role role)
Task RemoveRoleAsync(Role role)
Task ModifyAsync(string nickname = null)
Task KickAsync(string reason = null)
Task BanAsync(int deleteMessageDays = 0, string reason = null)
```

**Channel Permissions (v1.4.3+):**
```csharp
Task AddChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission)
Task RemoveChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission)
Task DenyChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission)
Task ModifyChannelPermissionsAsync(DiscordChannel channel, PermissionFlags? allow = null, PermissionFlags? deny = null)
Task DeleteChannelPermissionOverwriteAsync(DiscordChannel channel)
```

### Role

Represents a guild role.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `ulong` | Role ID |
| `Name` | `string` | Role name |
| `Color` | `DiscordColor` | Role color |
| `Position` | `int` | Role position |
| `Permissions` | `PermissionFlags` | Role permissions |
| `IsHoisted` | `bool` | Display separately |
| `IsMentionable` | `bool` | Can be mentioned |

#### Methods

**Basic Operations:**
```csharp
Task ModifyAsync(string name = null, DiscordColor? color = null, PermissionFlags? permissions = null)
Task DeleteAsync()
```

**Channel Permissions (v1.4.3+):**
```csharp
Task AddChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission)
Task RemoveChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission)
Task DenyChannelPermissionAsync(DiscordChannel channel, PermissionFlags permission)
Task ModifyChannelPermissionsAsync(DiscordChannel channel, PermissionFlags? allow = null, PermissionFlags? deny = null)
Task DeleteChannelPermissionOverwriteAsync(DiscordChannel channel)
```

### Message

Represents a Discord message.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `ulong` | Message ID |
| `Content` | `string` | Message content |
| `Author` | `User` | Message author |
| `Channel` | `Channel` | Channel message is in |
| `Guild` | `Guild` | Guild (null if DM) |
| `Timestamp` | `DateTimeOffset` | When message was sent |
| `EditedTimestamp` | `DateTimeOffset?` | When message was edited |
| `MentionedUsers` | `IReadOnlyList<User>` | Mentioned users |
| `MentionedRoles` | `IReadOnlyList<Role>` | Mentioned roles |
| `Embeds` | `IReadOnlyList<Embed>` | Message embeds |

#### Methods

```csharp
Task DeleteAsync()
Task ModifyAsync(string content = null, Embed embed = null)
Task AddReactionAsync(Emoji emoji)
Task RemoveReactionAsync(Emoji emoji)
```

### Webhook 🆕 v1.10.9

Represents a Discord webhook.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `string` | Webhook ID |
| `Type` | `int?` | Webhook type (1=Incoming, 2=Channel Follower, 3=Application) |
| `Guild_Id` | `string?` | Guild ID |
| `Channel_Id` | `string` | Channel ID |
| `User` | `DiscordUser?` | Creator user |
| `Name` | `string?` | Default name |
| `Avatar` | `string?` | Default avatar hash |
| `Token` | `string?` | Webhook token |
| `Application_Id` | `string?` | Bot application ID |
| `Url` | `string?` | Webhook URL |

### Sticker 🆕 v1.10.9

Represents a Discord sticker.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `string` | Sticker ID |
| `Pack_Id` | `string?` | Parent pack ID |
| `Name` | `string` | Sticker name |
| `Description` | `string?` | Sticker description |
| `Tags` | `string?` | Autocomplete/suggestion tags |
| `Asset` | `string?` | Asset hash |
| `Type` | `int?` | Sticker type (1=Standard, 2=Guild) |
| `Format_Type` | `int?` | Format type (1=PNG, 2=APNG, 3=Lottie, 4=GIF) |
| `Available` | `bool?` | Whether sticker is usable |
| `Guild_Id` | `string?` | Guild ID |
| `User` | `DiscordUser?` | Creator user |
| `Sort_Value` | `int?` | Sort order |

### Invite 🆕 v1.10.9

Represents a Discord invite.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Code` | `string` | Invite code |
| `Guild` | `DiscordGuild?` | Partial guild object |
| `Channel` | `DiscordChannel?` | Partial channel object |
| `Inviter` | `DiscordUser?` | User who created the invite |
| `Target_Type` | `int?` | Target type (1=Stream, 2=Embedded Application) |
| `Target_User` | `DiscordUser?` | Target user |
| `Approximate_Presence_Count` | `int?` | Approx online members |
| `Approximate_Member_Count` | `int?` | Approx total members |
| `Expires_At` | `DateTimeOffset?` | Expiration time |

### StageInstance 🆕 v1.10.9

Represents a Discord stage instance.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `string` | Stage instance ID |
| `Guild_Id` | `string` | Guild ID |
| `Channel_Id` | `string` | Stage channel ID |
| `Topic` | `string` | Stage topic |
| `Privacy_Level` | `int?` | Privacy level (1=Public, 2=Guild Only) |
| `Discoverable_Disabled` | `bool?` | Whether discoverable is disabled |
| `Guild_Scheduled_Event_Id` | `string?` | Associated scheduled event ID |

### ScheduledEvent 🆕 v1.10.9

Represents a Discord guild scheduled event.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `string` | Event ID |
| `Guild_Id` | `string` | Guild ID |
| `Channel_Id` | `string?` | Channel ID (null for EXTERNAL events) |
| `Creator_Id` | `string?` | Creator user ID |
| `Name` | `string` | Event name |
| `Description` | `string?` | Event description |
| `Scheduled_Start_Time` | `DateTimeOffset?` | Start time |
| `Scheduled_End_Time` | `DateTimeOffset?` | End time |
| `Privacy_Level` | `int?` | Privacy level (2=Guild Only) |
| `Status` | `int?` | 1=Scheduled, 2=Active, 3=Completed, 4=Canceled |
| `Entity_Type` | `int?` | 1=Stage, 2=Voice, 3=External |
| `Entity_Id` | `string?` | Entity ID |
| `Creator` | `DiscordUser?` | Event creator |
| `User_Count` | `int?` | Interested user count |
| `Image` | `string?` | Cover image hash |

### AutoModerationRule 🆕 v1.10.9

Represents a Discord auto-moderation rule.

**Namespace:** `SimpleDiscordNet.Entities`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `string` | Rule ID |
| `Guild_Id` | `string` | Guild ID |
| `Name` | `string` | Rule name |
| `Creator_Id` | `string` | Creator user ID |
| `Event_Type` | `int?` | 1=Message Send, 2=Member Update |
| `Trigger_Type` | `int?` | 1=Keyword, 2=Spam, 3=Keyword Preset, 4=Mention Spam |
| `Enabled` | `bool?` | Whether rule is enabled |
| `Exempt_Roles` | `string[]?` | Role IDs exempt from rule |
| `Exempt_Channels` | `string[]?` | Channel IDs exempt from rule |

## 🆕 Observable Collections (v1.6.0)

### ObservableConcurrentDictionary<TKey, TValue>

Thread-safe observable dictionary for UI binding.

**Namespace:** `SimpleDiscordNet.Collections`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Keys` | `IEnumerable<TKey>` | All keys in dictionary |
| `Values` | `IEnumerable<TValue>` | All values in dictionary |
| `Count` | `int` | Number of items |
| `this[TKey key]` | `TValue` | Get/set by key |

#### Events

```csharp
event NotifyCollectionChangedEventHandler? CollectionChanged
event PropertyChangedEventHandler? PropertyChanged
```

#### Methods

**Dictionary Operations:**
```csharp
bool TryAdd(TKey key, TValue value)
bool TryGetValue(TKey key, out TValue value)
bool TryRemove(TKey key, out TValue value)
bool TryUpdate(TKey key, TValue newValue, TValue comparisonValue)
TValue AddOrUpdate(TKey key, TValue addValue, Func<TKey, TValue, TValue> updateValueFactory)
TValue GetOrAdd(TKey key, TValue value)
TValue GetOrAdd(TKey key, Func<TKey, TValue> valueFactory)
void Clear()
bool ContainsKey(TKey key)
```

**Batch Operations:**
```csharp
void BeginBatchUpdate()                                    // Suppress notifications
void EndBatchUpdate()                                      // Resume notifications and fire single event
void AddOrUpdateRange(IEnumerable<KeyValuePair<TKey, TValue>> items)  // Batch insert/update
void ReplaceAll(IEnumerable<KeyValuePair<TKey, TValue>> items)        // Replace entire contents
```

**Example:**
```csharp
var guilds = DiscordContext.LiveGuilds;

// Batch operations for large updates
guilds.BeginBatchUpdate();
foreach (var guild in newGuilds)
    guilds.AddOrUpdate(guild.Id, guild, (_, _) => guild);
guilds.EndBatchUpdate();  // Single UI update
```

### ObservableConcurrentList<T>

Thread-safe observable list for UI binding.

**Namespace:** `SimpleDiscordNet.Collections`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Count` | `int` | Number of items |
| `this[int index]` | `T` | Get by index |

#### Events

```csharp
event NotifyCollectionChangedEventHandler? CollectionChanged
event PropertyChangedEventHandler? PropertyChanged
```

#### Methods

**List Operations:**
```csharp
void Add(T item)
bool Remove(T item)
void RemoveAt(int index)
void Clear()
bool Contains(T item)
int IndexOf(T item)
int FindIndex(Predicate<T> match)
T? Find(Predicate<T> match)
T[] ToArray()
```

**Batch Operations:**
```csharp
void AddRange(IEnumerable<T> items)              // Batch add with single notification
void ReplaceAll(IEnumerable<T> items)            // Replace entire contents
bool Update(Func<T, bool> predicate, T newValue) // Find and update item
```

**Example:**
```csharp
var channels = DiscordContext.GetLiveChannelsForGuild(guildId);

// Batch operations
channels.AddRange(newChannels);  // Single UI update for all items

// Find and update
channels.Update(c => c.Id == channelId, updatedChannel);
```

### DiscordContext Live Collections

**Namespace:** `SimpleDiscordNet.Context`

#### Live Collection Properties

```csharp
// Dictionary of all guilds (key: guild ID)
public static ObservableConcurrentDictionary<ulong, DiscordGuild>? LiveGuilds { get; }

// All channels flattened (use GetLiveChannelsForGuild for UI binding)
public static IEnumerable<DiscordChannel> LiveChannels { get; }

// All members flattened (use GetLiveMembersForGuild for UI binding)
public static IEnumerable<DiscordMember> LiveMembers { get; }

// Get live observable list for specific guild
public static ObservableConcurrentList<DiscordChannel>? GetLiveChannelsForGuild(ulong guildId)
public static ObservableConcurrentList<DiscordMember>? GetLiveMembersForGuild(ulong guildId)
```

**UI Binding Example:**
```csharp
// WPF ViewModel
public class ServerViewModel
{
    public ServerViewModel(ulong guildId)
    {
        // Bind to live collections - automatically updates UI
        Channels = DiscordContext.GetLiveChannelsForGuild(guildId);
        Members = DiscordContext.GetLiveMembersForGuild(guildId);
    }

    public ObservableConcurrentList<DiscordChannel>? Channels { get; }
    public ObservableConcurrentList<DiscordMember>? Members { get; }
}

// XAML
<ListBox ItemsSource="{Binding Channels}" />
```

**Configure UI Thread Marshaling:**
```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithSynchronizationContext(SynchronizationContext.Current)  // Marshal to UI thread
    .Build();
```

## Embeds

### EmbedBuilder

Build embed messages.

**Namespace:** `SimpleDiscordNet.Primitives`

#### Methods

```csharp
EmbedBuilder WithTitle(string title)
EmbedBuilder WithDescription(string description)
EmbedBuilder WithUrl(string url)
EmbedBuilder WithColor(DiscordColor color)
EmbedBuilder WithTimestamp(DateTimeOffset timestamp)
EmbedBuilder WithFooter(string text, string iconUrl = null)
EmbedBuilder WithImageUrl(string url)
EmbedBuilder WithThumbnailUrl(string url)
EmbedBuilder WithAuthor(string name, string iconUrl = null, string url = null)
EmbedBuilder AddField(string name, string value, bool inline = false)
Embed Build()
```

### DiscordColor

Represents a color in Discord embeds.

**Namespace:** `SimpleDiscordNet.Primitives`

#### Constructor

```csharp
public DiscordColor(byte r, byte g, byte b)
```

#### Static Methods

```csharp
static DiscordColor FromHex(string hex)
static DiscordColor FromRgb(byte r, byte g, byte b)
```

#### Predefined Colors

```csharp
DiscordColor.Default
DiscordColor.Blue
DiscordColor.Green
DiscordColor.Red
DiscordColor.Gold
DiscordColor.Orange
DiscordColor.Purple
DiscordColor.Magenta
// ... and more
```

## Builders & Components

### MessageBuilder

Fluent builder for creating rich messages with content, embeds, components, and file attachments.

**Namespace:** `SimpleDiscordNet.Primitives`

#### Methods

**Content & Embeds:**
```csharp
MessageBuilder WithContent(string content)
MessageBuilder WithEmbed(EmbedBuilder embed)
MessageBuilder WithEmbeds(params EmbedBuilder[] embeds)
```

**Components:**
```csharp
MessageBuilder WithButton(string label, string customId, int style = 1)
MessageBuilder WithLinkButton(string label, string url)
MessageBuilder WithButtons(params Button[] buttons)
MessageBuilder WithSelect(string customId, params SelectOption[] options)
MessageBuilder WithComponents(params IComponent[] components)
```

**🆕 v1.5.0: File Attachments:**
```csharp
MessageBuilder AddFile(string fileName, byte[] data)
MessageBuilder AddFile(string fileName, ReadOnlyMemory<byte> data)
MessageBuilder AddFile(string fileName, MemoryStream stream)
MessageBuilder AddFile(string fileName, Stream stream)
Task<MessageBuilder> AddFileAsync(string fileName, Stream stream, CancellationToken ct = default)
```

**Mentions:**
```csharp
MessageBuilder WithMention(MentionBuilder mentionBuilder)
MessageBuilder WithEveryoneMention()
MessageBuilder WithNoMentions()
```

**Utility:**
```csharp
MessageBuilder Clear()  // Clear all content
string? Content { get; } // Get current content
```

**Example:**
```csharp
var message = new MessageBuilder()
    .WithContent("Here's your report:")
    .AddFile("report.pdf", pdfBytes)
    .WithEmbed(new EmbedBuilder().WithTitle("Summary"))
    .WithButton("Download", "download_btn", style: 3);

await channel.SendMessageAsync(message);
```

### Component Types

#### Button

```csharp
// Action button
var button = new Button("Click Me", "custom_id", style: 1, disabled: false);

// Link button
var linkButton = new Button("Visit Website", "https://example.com");
```

**Styles:** 1=Primary, 2=Secondary, 3=Success, 4=Danger, 5=Link

#### StringSelect

```csharp
var options = new[]
{
    new SelectOption("Label", "value", description: "Optional desc", emojiName: "🎉"),
    new SelectOption("Option 2", "val2")
};

var select = new StringSelect("select_id", options,
    placeholder: "Choose...", min: 1, max: 3);
```

#### UserSelect

```csharp
var userSelect = new UserSelect("user_select",
    placeholder: "Select users...",
    min: 1, max: 5,
    defaultValues: new[] { SelectDefaultValue.User(userId) });
```

#### RoleSelect

```csharp
var roleSelect = new RoleSelect("role_select",
    placeholder: "Select roles...",
    defaultValues: new[] { SelectDefaultValue.Role(roleId) });
```

#### ChannelSelect

```csharp
var channelSelect = new ChannelSelect("channel_select",
    channelTypes: new[] { ChannelType.GuildText },
    placeholder: "Select channel...",
    defaultValues: new[] { SelectDefaultValue.Channel(channelId) });
```

#### MentionableSelect

```csharp
var mentionSelect = new MentionableSelect("mention_select",
    placeholder: "Select users or roles...");
```

### 🆕 v1.5.0: SelectDefaultValue

Pre-populate entity select menus:

```csharp
SelectDefaultValue.User(string userId)
SelectDefaultValue.User(ulong userId)
SelectDefaultValue.Role(string roleId)
SelectDefaultValue.Role(ulong roleId)
SelectDefaultValue.Channel(string channelId)
SelectDefaultValue.Channel(ulong channelId)
```

### ComponentType Enum

```csharp
public enum ComponentType
{
    ActionRow = 1,
    Button = 2,
    StringSelect = 3,
    TextInput = 4,
    UserSelect = 5,
    RoleSelect = 6,
    MentionableSelect = 7,
    ChannelSelect = 8
}
```

## 🆕 v1.8.0: Moderation Methods

All moderation methods support both `string` and `ulong` ID overloads.

### Member Bans

```csharp
// Ban member (deleteMessageDays: 0-7)
Task BanMemberAsync(string guildId, string userId, int? deleteMessageDays = null, CancellationToken ct = default)

// Unban member
Task UnbanMemberAsync(string guildId, string userId, CancellationToken ct = default)

// Get all bans
Task<IEnumerable<DiscordBan>> GetGuildBansAsync(string guildId, CancellationToken ct = default)
Task<IEnumerable<DiscordBan>> GetGuildBansAsync(ulong guildId, CancellationToken ct = default)

// Get specific ban
Task<DiscordBan?> GetGuildBanAsync(string guildId, string userId, CancellationToken ct = default)
Task<DiscordBan?> GetGuildBanAsync(ulong guildId, ulong userId, CancellationToken ct = default)
```

### Member Kicks & Timeouts

```csharp
// Kick member
Task KickMemberAsync(string guildId, string userId, CancellationToken ct = default)

// Timeout member
Task<DiscordMember?> TimeoutMemberAsync(string guildId, string userId, TimeSpan duration, CancellationToken ct = default)
Task<DiscordMember?> TimeoutMemberAsync(ulong guildId, ulong userId, TimeSpan duration, CancellationToken ct = default)

// Remove timeout
Task<DiscordMember?> RemoveTimeoutMemberAsync(string guildId, string userId, CancellationToken ct = default)
Task<DiscordMember?> RemoveTimeoutMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)
```

### Voice Moderation

```csharp
// Mute/unmute in voice
Task<DiscordMember?> MuteMemberAsync(string guildId, string userId, CancellationToken ct = default)
Task<DiscordMember?> MuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)
Task<DiscordMember?> UnmuteMemberAsync(string guildId, string userId, CancellationToken ct = default)
Task<DiscordMember?> UnmuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)

// Deafen/undeafen in voice
Task<DiscordMember?> DeafenMemberAsync(string guildId, string userId, CancellationToken ct = default)
Task<DiscordMember?> DeafenMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)
Task<DiscordMember?> UndeafenMemberAsync(string guildId, string userId, CancellationToken ct = default)
Task<DiscordMember?> UndeafenMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)

// Move/disconnect in voice
Task<DiscordMember?> MoveMemberToVoiceChannelAsync(string guildId, string userId, string channelId, CancellationToken ct = default)
Task<DiscordMember?> MoveMemberToVoiceChannelAsync(ulong guildId, ulong userId, ulong channelId, CancellationToken ct = default)
Task<DiscordMember?> DisconnectMemberFromVoiceAsync(string guildId, string userId, CancellationToken ct = default)
Task<DiscordMember?> DisconnectMemberFromVoiceAsync(ulong guildId, ulong userId, CancellationToken ct = default)
```

### Role Management

```csharp
// Add/remove roles
Task AddRoleToMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)
Task RemoveRoleFromMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)
```

### Audit Logs

```csharp
// Get audit log with filters
Task<DiscordAuditLog?> GetAuditLogAsync(
    string guildId,
    ulong? userId = null,           // Filter by moderator
    int? actionType = null,         // Filter by action (see AuditLogAction enum)
    ulong? before = null,           // Pagination: entries before this ID
    ulong? after = null,            // Pagination: entries after this ID
    int limit = 50,                 // Max entries to return (1-100)
    CancellationToken ct = default)

Task<DiscordAuditLog?> GetAuditLogAsync(
    ulong guildId,
    ulong? userId = null,
    int? actionType = null,
    ulong? before = null,
    ulong? after = null,
    int limit = 50,
    CancellationToken ct = default)
```

### Modify Member (Combined)

```csharp
// Modify multiple member properties at once
Task<DiscordMember?> ModifyGuildMemberAsync(
    string guildId,
    string userId,
    string? nick = null,                                // Change nickname
    IEnumerable<string>? roles = null,                  // Set roles (replaces all)
    bool? mute = null,                                  // Voice mute
    bool? deaf = null,                                  // Voice deafen
    DateTimeOffset? communicationDisabledUntil = null,  // Timeout until
    string? channelId = null,                           // Move to voice channel (null = disconnect)
    CancellationToken ct = default)
```

**See [Moderation Guide](Moderation) for complete examples and best practices.**

## Events

### DiscordEvents

Event subscription system.

**Namespace:** `SimpleDiscordNet.Events`

#### Connection & Logging Events

```csharp
event EventHandler? Connected
event EventHandler<Exception?>? Disconnected
event EventHandler<Exception>? Error
event EventHandler<LogMessage>? Log
```

#### Guild Events

```csharp
event EventHandler<GuildEvent>? GuildAdded
event EventHandler<GuildEvent>? GuildUpdated
event EventHandler<string>? GuildRemoved           // Guild ID
event EventHandler<GuildEvent>? GuildReady         // Fired when guild is fully loaded (requires AutoLoadFullGuildData)
```

#### Channel & Thread Events

```csharp
event EventHandler<ChannelEvent>? ChannelCreated
event EventHandler<ChannelEvent>? ChannelUpdated
event EventHandler<ChannelEvent>? ChannelDeleted
event EventHandler<ThreadEvent>? ThreadCreated
event EventHandler<ThreadEvent>? ThreadUpdated
event EventHandler<ThreadEvent>? ThreadDeleted
```

#### Role Events

```csharp
event EventHandler<RoleEvent>? RoleCreated
event EventHandler<RoleEvent>? RoleUpdated
event EventHandler<RoleEvent>? RoleDeleted
```

#### Message & Reaction Events

```csharp
event EventHandler<MessageUpdateEvent>? MessageUpdated
event EventHandler<MessageEvent>? MessageDeleted
event EventHandler<MessageEvent>? MessagesBulkDeleted
event EventHandler<ReactionEvent>? ReactionAdded
event EventHandler<ReactionEvent>? ReactionRemoved
event EventHandler<ReactionEvent>? ReactionsClearedForEmoji
event EventHandler<MessageEvent>? ReactionsCleared
```

#### Member & Ban Events

```csharp
event EventHandler<MemberEvent>? MemberJoined
event EventHandler<MemberEvent>? MemberUpdated
event EventHandler<MemberEvent>? MemberLeft        // Includes kicks and leaves
event EventHandler<BanEvent>? BanAdded
event EventHandler<BanEvent>? BanRemoved
```

#### User & DM Events

```csharp
event EventHandler<BotUserEvent>? BotUserUpdated
event EventHandler<DirectMessageEvent>? DirectMessageReceived
```

#### Other Gateway Events

```csharp
event EventHandler<GuildEmojisUpdateEvent>? GuildEmojisUpdated
event EventHandler<VoiceStateUpdateEvent>? VoiceStateUpdated
event EventHandler<PresenceUpdateEvent>? PresenceUpdated
event EventHandler<TypingStartEvent>? TypingStarted
event EventHandler<WebhooksUpdateEvent>? WebhooksUpdated
event EventHandler<InviteCreateEvent>? InviteCreated
event EventHandler<InviteDeleteEvent>? InviteDeleted
event EventHandler<GuildIntegrationsUpdateEvent>? GuildIntegrationsUpdated
```

## Enums

### DiscordIntents

Gateway intents flags.

**Namespace:** `SimpleDiscordNet.Primitives`

```csharp
[Flags]
public enum DiscordIntents
{
    None = 0,
    Guilds = 1 << 0,
    GuildMembers = 1 << 1,          // Privileged
    GuildBans = 1 << 2,
    GuildEmojis = 1 << 3,
    GuildIntegrations = 1 << 4,
    GuildWebhooks = 1 << 5,
    GuildInvites = 1 << 6,
    GuildVoiceStates = 1 << 7,
    GuildPresences = 1 << 8,        // Privileged
    GuildMessages = 1 << 9,
    GuildMessageReactions = 1 << 10,
    GuildMessageTyping = 1 << 11,
    DirectMessages = 1 << 12,
    DirectMessageReactions = 1 << 13,
    DirectMessageTyping = 1 << 14,
    MessageContent = 1 << 15,       // Privileged

    AllUnprivileged = Guilds | GuildBans | GuildEmojis | /* ... */,
    All = AllUnprivileged | GuildMembers | GuildPresences | MessageContent
}
```

### PermissionFlags

Discord permissions.

**Namespace:** `SimpleDiscordNet.Primitives`

```csharp
[Flags]
public enum PermissionFlags : ulong
{
    None = 0,
    CreateInstantInvite = 1UL << 0,
    KickMembers = 1UL << 1,
    BanMembers = 1UL << 2,
    Administrator = 1UL << 3,
    ManageChannels = 1UL << 4,
    ManageGuild = 1UL << 5,
    AddReactions = 1UL << 6,
    ViewAuditLog = 1UL << 7,
    SendMessages = 1UL << 11,
    ManageMessages = 1UL << 13,
    MentionEveryone = 1UL << 17,
    ManageRoles = 1UL << 28,
    // ... and more
}
```

### ChannelType

Channel types.

**Namespace:** `SimpleDiscordNet.Models`

```csharp
public enum ChannelType
{
    GuildText = 0,
    Dm = 1,
    GuildVoice = 2,
    GroupDm = 3,
    GuildCategory = 4,
    GuildNews = 5,
    GuildStore = 6,
    GuildNewsThread = 10,
    GuildPublicThread = 11,
    GuildPrivateThread = 12,
    GuildStageVoice = 13
}
```

## Next Steps

- [Getting Started](Getting-Started.md) - Build your first bot
- [Commands](Commands.md) - Create slash commands
- [Events](Events.md) - Handle Discord events
- [Embeds](Embeds.md) - Create rich embeds
