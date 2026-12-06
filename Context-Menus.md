# Context Menus

A context menu command shows up when someone right-clicks (or long-presses) a user or a message and opens **Apps**. There is no typing and no options: the thing they clicked is handed to your command.

## Before you start

- A bot that is built and started. See [Getting Started](Getting-Started).
- Context menu commands are registered the same way as slash commands. See [Command Registration](Command-Registration).

## A simple example: a user menu

```csharp
using SimpleDiscordNet.Commands;

public class UserMenus
{
    [Ephemeral]
    [UserContextMenu("User Info")]
    public async Task UserInfoAsync(InteractionContext ctx)
    {
        DiscordUser? target = ctx.TargetUser;
        await ctx.RespondAsync($"You clicked {target?.Username}.");
    }
}
```

Right-click a person, choose **Apps**, then **User Info**. `ctx.TargetUser` is the person who was clicked on. Be careful not to mix it up with `ctx.User`, who is the person who ran the command.

| In the context | Means |
|----------------|-------|
| `ctx.TargetUser` | The user that was clicked on |
| `ctx.TargetMember` | The same person as a server member (nickname, roles), or `null` if they aren't in this server |
| `ctx.TargetMessage` | The message that was clicked on (message menus) |
| `ctx.User`, `ctx.Member` | The person who ran the command |

## A message menu

```csharp
public class MessageMenus
{
    [Ephemeral]
    [MessageContextMenu("Report Message")]
    public async Task ReportAsync(InteractionContext ctx)
    {
        DiscordMessage? message = ctx.TargetMessage;
        Console.WriteLine($"Reported: {message?.Content}");
        await ctx.RespondAsync("Thank you. A moderator will take a look.");
    }
}
```

## A medium example: checks and returned replies

Context menus take the same attributes as slash commands: `[Ephemeral]`, `[NoDefer]`, [checks](Command-Checks-and-Cooldowns), `[RequirePermissions]`, `[Global]`, `[ServerList]` and `[Localized]`. A handler may return its reply, like a slash command.

```csharp
public class ModerationMenus
{
    [RequirePermissions(PermissionFlags.ManageMessages)]
    [Cooldown(5)]
    [Ephemeral]
    [MessageContextMenu("Show Author")]
    public string ShowAuthor(InteractionContext ctx)
        => $"Written by {ctx.TargetMessage?.Author?.Username ?? "someone"}";

    [RequireRole("Moderator")]
    [Ephemeral]
    [UserContextMenu("Check Roles")]
    public string CheckRoles(InteractionContext ctx)
        => ctx.TargetMember is { } member ? $"{member.User.Username} has {member.Roles.Length} roles." : "That user isn't in this server.";
}
```

## Rules

- The name is 1 to 32 characters and **may have capitals and spaces**, unlike a slash command. A longer or empty name is error SDN022.
- A handler takes only the `InteractionContext` (and `[ShardContext]` values). Any other parameter is error SDN021, because the clicked user or message is in `ctx`.
- Names are unique per kind: a user menu, a message menu and a slash command may share a name, but two user menus can't (SDN003).
- Discord allows 15 user menu commands and 15 message menu commands in one place (globally, or in one server). More is error SDN025.
- You can't give a menu command a description. `[Localized]` on one takes a name only.

## Runtime menus

Menu commands you create in code, with no attributes, use `bot.MapMenuCommand`. See [Runtime Commands](Runtime-Commands). A runtime permission rule for a menu needs the kind: `bot.Permissions.RegisterGuildRule(guildId, MenuCommandType.User, "User Info", ctx => ...)`. See [Command Permissions](Permissions).

## Common mistakes

- **Confusing `ctx.User` with `ctx.TargetUser`.** One ran the command, the other was clicked.
- **Expecting parameters.** There are none: read what you need from `ctx`.
- **Not seeing the command.** Global commands take up to an hour. Use `PerServer` registration while testing: [Command Registration](Command-Registration).

## Next

- [Slash Commands](Slash-Commands)
- [Command Translations](Command-Translations)
