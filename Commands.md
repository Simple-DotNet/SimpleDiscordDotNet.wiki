# Commands

Commands are how users talk to your bot: slash commands (`/ping`), right-click menus, and the buttons and forms that follow. In SimpleDiscordNet you write them as plain C# methods with attributes. A source generator reads the attributes while you build, so there is nothing to register by hand, no reflection at runtime, and many mistakes become build errors instead of surprises in Discord.

This page is the map. Each topic has its own short page.

## Your first command

```csharp
using SimpleDiscordNet.Commands;

public class GreetingCommands
{
    [SlashCommand("hello", "Says hello")]
    public async Task HelloAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Hello, World!");
    }
}
```

Build and start your bot (see [Getting Started](Getting-Started)) and `/hello` appears. The bot sends your commands to Discord when it starts. A global command can take up to an hour to show; while developing, use per-server registration, see [Command Registration](Command-Registration).

## A second step: options and a check

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

public class ModCommands
{
    [Cooldown(10)]
    [RequirePermissions(PermissionFlags.KickMembers)]
    [SlashCommand("kick", "Kick a member")]
    public async Task KickAsync(
        InteractionContext ctx,
        [CommandOption("member", "Who to kick")] DiscordMember member,
        [CommandOption("reason", "Why")] string reason = "no reason")
    {
        await ctx.RespondAsync($"Kicked {member.User.Username}: {reason}");
    }
}
```

Parameters become options, `= "no reason"` makes one optional, and the two attributes limit who can use it and how often.

## Pick a topic

**Writing commands**

| I want to... | Read |
|--------------|------|
| Make a command, a group (`/admin ban`) or a subgroup | [Slash Commands](Slash-Commands) |
| Take text, numbers, users, roles, files, choices | [Command Options](Command-Options) |
| Suggest values while the user types | [Autocomplete](Autocomplete) |
| Add commands on right-click menus | [Context Menus](Context-Menus) |
| Answer in private, take longer than 3 seconds, send files | [Auto-Defer and Responses](Auto-Defer-and-Responses) |
| Ask "are you sure?" or show pages | [Interactive Questions](Interactive-Questions) |
| Translate names and descriptions | [Command Translations](Command-Translations) |

**Controlling who and where**

| I want to... | Read |
|--------------|------|
| Limit by role, cooldown, owner, user list or server list | [Command Checks and Cooldowns](Command-Checks-and-Cooldowns) |
| Limit by Discord permission, or my own per-server rules | [Command Permissions](Permissions) |
| Choose global or per-server, DMs, one-server bots | [Command Registration](Command-Registration) |

**Around the commands**

| I want to... | Read |
|--------------|------|
| Add a `/help` command | [Help Command](Help-Command) |
| Handle errors in one place | [Command Errors](Command-Errors) |
| Create commands while the bot runs | [Runtime Commands](Runtime-Commands) |
| React to raw gateway events and shard changes | [Owner Events](Owner-Events) |
| Understand a build error `SDN0xx` | [Generator Errors](Generator-Errors) |
| Buttons, selects, forms, layout | [Components](Components) |

## Good to know

- **Every command is deferred automatically.** The bot answers "thinking..." for you, so your handler has up to 15 minutes. That is on purpose: use `[Ephemeral]` for private replies and `[NoDefer]` where you need control, such as opening a form. See [Auto-Defer and Responses](Auto-Defer-and-Responses).
- **Handlers can return their reply.** `public string Ping() => "Pong!";` works.
- **Handler classes get services.** A class can take what it needs in its constructor (`builder.WithServices(...)`); each bot keeps one instance.
- **The generator is your friend.** If a name, option or limit would be refused by Discord, the build fails with a numbered error. See [Generator Errors](Generator-Errors).

## Where things moved

This page used to hold everything. If you followed an old link:

| Old section | Now |
|-------------|-----|
| Command attributes, groups, subgroups | [Slash Commands](Slash-Commands) |
| Parameters, choices, enums, constraints | [Command Options](Command-Options) |
| Autocomplete | [Autocomplete](Autocomplete) |
| Context menu commands | [Context Menus](Context-Menus) |
| Auto-defer, `[NoDefer]`, `[Ephemeral]`, responses, files | [Auto-Defer and Responses](Auto-Defer-and-Responses) |
| Confirmations and pages | [Interactive Questions](Interactive-Questions) |
| Help command | [Help Command](Help-Command) |
| Guild vs global commands, where a command works | [Command Registration](Command-Registration) |
| Checks, cooldowns | [Command Checks and Cooldowns](Command-Checks-and-Cooldowns) |
| Translating commands | [Command Translations](Command-Translations) |
| Command permissions | [Command Permissions](Permissions) |
| Error handling | [Command Errors](Command-Errors) |
| Component handlers, creating components, modals | [Components](Components) |
