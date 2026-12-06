# Command Permissions

Who may use a command? SimpleDiscordNet gives you two layers that work together:

1. **Discord permissions** with `[RequirePermissions]`: the member needs a Discord permission such as Ban Members. Discord also hides the command from people without it.
2. **Your own rules** with `bot.Permissions`: code you register while the bot runs, for each server, that says yes or no.

For role names, cooldowns, owner-only and named lists of users or servers, see [Command Checks and Cooldowns](Command-Checks-and-Cooldowns). This page is about the two layers above.

## Before you start

- A [slash command](Slash-Commands) to protect.
- For layer 2, a started bot, so you have a `bot` to call `bot.Permissions` on.

## Layer 1: `[RequirePermissions]`

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

public class ModerationCommands
{
    // Only members with Ban Members see and can use this
    [RequirePermissions(PermissionFlags.BanMembers)]
    [SlashCommand("ban", "Ban a user")]
    public async Task BanAsync(InteractionContext ctx, DiscordUser user)
    {
        await ctx.RespondAsync($"Banning {user.Username}...");
    }

    // Combine permissions with |: the member needs ALL of them
    [RequirePermissions(PermissionFlags.KickMembers | PermissionFlags.ManageMessages)]
    [SlashCommand("kick", "Kick a user")]
    public async Task KickAsync(InteractionContext ctx, DiscordUser user)
    {
        await ctx.RespondAsync($"Kicking {user.Username}...");
    }

    // Administrators only
    [RequirePermissions(PermissionFlags.Administrator)]
    [SlashCommand("config", "Configure the bot")]
    public async Task ConfigAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Opening settings...");
    }
}
```

It does two things:

- **Discord hides the command.** The attribute sets the command's default permissions, so people without them don't see it in the list. A server's admins can change this in the server's settings (Integrations).
- **The bot checks again when the command runs.** It reads the member's permissions that Discord sends with the interaction. Someone without them gets a private message naming what is missing, and the handler doesn't run. Administrators pass. In DMs there are no member permissions, so it passes there.

It also works on [context menus](Context-Menus), buttons, select menus, modals and [autocomplete](Autocomplete). Those have nothing for Discord to hide, so the check is all there is, and it applies to **the person who clicks**, not the one who sent the message. On a method that isn't an interaction handler (an event or error handler) it is error SDN032.

### Permissions in a group

Discord has one permission setting for a whole command group, so for a `[SlashCommandGroup]` the group gets the permissions that **every** subcommand asks for. A subcommand with no `[RequirePermissions]`, or subcommands with nothing in common, leave the group visible to everyone. Each subcommand's own permissions are still checked when it runs.

```csharp
[SlashCommandGroup("mod", "Moderation")]
public class ModGroup
{
    [RequirePermissions(PermissionFlags.BanMembers)]
    [SlashCommand("ban", "Ban a user")]
    public string Ban(DiscordUser user) => $"Banned {user.Username}";

    [RequirePermissions(PermissionFlags.KickMembers)]
    [SlashCommand("kick", "Kick a user")]
    public string Kick(DiscordUser user) => $"Kicked {user.Username}";
}
```

Here the group `/mod` is visible to everyone (no permission is shared), but using `/mod ban` needs Ban Members and `/mod kick` needs Kick Members.

### What the bot itself needs

`[RequirePermissions]` is about the member. To check what the **bot** may do, use `[RequireBotPermissions]`, which is on [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

## Layer 2: your own rules per server

A rule is a function that gets the `InteractionContext` and returns `true` to allow or `false` to deny. You register it for a server and a command name.

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

public static class Rules
{
    public static void Setup(DiscordBot bot)
    {
        ulong moderatorRoleId = 987654321012345678;

        // In this server, only members with the moderator role can use /ban
        bot.Permissions.RegisterGuildRule("123456789012345678", "ban", ctx =>
            ctx.Member?.HasRole(moderatorRoleId) ?? false);
    }
}
```

When the rule says no, the user sees "You don't have permission to use this command in this server." as a private message. That text can't be changed. With no rule registered for a command, it is allowed. In DMs (and any place that isn't a server) rules don't apply.

### More examples

```csharp
public static class MoreRules
{
    public static void Setup(DiscordBot bot, ulong adminRole, ulong seniorRole, HashSet<ulong> allowedUsers)
    {
        string guild = "123456789012345678";

        // Either of two roles
        bot.Permissions.RegisterGuildRule(guild, "kick", ctx =>
            ctx.Member is { } m && (m.HasRole(adminRole) || m.HasRole(seniorRole)));

        // A list of people
        bot.Permissions.RegisterGuildRule(guild, "admin", ctx => allowedUsers.Contains(ctx.UserId));

        // Anything you can calculate: only between 22:00 and 06:00 UTC
        bot.Permissions.RegisterGuildRule(guild, "nightmode", ctx =>
        {
            int hour = DateTimeOffset.UtcNow.Hour;
            return hour >= 22 || hour < 6;
        });
    }
}
```

A command can have several rules. **All** of them must say yes.

### Menu commands

Slash and menu commands keep separate rules, so a rule for a slash command doesn't apply to a user or message menu command of the same name. For a menu, say which kind:

```csharp
public static class MenuRules
{
    public static void Setup(DiscordBot bot, ulong modRole)
    {
        bot.Permissions.RegisterGuildRule("123456789012345678", MenuCommandType.User, "User Info", ctx =>
            ctx.Member?.HasRole(modRole) ?? false);
    }
}
```

A slash command's name is matched ignoring case and surrounding spaces. A menu command's name must be written exactly as in the attribute.

### Changing rules while running

```csharp
public static class ChangeRules
{
    public static void Move(DiscordBot bot, string guildId, ulong roleId)
    {
        bot.Permissions.ClearGuildRule(guildId, "ban");          // one command in one server
        bot.Permissions.RegisterGuildRule(guildId, "ban", ctx => ctx.Member?.HasRole(roleId) ?? false);

        bot.Permissions.ClearAllGuildRules(guildId);             // every rule in one server
    }
}
```

Rules live in memory: load them from your own storage when the bot starts. A typical pattern is to read your database and register one rule per row.

### Good habits

- **Rules are synchronous and run before every use.** Keep them fast, and don't call a database or the web in them. Load what you need once, and keep it in memory.
- **Check roles by ID.** Role names can change.
- **Handle `null`.** `ctx.Member` is null outside a server; `ctx.Member?.HasRole(id) ?? false` is safe.
- **A rule that throws denies.** The error is logged and the user sees the same refusal message, so a bug fails safe.
- The service is thread-safe and can be changed from any thread.

## Using both layers

```csharp
public class PurgeCommands
{
    // Layer 1: Discord shows it to people with Manage Messages
    [RequirePermissions(PermissionFlags.ManageMessages)]
    [SlashCommand("purge", "Delete messages")]
    public async Task PurgeAsync(InteractionContext ctx, int count)
    {
        await ctx.RespondAsync($"Deleting {count} messages...");
    }
}

public static class PurgeRules
{
    // Layer 2: in this server, also require the senior moderator role
    public static void Setup(DiscordBot bot, ulong seniorModRole)
    {
        bot.Permissions.RegisterGuildRule("123456789012345678", "purge", ctx => ctx.Member?.HasRole(seniorModRole) ?? false);
    }
}
```

In order: Discord checks Manage Messages; your bot checks your server rules; then the [checks](Command-Checks-and-Cooldowns) such as `[RequireRole]` run; then the handler.

## The interface

`bot.Permissions` is an `ICommandPermissions` (namespace `SimpleDiscordNet.Commands`):

- `RegisterGuildRule(guildId, name, rule)` and `RegisterGuildRule(guildId, MenuCommandType, name, rule)`
- `ClearGuildRule(guildId, name)` and `ClearGuildRule(guildId, MenuCommandType, name)`
- `ClearAllGuildRules(guildId)`
- `CheckPermission(guildId, name, ctx)` and `CheckPermission(guildId, MenuCommandType, name, ctx)`, which the bot calls for you

## Common mistakes

- **Expecting a rule to hide the command.** Rules run in your bot. Everyone still sees the command; they are refused when they use it. Use `[RequirePermissions]` to hide it.
- **Using the wrong command name.** The name is the command's own (`"ban"`), not the group's. For a command in a group, the rule is for the group's name.
- **A slow rule.** Rules run on every use, before the handler.

## Next

- [Command Checks and Cooldowns](Command-Checks-and-Cooldowns)
- [Slash Commands](Slash-Commands)
- [Moderation](Moderation)
