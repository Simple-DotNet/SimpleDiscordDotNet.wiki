# Runtime Commands

> **Advanced tool.** Any bot can use this, but most don't need it. If you are just starting, see [Getting Started](Getting-Started) and [Choosing Your Setup](Choosing-Your-Setup).

Attribute commands are fixed when you build your project. Runtime commands are the other kind: you create them with code while the bot runs. Use them when the commands depend on data (a server's own custom commands from a database), or come from a plugin system.

## Before you start

- A started bot. See [Getting Started](Getting-Started).
- You are fine without attributes. If your commands are known when you write the code, [Slash Commands](Slash-Commands) are simpler and are checked while you build.
- A runtime command has two halves: the **definition** (what Discord shows) and the **handler** (the code that runs). You make both.

## A simple example

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;

public static class RulesCommand
{
    public static async Task AddAsync(DiscordBot bot, ulong guildId)
    {
        // 1. The handler: what runs when someone uses /rules in that server
        IDisposable handle = bot.MapGuildCommand(guildId, "rules", async (ctx, ct) =>
        {
            await ctx.RespondAsync("1. Be kind. 2. Stay on topic.");
        });

        // 2. The definition: tell Discord the command exists in that server
        await bot.SetGuildCommandsAsync(guildId, [CommandBuilder.Slash("rules", "Show the rules").Build()]);

        // Later, to take the handler away again:
        // handle.Dispose();
    }
}
```

`MapGuildCommand` returns a handle. Dispose it and the handler is removed. `SetGuildCommandsAsync` **replaces all of the bot's commands in that server** with the ones you give it, in one call. A command that isn't in the list is removed. To keep your attribute commands there too, pass `includeGenerated: true`. `ClearGuildCommandsAsync(guildId)` removes the bot's commands from one server; global commands are not touched.

## Handlers: Map methods

| Method | Handles |
|--------|---------|
| `MapCommand(path, handler)` | A slash command in every server. The path is `"ping"`, `"mod ban"` or `"mod user ban"` |
| `MapGuildCommand(guildId, path, handler)` | The same, in one server only |
| `MapMenuCommand(MenuCommandType.User, name, handler)` | A user or message [context menu](Context-Menus) command |
| `MapGuildMenuCommand(guildId, type, name, handler)` | The same, in one server |
| `MapAutocomplete(path, option, handler)` | [Autocomplete](Autocomplete) suggestions for an option |
| `MapGuildAutocomplete(guildId, path, option, handler)` | The same, in one server |
| `MapComponent(prefix, handler)` | Buttons, selects and modals whose ID starts with the prefix |
| `MapGuildComponent(guildId, prefix, handler)` | The same, in one server |
| `UnmapGuild(guildId)` | Removes every handler mapped for one server, such as when the bot leaves it |

The rules:

- A handler is a function `(InteractionContext ctx, CancellationToken ct) => ValueTask`.
- A server's own handler wins over one for every server, and both win over attribute handlers with the same name.
- Like attribute commands, a mapped command is [auto-deferred](Auto-Defer-and-Responses). Pass `autoDefer: false` to open a modal, and `ephemeral: true` for private replies.
- There are no parameters to bind. Read options with `ctx.GetOption("name")`, `GetOptionInt`, `GetOptionNumber`, `GetOptionBool`.
- A component prefix is up to 100 characters and can't start with `sdn~`. The longest matching prefix wins.
- Pass `checks:` to add [checks](Command-Checks-and-Cooldowns#your-own-rule).

## Definitions: `CommandBuilder`

```csharp
public static class BuilderExamples
{
    public static ApplicationCommandDefinition[] Commands()
    {
        var greet = CommandBuilder.Slash("greet", "Greet someone")
            .AddUser("who", "Who to greet", required: true)
            .AddString("style", "How to greet", choices: [("Formal", "formal"), ("Casual", "casual")])
            .WithTranslation("de", "gruss", "Jemanden gruessen")
            .Build();

        var mod = CommandBuilder.Slash("mod", "Moderation")
            .AddSubcommand("warn", "Warn a member", sub => sub.AddUser("member", "Who", required: true))
            .AddGroup("user", "User actions", users => users
                .AddSubcommand("ban", "Ban a user", sub => sub.AddUser("member", "Who", required: true)))
            .WithDefaultPermissions((ulong)PermissionFlags.ModerateMembers)
            .Build();

        var report = CommandBuilder.MessageMenu("Report Message").Build();

        return [greet, mod, report];
    }
}
```

The builder has `AddString`, `AddInteger`, `AddNumber`, `AddBoolean`, `AddUser`, `AddChannel`, `AddRole`, `AddMentionable`, `AddAttachment`, `AddSubcommand`, `AddGroup`, `WithDefaultPermissions` and `WithTranslation`. A command with subcommands can't have options of its own. `Slash` takes lowercase names; `UserMenu` and `MessageMenu` allow capitals and spaces.

## A medium example: per-server custom commands

```csharp
public class CustomCommandStore
{
    private readonly Dictionary<ulong, List<(string Name, string Reply)>> _all = new();
    private readonly List<IDisposable> _handles = new();

    public async Task LoadAsync(DiscordBot bot, ulong guildId, IEnumerable<(string Name, string Reply)> commands)
    {
        var definitions = new List<ApplicationCommandDefinition>();
        foreach ((string name, string reply) in commands)
        {
            string text = reply;   // each handler keeps its own text
            _handles.Add(bot.MapGuildCommand(guildId, name, async (ctx, ct) => await ctx.RespondAsync(text)));
            definitions.Add(CommandBuilder.Slash(name, "A custom command").Build());
        }

        await bot.SetGuildCommandsAsync(guildId, definitions);
    }

    public void Unload(DiscordBot bot, ulong guildId)
    {
        foreach (IDisposable handle in _handles) handle.Dispose();
        _handles.Clear();
        bot.UnmapGuild(guildId);
    }
}
```

## Common mistakes

- **Forgetting the definition.** `MapGuildCommand` only adds the handler. Discord doesn't know the command until you send its definition.
- **Calling `SetGuildCommandsAsync` and losing your attribute commands.** It replaces the whole server list. Pass `includeGenerated: true`.
- **Expecting a runtime command in [Help Command](Help-Command).** The help list is built when you build.
- **Not disposing handles.** A handler stays until you dispose its handle, or call `UnmapGuild`.

## Next

- [Command Registration](Command-Registration)
- [Command Checks and Cooldowns](Command-Checks-and-Cooldowns)
