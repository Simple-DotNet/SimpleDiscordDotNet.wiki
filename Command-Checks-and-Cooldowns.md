# Command Checks and Cooldowns

A check is a rule that runs before your handler. If the rule fails, your handler does not run and the user gets a private message saying why. You add checks as attributes: `[RequireRole("Moderator")]`, `[Cooldown(30)]` and so on.

## Before you start

- A [slash command](Slash-Commands), or any button, select menu, modal or [context menu](Context-Menus) handler. Checks work on all of them.
- For `[RequireRole]` by name: the server's roles must be cached, which they aren't in raw mode. Role IDs always work. See below.

## A simple example

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

public class ModCommands
{
    [Cooldown(30)]
    [RequireRole("Moderator")]
    [SlashCommand("warn", "Warn a member")]
    public async Task WarnAsync(InteractionContext ctx, DiscordMember member)
    {
        await ctx.RespondAsync($"Warned {member.User.Username}.");
    }
}
```

Only members with a role named `Moderator` can run `/warn`, and each of them can use it once every 30 seconds. Anyone else sees a private message such as "You need one of these roles: Moderator."

## The checks

| Attribute | Passes when |
|-----------|-------------|
| `[Cooldown(30)]` | The user hasn't used this handler in the last 30 seconds |
| `[RequireRole("Moderator", "Admin")]` | The member has at least one of these roles, by name or by ID |
| `[RequireBotPermissions(PermissionFlags.BanMembers)]` | The bot has these permissions where the handler is used |
| `[RequireOwner]` | The user owns the bot. For a team, that is the team's owner, admins and developers |
| `[RequireUserId(123456789012345678)]` | The user's ID is in the list |
| `[RequireUserList("staff")]` | The user is in a [named list](#named-lists-of-users-and-servers) you fill while the bot runs |
| `[ServerList("music")]` | The server is in a [named list](#named-lists-of-users-and-servers). It also limits where the command exists |

Every check takes a `Message` to replace the default text:

```csharp
public class OwnerCommands
{
    [RequireOwner(Message = "Only my owner can do that.")]
    [SlashCommand("shutdown", "Stop the bot")]
    public string Shutdown() => "Stopping...";
}
```

`[RequirePermissions]` looks similar but is different: it is the Discord permission the member needs, and Discord also hides the command from people without it. See [Command Permissions](Permissions). Use both if you want both.

## Where checks go

Put a check on a method to check that one handler. Put it on a class to check every handler in the class, and in classes that inherit from it or are nested inside it.

```csharp
[RequireRole("Admin")]
public class AdminTools
{
    [SlashCommand("reload", "Reload settings")]
    public string Reload() => "Reloaded";

    // Moderators can use this one instead of admins: the nearest check of a kind wins
    [RequireRole("Moderator")]
    [SlashCommand("note", "Add a note")]
    public string Note(string text) => $"Noted: {text}";

    // Different kinds add up: Admin role AND a 10 second cooldown
    [Cooldown(10)]
    [SlashCommand("purge", "Clean up")]
    public string Purge() => "Done";
}
```

The rule: the nearest check of a kind counts (the method's own, then its class, then the class it is nested in), and checks of different kinds all apply. A check on a method that isn't an interaction handler (an event or error handler) would never run, so it is error SDN035.

## Cooldowns

```csharp
public class CooldownCommands
{
    [Cooldown(60, Scope = CooldownScope.Guild, Message = "This server used that recently.")]
    [SlashCommand("announce", "Post an announcement")]
    public string Announce() => "Announced";

    [Cooldown(5)]
    [SlashCommand("roll", "Roll a die")]
    public string Roll() => $"You rolled {Random.Shared.Next(1, 7)}";
}
```

- `Scope` says who shares the cooldown: `User` (the default, each user has their own), `Channel`, `Guild` or `Global`.
- Each handler has its own cooldown. Two commands that both say `[Cooldown(30)]` don't share it.
- Cooldowns are kept in memory. They reset when the bot restarts and aren't shared between processes.
- A user who fails another check doesn't use up their cooldown: cooldowns are checked last.
- The length is 0 to 100 years. A negative number, infinity or NaN is error SDN034.
- Autocomplete doesn't use up a cooldown.

## `[RequireRole]` by name or by ID

A name is looked up among the server's cached roles, ignoring case. Two things to know:

- If the server's roles aren't cached (raw mode, or the server hasn't loaded yet), a name never matches. Everyone is refused, and a warning is logged once.
- A server can have two roles with the same name, and anyone who can create roles can make one called "Moderator". When a name belongs to more than one role, nobody passes by that name, and a warning is logged once.

For anything that matters, use role IDs:

```csharp
public class IdCommands
{
    [RequireRole("123456789012345678", "234567890123456789")]
    [SlashCommand("ban", "Ban a member")]
    public string Ban(DiscordMember member) => $"Banned {member.User.Username}";
}
```

Outside a server (a DM) a role check fails with "This only works in a server."

## Named lists of users and servers

Sometimes the rule is "only these people" or "only servers that paid", and who is in the list changes while the bot runs. Make a list with a name, mention the name in an attribute, and fill the list from your own code.

```csharp
public class PremiumCommands
{
    [ServerList("music")]
    [SlashCommand("play", "Play a song")]
    public string Play(string song) => $"Playing {song}";

    [RequireUserList("staff")]
    [SlashCommand("secret", "Staff only")]
    public string Secret() => "Shh";
}

public static class Lists
{
    public static void Fill(DiscordBot bot, ulong paidGuild, ulong staffMember)
    {
        bot.SetServerList("music", [paidGuild]);   // replaces the whole list
        bot.AddToServerList("music", 222222222222222222);
        bot.AddToUserList("staff", staffMember);
        bot.RemoveFromServerList("music", paidGuild);
    }
}
```

What to know:

- `[ServerList]` is the only way to limit a command to certain servers. The command is registered only in the servers on the list, and it appears or disappears there at once when the list changes. Buttons, selects and modals with it refuse use elsewhere with a private message. A command can't be `[Global]` and have a `[ServerList]` (SDN017).
- A list with no servers means nowhere. Lists live in memory only: load them from your own storage when the bot starts.
- The bot's methods: `SetServerList`, `AddToServerList`, `RemoveFromServerList`, `DeleteServerList`, `GetServerList`, `GetServerListsFor`, `ServerListNames`, and the same for users with `UserList` (`SetUserList`, `AddToUserList`, `RemoveFromUserList`, `DeleteUserList`, `GetUserList`, `GetUserListsFor`). List names ignore case. IDs can't be 0.
- `[ServerList]` needs at least one real name, otherwise it limits nothing: error SDN033. In a `[SlashCommandGroup]`, put it on the class, not a method (SDN015).

## Your own rule

You can't write a check attribute of your own: the source generator only knows the library's. For your own rule you have three ways:

- Fill a list and use `[RequireUserList]` or `[ServerList]`, as above.
- Register a rule per server with `bot.Permissions`. See [Command Permissions](Permissions).
- For commands you add while running (see [Runtime Commands](Runtime-Commands)), pass your own check functions. A check is a function that returns the text to show the user, or `null` to let them through:

```csharp
public static class CustomCheck
{
    public static void Add(DiscordBot bot, HashSet<ulong> banned)
    {
        CommandCheck notBanned = (ctx, ct) =>
            ValueTask.FromResult<string?>(banned.Contains(ctx.UserId) ? "You are banned from this command." : null);

        bot.MapCommand("trial", async (ctx, ct) => await ctx.RespondAsync("Welcome!"),
            checks: [notBanned, CommandChecks.Cooldown("trial", 60, CooldownScope.User)]);
    }
}
```

## The owner check

`[RequireOwner]` asks Discord who owns the application and remembers the answer for 10 minutes, so a team member you remove loses access within 10 minutes. If Discord can't be reached, the last answer is kept. Call `CommandChecks.ClearOwnerCache()` to ask again at once. [Help Command](Help-Command) leaves `[RequireOwner]` commands out of its list.

## Common mistakes

- **Using a role name for something important.** Use the ID.
- **Expecting a check to hide the command.** Checks run in your bot. Everyone still sees the command in Discord's list; they are refused when they use it. To hide it, use `[RequirePermissions]` or `[ServerList]`.
- **Expecting cooldowns to survive a restart.** They are in memory.
- **A check on an event handler.** Event handlers run for everyone (SDN035).

## Next

- [Command Permissions](Permissions)
- [Command Errors](Command-Errors): what happens when a handler throws
- [Generator Errors](Generator-Errors)
