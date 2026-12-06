# Autocomplete

Autocomplete suggests values while the user is typing into a command option, like a search box. Unlike a fixed list of [choices](Command-Options#choices-a-fixed-list), the suggestions can change with every letter, and can come from a database.

## Before you start

- A [slash command](Slash-Commands) with a text option.
- Two parts, which you write separately: the option marked `Autocomplete = true`, and a method with `[Autocomplete]` that returns the suggestions.
- Suggestions must come back quickly. Discord only waits about 3 seconds, and autocomplete is not deferred.

## A simple example

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Models;

public class FruitCommands
{
    private static readonly string[] Fruits = ["Apple", "Apricot", "Banana", "Blueberry", "Cherry", "Grape", "Lemon", "Mango"];

    [SlashCommand("fruit", "Pick a fruit")]
    public async Task FruitAsync(
        InteractionContext ctx,
        [CommandOption("name", "Start typing a fruit", Autocomplete = true)] string name)
    {
        await ctx.RespondAsync($"You picked {name}.");
    }

    [Autocomplete("fruit", "name")]
    public IEnumerable<CommandChoice> FruitSuggestions(InteractionContext ctx)
    {
        string typed = ctx.GetOption("name") ?? "";

        return Fruits
            .Where(f => f.Contains(typed, StringComparison.OrdinalIgnoreCase))
            .Select(f => CommandChoice.Create(f, f));
    }
}
```

What happens: each time the user types in `name`, Discord asks the bot, the bot runs `FruitSuggestions`, and Discord shows the list. When the user picks one, its value becomes `name` in the command.

`CommandChoice.Create(label, value)` makes one suggestion: the label is what the user sees, the value is what your command receives. The value can be text, or a number for a number option. Give at most 25. The library sends the first 25 if you return more, without reading further from a long list.

## A medium example: an async lookup

The method can also be async (a database or web call). Return `Task<IEnumerable<CommandChoice>>`, or a `ValueTask` of it:

```csharp
public class TicketCommands
{
    private static readonly Dictionary<string, string> Tickets = new()
    {
        ["101"] = "Login page crashes",
        ["102"] = "Typo on home page",
        ["103"] = "Slow search",
    };

    [SlashCommand("ticket", "Open a ticket")]
    public async Task TicketAsync(
        InteractionContext ctx,
        [CommandOption("id", "Search by title", Autocomplete = true)] string id)
    {
        await ctx.RespondAsync($"Ticket {id}: {Tickets.GetValueOrDefault(id, "unknown")}");
    }

    [Autocomplete("ticket", "id")]
    public async Task<IEnumerable<CommandChoice>> TicketSuggestionsAsync(InteractionContext ctx)
    {
        string typed = ctx.GetOption("id") ?? "";
        await Task.Delay(10);   // stands in for a database query

        return Tickets
            .Where(t => t.Value.Contains(typed, StringComparison.OrdinalIgnoreCase))
            .Select(t => CommandChoice.Create($"#{t.Key} {t.Value}", t.Key));
    }
}
```

The user sees "#101 Login page crashes" and your command gets `101`.

## Autocomplete in a group

In a `[SlashCommandGroup]` class (or a subgroup class), a single name in `[Autocomplete]` is a subcommand of that group. A name with spaces is the full path, wherever the method is:

```csharp
[SlashCommandGroup("mod", "Moderation")]
public class ModGroup
{
    [SlashCommand("note", "Add a note about a member")]
    public async Task NoteAsync(
        InteractionContext ctx,
        [CommandOption("tag", "A tag", Autocomplete = true)] string tag)
    {
        await ctx.RespondAsync($"Tagged {tag}.");
    }

    [Autocomplete("note", "tag")]
    public IEnumerable<CommandChoice> Tags(InteractionContext ctx)
        => [CommandChoice.Create("Spam", "spam"), CommandChoice.Create("Rude", "rude")];
}
```

`[Autocomplete("mod note", "tag")]` would work the same from any class.

## Rules

- The names in `[Autocomplete]` are the command's name and the option's name. Command names are lowercased the way commands are registered, so `"Fruit"` and `"fruit"` find the same command.
- The method takes the `InteractionContext` (and `[ShardContext]` values). It must return `IEnumerable<CommandChoice>` (or an array or `List<CommandChoice>`), or a `Task` or `ValueTask` of one. Anything else is error SDN020.
- Don't put `Autocomplete = true` on an option that also has choices: error SDN026.
- **Checks apply.** Suggestions are only sent to people who would pass the command's checks, such as `[RequireOwner]` or `[RequireRole]`. A person who fails them sees no suggestions and no message. Cooldowns don't count: typing never uses one up.
- A method that throws sends no suggestions, and the error is logged.
- `ctx.GetOption("name")` gives what has been typed so far in the focused option. It also gives the other options already filled in, so suggestions can depend on them.

## Runtime autocomplete

For commands you add while the bot runs, use `bot.MapAutocomplete("path", "option", handler)`. See [Runtime Commands](Runtime-Commands).

## Common mistakes

- **Marking the option but writing no handler.** The user sees no suggestions (the bot only writes a debug log line that none was found). Write the `[Autocomplete]` method.
- **A name that doesn't match.** The command name and the option name in `[Autocomplete]` must be the command's own. For a command in a group, give the full path (`"mod note"`) or put the method in the group's class.
- **Taking too long.** A slow lookup makes Discord drop the request. Cache what you can.
- **Trusting the picked value.** A user can send any text for a text option. Check it in your command.

## Next

- [Command Options](Command-Options)
- [Runtime Commands](Runtime-Commands)
