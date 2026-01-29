# Command Permissions

**🆕 v1.8.0** - SimpleDiscordDotNet includes a powerful dual-layer permission system for controlling who can use your slash commands.

## Overview

The permission system has two independent layers:

1. **Discord-Level Default Permissions** (Compile-time)
   - Uses `[RequirePermissions]` attribute
   - Sets `default_member_permissions` in Discord API
   - Discord enforces visibility before users see the command
   - Static, set once during command registration

2. **Runtime Custom Permissions** (Per-Guild)
   - Uses `bot.Permissions` API
   - Custom rules registered at runtime
   - Checked by framework before command execution
   - Dynamic, can be changed per-guild without redeploying

## Discord-Level Default Permissions

### Basic Usage

Use the `[RequirePermissions]` attribute to restrict commands based on Discord permissions:

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

public sealed class ModerationCommands
{
    // Only visible to users with BanMembers permission
    [RequirePermissions(PermissionFlags.BanMembers)]
    [SlashCommand("ban", "Ban a user from the server")]
    public async Task BanCommand(InteractionContext ctx, DiscordUser user, string? reason = null)
    {
        await ctx.RespondAsync($"Banning {user.Username}...");
        // Implementation...
    }

    // Requires multiple permissions (bitwise OR)
    [RequirePermissions(PermissionFlags.KickMembers | PermissionFlags.ManageMessages)]
    [SlashCommand("kick", "Kick a user from the server")]
    public async Task KickCommand(InteractionContext ctx, DiscordUser user)
    {
        await ctx.RespondAsync($"Kicking {user.Username}...");
    }

    // Administrator-only command
    [RequirePermissions(PermissionFlags.Administrator)]
    [SlashCommand("config", "Configure bot settings")]
    public async Task ConfigCommand(InteractionContext ctx)
    {
        await ctx.RespondAsync("Opening configuration panel...");
    }
}
```

### How It Works

When you use `[RequirePermissions]`, the framework:
1. Reads the attribute during code generation
2. Sets the `default_member_permissions` field in the Discord API
3. Discord automatically hides the command from users without the required permissions

**Note:** Server administrators can override these defaults through Discord's server settings.

### Available Permission Flags

All Discord permission flags from `PermissionFlags` enum are supported:

```csharp
PermissionFlags.Administrator
PermissionFlags.ManageChannels
PermissionFlags.ManageGuild
PermissionFlags.ManageMessages
PermissionFlags.ManageRoles
PermissionFlags.ManageWebhooks
PermissionFlags.KickMembers
PermissionFlags.BanMembers
PermissionFlags.ViewAuditLog
PermissionFlags.SendMessages
PermissionFlags.MentionEveryone
// ... and more (see API Reference)
```

**Combine multiple permissions:**
```csharp
[RequirePermissions(PermissionFlags.ManageChannels | PermissionFlags.ManageRoles)]
```

## Runtime Custom Permissions

### Basic Usage

Register custom permission rules at runtime that are evaluated before command execution:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds)
    .Build();

await bot.StartAsync();

// Only users with "Moderator" role can use ban command in this guild
bot.Permissions.RegisterGuildRule("123456789", "ban", ctx =>
    ctx.Member?.Roles.Any(r => r.Name == "Moderator") ?? false);
```

### Advanced Examples

#### Multiple Roles (OR Logic)

```csharp
// Users with Admin OR Senior Moderator can use the command
bot.Permissions.RegisterGuildRule("123456789", "kick", ctx =>
    ctx.Member?.Roles.Any(r => r.Name == "Admin" || r.Name == "Senior Moderator") ?? false);
```

#### Role ID Check (Recommended)

Role IDs are more reliable than names:

```csharp
bot.Permissions.RegisterGuildRule("123456789", "ban", ctx =>
    ctx.Member?.Roles.Any(r => r.Id == "987654321") ?? false);
```

#### User Allowlist

Restrict to specific users:

```csharp
var allowedUsers = new[] { "111111111", "222222222", "333333333" };

bot.Permissions.RegisterGuildRule("123456789", "admin", ctx =>
    allowedUsers.Contains(ctx.User.Id));
```

#### Complex Logic

Combine multiple conditions:

```csharp
bot.Permissions.RegisterGuildRule("123456789", "ban", ctx =>
{
    // Must have moderator role AND account older than 30 days
    bool hasModerator = ctx.Member?.Roles.Any(r => r.Name == "Moderator") ?? false;
    bool accountOldEnough = (DateTimeOffset.UtcNow - ctx.User.CreatedAt).TotalDays >= 30;
    return hasModerator && accountOldEnough;
});
```

#### Time-Based Restrictions

```csharp
bot.Permissions.RegisterGuildRule("123456789", "nightmode", ctx =>
{
    var hour = DateTimeOffset.UtcNow.Hour;
    // Only available between 10 PM and 6 AM UTC
    return hour >= 22 || hour < 6;
});
```

### Loading from Database

Typical production pattern - load permissions from your database:

```csharp
// Load guild configurations from database
var guildConfigs = await database.GetAllGuildConfigsAsync();

foreach (var config in guildConfigs)
{
    foreach (var cmd in config.RestrictedCommands)
    {
        // Capture variables for closure
        var allowedRoleIds = cmd.AllowedRoleIds.ToHashSet();

        bot.Permissions.RegisterGuildRule(config.GuildId, cmd.CommandName, ctx =>
            ctx.Member?.Roles.Any(r => allowedRoleIds.Contains(r.Id)) ?? false);
    }
}
```

**Example database models:**

```csharp
public class GuildConfig
{
    public required string GuildId { get; set; }
    public List<RestrictedCommand> RestrictedCommands { get; set; } = new();
}

public class RestrictedCommand
{
    public required string CommandName { get; set; }
    public List<string> AllowedRoleIds { get; set; } = new();
    public List<string> AllowedUserIds { get; set; } = new();
}
```

## Managing Runtime Permissions

### Clear Permissions

Remove custom rules when no longer needed:

```csharp
// Clear rules for a specific command in a guild
bot.Permissions.ClearGuildRule("123456789", "ban");

// Clear ALL rules for a guild
bot.Permissions.ClearAllGuildRules("123456789");
```

### Dynamic Updates

Runtime permissions can be changed without restarting the bot:

```csharp
// Add a command to manage permissions via slash commands
[RequirePermissions(PermissionFlags.Administrator)]
[SlashCommand("setpermission", "Configure command permissions")]
public async Task SetPermissionAsync(
    InteractionContext ctx,
    string command,
    DiscordRole role)
{
    // Update permission rule
    bot.Permissions.ClearGuildRule(ctx.GuildId!, command);
    bot.Permissions.RegisterGuildRule(ctx.GuildId!, command, context =>
        context.Member?.Roles.Any(r => r.Id == role.Id) ?? false);

    await ctx.RespondAsync($"✅ Command `{command}` now requires role {role.Name}", ephemeral: true);
}
```

## Combining Both Layers

You can use both layers together for maximum flexibility:

```csharp
// Layer 1: Discord shows command to users with ManageMessages
[RequirePermissions(PermissionFlags.ManageMessages)]
[SlashCommand("purge", "Bulk delete messages")]
public async Task PurgeCommand(InteractionContext ctx, int count)
{
    await ctx.RespondAsync($"Deleting {count} messages...");
}

// Layer 2: Further restrict to specific role in this guild
bot.Permissions.RegisterGuildRule("123456789", "purge", ctx =>
    ctx.Member?.Roles.Any(r => r.Name == "Senior Moderator") ?? false);
```

**Execution flow:**
1. User tries to use `/purge`
2. Discord checks `default_member_permissions` (ManageMessages)
3. If allowed, Discord sends interaction to your bot
4. Your bot checks runtime custom rules (Senior Moderator role)
5. If allowed, command executes
6. If denied, user sees error: "❌ You don't have permission to use this command in this server."

## Permission Check Behavior

### Discord-Level Permissions
- **Where:** Discord client/API
- **When:** Before interaction is sent to bot
- **Visible:** Command hidden from unauthorized users
- **Override:** Server admins can override via Discord settings

### Runtime Custom Permissions
- **Where:** Your bot framework
- **When:** After interaction received, before command execution
- **Visible:** Command visible, but returns error on use
- **Override:** You control via code/database

### DM Commands

Runtime permissions are automatically allowed for DM commands (no guild-specific rules apply).

## API Reference

### ICommandPermissions Interface

**Namespace:** `SimpleDiscordNet.Commands`

```csharp
public interface ICommandPermissions
{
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
}
```

### Access via DiscordBot

```csharp
ICommandPermissions permissions = bot.Permissions;
```

### RequirePermissionsAttribute

**Namespace:** `SimpleDiscordNet.Commands`

```csharp
[AttributeUsage(AttributeTargets.Method)]
public sealed class RequirePermissionsAttribute : Attribute
{
    public RequirePermissionsAttribute(PermissionFlags permissions);
    public PermissionFlags Permissions { get; }
}
```

## Best Practices

### 1. Use Discord Permissions for Static Requirements

For permissions that never change:
```csharp
[RequirePermissions(PermissionFlags.BanMembers)]
```

### 2. Use Runtime Permissions for Dynamic Requirements

For guild-specific customization:
```csharp
bot.Permissions.RegisterGuildRule(guildId, "command", ctx => /* custom logic */);
```

### 3. Prefer Role IDs Over Names

Role names can change:
```csharp
// Good ✅
ctx.Member?.Roles.Any(r => r.Id == "123456789")

// Avoid ⚠️
ctx.Member?.Roles.Any(r => r.Name == "Moderator")
```

### 4. Cache Database Lookups

Don't query database in permission checks:
```csharp
// Bad ❌ - queries DB for every command use
bot.Permissions.RegisterGuildRule(guildId, "ban", ctx =>
    await database.HasPermissionAsync(ctx.User.Id));  // Can't use async!

// Good ✅ - load once, cache in memory
var allowedUsers = await database.GetAllowedUsersAsync(guildId);
bot.Permissions.RegisterGuildRule(guildId, "ban", ctx =>
    allowedUsers.Contains(ctx.User.Id));
```

### 5. Handle Null Safely

Always handle null cases:
```csharp
bot.Permissions.RegisterGuildRule(guildId, "command", ctx =>
    ctx.Member?.Roles.Any(r => r.Id == roleId) ?? false);  // ✅ Returns false if null
```

### 6. Use HashSet for Large Lists

For better performance with many IDs:
```csharp
var allowedRoles = new HashSet<string> { "111", "222", "333" };
bot.Permissions.RegisterGuildRule(guildId, "cmd", ctx =>
    ctx.Member?.Roles.Any(r => allowedRoles.Contains(r.Id)) ?? false);
```

## Error Handling

### Permission Denied Message

When runtime permissions deny access, users see:
```
❌ You don't have permission to use this command in this server.
```

This message is:
- Sent as an ephemeral (private) message
- Only visible to the user who tried to use the command
- Cannot be customized (framework default)

### Exception Handling in Permission Checks

If your permission check throws an exception:
```csharp
bot.Permissions.RegisterGuildRule(guildId, "cmd", ctx =>
{
    throw new Exception("Oops!");  // ❌ Don't do this
});
```

The framework will:
1. Log the error: `"Error evaluating permission rule for command 'cmd'..."`
2. **Deny permission for safety**
3. User sees the standard denial message

**Recommendation:** Use try-catch in complex permission logic:
```csharp
bot.Permissions.RegisterGuildRule(guildId, "cmd", ctx =>
{
    try
    {
        return ExpensivePermissionCheck(ctx);
    }
    catch
    {
        return false;  // Deny on error
    }
});
```

## Thread Safety

The permission system is fully thread-safe:
- Uses `ConcurrentDictionary` for storage
- Lock-based synchronization for rule lists
- Safe to call from multiple threads/shards

## Performance Considerations

### Permission Check Performance

Runtime permission checks are executed **synchronously** before command execution:
- Keep checks fast (< 1ms recommended)
- Don't perform async operations (database calls, HTTP requests)
- Cache expensive lookups

### Memory Usage

- Each guild rule: ~200 bytes
- Each delegate closure: varies based on captured variables
- Recommended: < 10,000 total rules per bot instance

## Complete Example

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

// 1. Define commands with Discord-level permissions
public sealed class AdminCommands
{
    [RequirePermissions(PermissionFlags.Administrator)]
    [SlashCommand("setup", "Initial server setup")]
    public async Task SetupAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Setting up...");
    }
}

public sealed class ModerationCommands
{
    [RequirePermissions(PermissionFlags.BanMembers)]
    [SlashCommand("ban", "Ban a user")]
    public async Task BanAsync(InteractionContext ctx, DiscordUser user)
    {
        await ctx.RespondAsync($"Banned {user.Username}");
    }

    [RequirePermissions(PermissionFlags.ManageMessages)]
    [SlashCommand("purge", "Delete messages")]
    public async Task PurgeAsync(InteractionContext ctx, int count)
    {
        await ctx.RespondAsync($"Deleted {count} messages");
    }
}

// 2. Setup bot and configure runtime permissions
public class Program
{
    public static async Task Main()
    {
        var bot = DiscordBot.NewBuilder()
            .WithToken(Environment.GetEnvironmentVariable("DISCORD_TOKEN")!)
            .WithIntents(DiscordIntents.Guilds)
            .Build();

        await bot.StartAsync();

        // Load guild-specific configurations
        var guildId = "123456789";
        var seniorModRoleId = "987654321";
        var modRoleId = "567890123";

        // Further restrict purge to senior mods only
        bot.Permissions.RegisterGuildRule(guildId, "purge", ctx =>
            ctx.Member?.Roles.Any(r => r.Id == seniorModRoleId) ?? false);

        // Allow regular mods to use ban
        bot.Permissions.RegisterGuildRule(guildId, "ban", ctx =>
            ctx.Member?.Roles.Any(r => r.Id == modRoleId || r.Id == seniorModRoleId) ?? false);

        await Task.Delay(Timeout.Infinite);
    }
}
```

## See Also

- **[Commands Guide](Commands)** - Learn about slash commands
- **[API Reference](API-Reference)** - Complete API documentation
- **[PermissionFlags Enum](API-Reference#permissionflags)** - All available Discord permissions
- **[Getting Started](Getting-Started)** - Build your first bot
