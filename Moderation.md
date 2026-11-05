# Moderation

Complete guide to Discord server moderation features in SimpleDiscordNet v1.8.0+.

## Table of Contents

- [Overview](#overview)
- [Member Bans](#member-bans)
- [Member Kicks](#member-kicks)
- [Timeouts](#timeouts)
- [Voice Moderation](#voice-moderation)
- [Role Management](#role-management)
- [Audit Logs](#audit-logs)
- [Best Practices](#best-practices)

## Overview

SimpleDiscordNet provides a complete set of moderation tools for managing Discord servers. All moderation methods:

- ✅ Support both `string` and `ulong` ID overloads
- ✅ Are 100% AOT/Trim compatible
- ✅ Include XML documentation with examples
- ✅ Return updated member objects where applicable
- ✅ Work with Discord's permission system

## Member Bans

### Ban a Member

Permanently ban a member from the guild.

```csharp
// Ban with message deletion
await bot.BanMemberAsync(guildId, userId, deleteMessageDays: 7);

// Ban without message deletion
await bot.BanMemberAsync(guildId, userId, deleteMessageDays: 0);

// deleteMessageDays must be between 0-7 (throws ArgumentOutOfRangeException if invalid)
```

**Required Permission**: `BAN_MEMBERS`

**Parameters**:
- `guildId` - The guild ID (string or ulong)
- `userId` - The user ID to ban (string or ulong)
- `deleteMessageDays` - Number of days of messages to delete (0-7, optional)

### Unban a Member

Remove a ban to allow the user to rejoin.

```csharp
await bot.UnbanMemberAsync(guildId, userId);
```

**Required Permission**: `BAN_MEMBERS`

### Get All Bans

Retrieve a list of all banned users in a guild.

```csharp
var bans = await bot.GetGuildBansAsync(guildId);

foreach (var ban in bans)
{
    Console.WriteLine($"User: {ban.user.FullUsername}");
    Console.WriteLine($"Reason: {ban.reason ?? "No reason provided"}");
    Console.WriteLine($"User ID: {ban.user.Id}");
    Console.WriteLine();
}
```

**Required Permission**: `BAN_MEMBERS`

**Returns**: `IEnumerable<DiscordBan>`

**DiscordBan Properties**:
- `user` - The banned user (DiscordUser)
- `reason` - Reason for the ban (string?, null if no reason)

### Get Specific Ban

Check if a specific user is banned and get the ban reason.

```csharp
var ban = await bot.GetGuildBanAsync(guildId, userId);

if (ban != null)
{
    Console.WriteLine($"User is banned. Reason: {ban.reason ?? "No reason"}");
}
else
{
    Console.WriteLine("User is not banned");
}
```

**Required Permission**: `BAN_MEMBERS`

**Returns**: `DiscordBan?` (null if user is not banned)

### Banning Many Users at Once

`BulkBanAsync` bans up to 200 users in one request, which is useful during a raid.

```csharp
var result = await guild.BulkBanAsync(userIds, deleteMessageSeconds: 3600, reason: "Raid");

Console.WriteLine($"Banned {result!.Banned_Users.Length}, failed {result.Failed_Users.Length}");
```

**Required Permissions**: `BAN_MEMBERS` and `MANAGE_GUILD`

## Member Kicks

Remove a member from the guild without banning them.

```csharp
await bot.KickMemberAsync(guildId, userId);
```

**Required Permission**: `KICK_MEMBERS`

**Note**: Kicked users can rejoin with a new invite, unlike banned users.

## Timeouts

Timeout (communication disable) a member for a specified duration. Timed out members cannot send messages, react, join voice channels, or start threads.

### Apply Timeout

```csharp
// Timeout for 1 hour
await bot.TimeoutMemberAsync(guildId, userId, TimeSpan.FromHours(1));

// Timeout for 1 day
await bot.TimeoutMemberAsync(guildId, userId, TimeSpan.FromDays(1));

// Maximum timeout is 28 days
await bot.TimeoutMemberAsync(guildId, userId, TimeSpan.FromDays(28));
```

**Required Permission**: `MODERATE_MEMBERS`

### Remove Timeout

```csharp
await bot.RemoveTimeoutMemberAsync(guildId, userId);
```

**Required Permission**: `MODERATE_MEMBERS`

## Voice Moderation

Control member voice channel states and movement.

### Mute/Unmute in Voice

Server mute prevents members from speaking in voice channels.

```csharp
// Mute member in voice
await bot.MuteMemberAsync(guildId, userId);

// Unmute member in voice
await bot.UnmuteMemberAsync(guildId, userId);
```

**Required Permission**: `MUTE_MEMBERS`

**Note**: This is server mute, not self-mute. Member must be connected to voice.

### Deafen/Undeafen in Voice

Server deafen prevents members from hearing others in voice channels.

```csharp
// Deafen member in voice (cannot hear)
await bot.DeafenMemberAsync(guildId, userId);

// Undeafen member in voice (can hear)
await bot.UndeafenMemberAsync(guildId, userId);
```

**Required Permission**: `DEAFEN_MEMBERS`

**Note**: Member must be connected to voice. Server deafen overrides self-deafen.

### Move Member Between Voice Channels

Move a member from one voice channel to another.

```csharp
// Move to specific voice channel
await bot.MoveMemberToVoiceChannelAsync(guildId, userId, targetChannelId);
```

**Required Permission**: `MOVE_MEMBERS`

**Requirements**:
- Member must be connected to a voice channel
- Bot must have permission in both source and target channels
- Target channel must be a voice channel

### Disconnect from Voice

Disconnect a member from their current voice channel.

```csharp
await bot.DisconnectMemberFromVoiceAsync(guildId, userId);
```

**Required Permission**: `MOVE_MEMBERS`

**Note**: This moves the member to "null" channel, effectively disconnecting them.

## Role Management

Add or remove roles from members programmatically.

### Add Role

```csharp
await bot.AddRoleToMemberAsync(guildId, userId, roleId);
```

**Required Permission**: `MANAGE_ROLES`

**Requirements**:
- Bot's highest role must be higher than the role being added
- Target member's highest role must be lower than bot's highest role

### Remove Role

```csharp
await bot.RemoveRoleFromMemberAsync(guildId, userId, roleId);
```

**Required Permission**: `MANAGE_ROLES`

**Requirements**:
- Bot's highest role must be higher than the role being removed
- Target member's highest role must be lower than bot's highest role

## Audit Logs

Access detailed audit logs to track moderation actions and administrative changes.

### Get Audit Logs

```csharp
// Get recent audit log entries (default limit: 50)
var auditLog = await bot.GetAuditLogAsync(guildId);

// Process entries
foreach (var entry in auditLog.audit_log_entries)
{
    Console.WriteLine($"ID: {entry.id}");
    Console.WriteLine($"Action: {(AuditLogAction)entry.action_type}");
    Console.WriteLine($"User: {entry.user_id}");
    Console.WriteLine($"Target: {entry.target_id}");
    Console.WriteLine($"Reason: {entry.reason ?? "No reason"}");
    Console.WriteLine();
}
```

**Required Permission**: `VIEW_AUDIT_LOG`

### Filter by Action Type

```csharp
// Get only ban actions
var banLog = await bot.GetAuditLogAsync(
    guildId,
    actionType: (int)AuditLogAction.MemberBanAdd,
    limit: 100);

// Get only kick actions
var kickLog = await bot.GetAuditLogAsync(
    guildId,
    actionType: (int)AuditLogAction.MemberKick,
    limit: 100);

// Get only timeout actions
var timeoutLog = await bot.GetAuditLogAsync(
    guildId,
    actionType: (int)AuditLogAction.MemberUpdate,
    limit: 100);
```

### Filter by User

```csharp
// Get all actions performed by a specific moderator
var moderatorActions = await bot.GetAuditLogAsync(
    guildId,
    userId: moderatorId,
    limit: 100);
```

### Pagination

```csharp
// Get first page
var firstPage = await bot.GetAuditLogAsync(guildId, limit: 50);

// Get next page using 'before' parameter
ulong? oldestId = ulong.Parse(firstPage.audit_log_entries.Last().id);
var nextPage = await bot.GetAuditLogAsync(guildId, before: oldestId, limit: 50);
```

### Audit Log Action Types

```csharp
public enum AuditLogAction
{
    // Member actions
    MemberKick = 20,
    MemberPrune = 21,
    MemberBanAdd = 22,
    MemberBanRemove = 23,
    MemberUpdate = 24,
    MemberRoleUpdate = 25,
    MemberMove = 26,
    MemberDisconnect = 27,

    // Channel actions
    ChannelCreate = 10,
    ChannelUpdate = 11,
    ChannelDelete = 12,

    // Role actions
    RoleCreate = 30,
    RoleUpdate = 31,
    RoleDelete = 32,

    // Message actions
    MessageDelete = 72,
    MessageBulkDelete = 73,
    MessagePin = 74,
    MessageUnpin = 75,

    // ... and many more (see DiscordAuditLog.cs for complete list)
}
```

### Audit Log Response Structure

```csharp
public sealed record DiscordAuditLog
{
    public required DiscordAuditLogEntry[] audit_log_entries { get; init; }
    public DiscordUser[]? users { get; init; }
    public DiscordChannel[]? threads { get; init; }
    // ... other related entities
}

public sealed record DiscordAuditLogEntry
{
    public required string id { get; init; }
    public required int action_type { get; init; }
    public string? target_id { get; init; }
    public string? user_id { get; init; }
    public string? reason { get; init; }
    public AuditLogChange[]? changes { get; init; }
    public AuditLogOptions? options { get; init; }
}
```

## Best Practices

### 1. Always Check Permissions

```csharp
// Check that the person running the command is allowed to do this.
// In an interaction, ctx.Member.Permissions holds their permissions in that channel.
if (ctx.Member?.HasPermission(PermissionFlags.BanMembers) == true)
{
    await bot.BanMemberAsync(guildId, userId, reason: "Requested by a moderator");
}
```

### 2. Log Moderation Actions

```csharp
// Create audit trail in your database
await database.LogModerationAction(new ModerationLog
{
    Action = "Ban",
    ModeratorId = moderatorId,
    TargetUserId = userId,
    Reason = reason,
    Timestamp = DateTimeOffset.UtcNow
});

await bot.BanMemberAsync(guildId, userId, deleteMessageDays: 7);
```

### 3. Provide Reasons

Discord doesn't require reasons, but they make the audit log far more useful. `KickMemberAsync`, `BanMemberAsync`, `UnbanMemberAsync`, `TimeoutMemberAsync` and `RemoveTimeoutMemberAsync` all take an optional `reason`, which appears in the server's audit log.

```csharp
await bot.BanMemberAsync(guildId, userId, deleteMessageDays: 7, reason: "Spam and harassment");
```

### 4. Implement Cooldowns

```csharp
// Prevent mod abuse with cooldowns
var lastAction = await database.GetLastModActionAsync(moderatorId);
if (DateTimeOffset.UtcNow - lastAction < TimeSpan.FromSeconds(5))
{
    await ctx.RespondAsync("Please wait before using another mod command.");
    return;
}
```

### 5. Handle Errors Gracefully

```csharp
try
{
    await bot.BanMemberAsync(guildId, userId, deleteMessageDays: 7);
    await ctx.RespondAsync($"Successfully banned user.");
}
catch (HttpRequestException ex)
{
    // Handle Discord API errors
    await ctx.RespondAsync($"Failed to ban user: {ex.Message}");
}
```

### 6. Use Audit Logs for Verification

```csharp
// Verify moderation action was successful
await bot.BanMemberAsync(guildId, userId);

// Wait a moment for Discord to process
await Task.Delay(1000);

// Verify in audit log
var recentBans = await bot.GetAuditLogAsync(
    guildId,
    actionType: (int)AuditLogAction.MemberBanAdd,
    limit: 1);

var latestBan = recentBans.audit_log_entries.FirstOrDefault();
if (latestBan?.target_id == userId.ToString())
{
    Console.WriteLine("Ban confirmed in audit log");
}
```

### 7. Combine Multiple Actions

```csharp
// Modify multiple properties at once using ModifyGuildMemberAsync
await bot.ModifyGuildMemberAsync(
    guildId,
    userId,
    mute: true,
    deaf: true,
    roles: new[] { "123456789" }, // Set to specific roles
    communicationDisabledUntil: DateTimeOffset.UtcNow + TimeSpan.FromHours(24));
```

## Complete Example: Moderation Bot

```csharp
using SimpleDiscordNet;

var bot = DiscordBot.Builder()
    .WithToken(Environment.GetEnvironmentVariable("DISCORD_TOKEN")!)
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMembers)
    .Build();

// Ban command with permission check
[SlashCommand("ban", "Ban a user from the server")]
[RequirePermissions(PermissionFlags.BanMembers)]
public async Task BanCommand(
    InteractionContext ctx,
    [Option("user", "User to ban")] DiscordUser user,
    [Option("reason", "Reason for ban")] string? reason = null,
    [Option("delete_days", "Days of messages to delete (0-7)")] int deleteDays = 1)
{
    await ctx.DeferAsync(); // Defer since moderation might take time

    // Validate delete days
    if (deleteDays < 0 || deleteDays > 7)
    {
        await ctx.FollowupAsync("Delete days must be between 0 and 7.");
        return;
    }

    try
    {
        // Execute ban
        await bot.BanMemberAsync(ctx.GuildId!, user.id, deleteDays);

        // Log to database
        await database.LogBanAsync(ctx.GuildId!, user.id, ctx.User.id, reason);

        // Respond
        string response = $"✅ Banned {user.username}";
        if (reason != null) response += $"\nReason: {reason}";
        if (deleteDays > 0) response += $"\nDeleted {deleteDays} days of messages";

        await ctx.FollowupAsync(response);
    }
    catch (Exception ex)
    {
        await ctx.FollowupAsync($"❌ Failed to ban user: {ex.Message}");
    }
}

// Audit log viewer command
[SlashCommand("audit", "View recent audit log entries")]
[RequirePermissions(PermissionFlags.ViewAuditLog)]
public async Task AuditCommand(
    InteractionContext ctx,
    [Option("action", "Filter by action type")] string? actionType = null,
    [Option("user", "Filter by moderator")] DiscordUser? user = null)
{
    await ctx.DeferAsync();

    int? actionTypeInt = actionType switch
    {
        "ban" => (int)AuditLogAction.MemberBanAdd,
        "kick" => (int)AuditLogAction.MemberKick,
        "unban" => (int)AuditLogAction.MemberBanRemove,
        _ => null
    };

    var auditLog = await bot.GetAuditLogAsync(
        ctx.GuildId!,
        userId: user?.Id,
        actionType: actionTypeInt,
        limit: 10);

    if (auditLog?.audit_log_entries == null || auditLog.audit_log_entries.Length == 0)
    {
        await ctx.FollowupAsync("No audit log entries found.");
        return;
    }

    var embed = new EmbedBuilder()
        .WithTitle("📋 Recent Audit Log Entries")
        .WithColor(0x5865F2);

    foreach (var entry in auditLog.audit_log_entries.Take(5))
    {
        var action = (AuditLogAction)entry.action_type;
        var moderator = auditLog.users?.FirstOrDefault(u => u.id == entry.user_id);

        embed.AddField(
            $"{action}",
            $"Moderator: {moderator?.username ?? "Unknown"}\n" +
            $"Target: <@{entry.target_id}>\n" +
            $"Reason: {entry.reason ?? "No reason"}",
            inline: false);
    }

    await ctx.FollowupAsync(embed: embed.Build());
}

await bot.StartAsync();
await Task.Delay(-1);
```

---

**Next Steps:**
- [Commands](Commands) - Learn about slash commands
- [Permissions](Permissions) - Command permission system
- [Events](Events) - Handle moderation events
- [API Reference](API-Reference) - Complete method documentation
