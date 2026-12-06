# Help Command

A `/help` command that lists your bot's commands, made for you. You write one line.

## Before you start

- Some [slash commands](Slash-Commands) in your project. The list is built from them.
- A place for the line: any `.cs` file of the project, outside a class.

## A simple example

```csharp
using SimpleDiscordNet.Commands;

[assembly: GenerateHelp]
```

That is all. The bot now has a `/help` command that shows every `[SlashCommand]` of your project, one per line with its description, in pages with Previous and Next buttons. Only the person who runs it sees the list.

## Choosing the title, name and description

```csharp
[assembly: GenerateHelp(Title = "My Bot Commands", Name = "commands", Description = "What can this bot do?")]
```

| Setting | Default | What it changes |
|---------|---------|-----------------|
| `Title` | `Commands` | The heading of the list |
| `Name` | `help` | The command's name. Follow the usual [name rules](Slash-Commands#names); a bad name is error SDN022 |
| `Description` | `List the bot's commands` | The text Discord shows next to the command |

If your project already has a command or group with that name, yours is kept and no help command is added.

## What is in the list

The list is made when your project is built. It contains the `[SlashCommand]` commands (groups and subgroups too, as `/admin ban`) of **the project that has the attribute**. It does not include:

- commands you add with `bot.MapCommand` and the other [runtime commands](Runtime-Commands),
- commands from other projects, such as a plugin,
- context menu commands,
- commands with `[RequireOwner]`, so regular users never see them,
- `[ServerList]` commands in a server that isn't in their list. In a DM, no `[ServerList]` command is listed.

The help command works in servers only, takes part in your command count (100 at most), and follows your [registration mode](Command-Registration).

## A medium example: help next to your commands

```csharp
[assembly: GenerateHelp(Title = "Moderation Bot", Description = "Show the moderation commands")]

[SlashCommandGroup("mod", "Moderation")]
public class ModCommands
{
    [RequireRole("Moderator")]
    [SlashCommand("warn", "Warn a member")]
    public string Warn(DiscordMember member) => $"Warned {member.User.Username}";
}

public class OwnerCommands
{
    [RequireOwner]
    [SlashCommand("shutdown", "Stop the bot")]
    public string Shutdown() => "Stopping...";   // not in the help list
}
```

`/help` shows `/mod warn - Warn a member` and leaves out `/shutdown`. Anyone can see `/mod warn`, even people who can't use it: help doesn't check roles.

## Common mistakes

- **Expecting runtime commands in the list.** The list is made at build time.
- **Writing `[assembly: GenerateHelp]` twice.** An assembly attribute can only be used once.

## Next

- [Slash Commands](Slash-Commands)
- [Command Registration](Command-Registration)
