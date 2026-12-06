# Generator Errors: Options and Limits

Build errors about command options, names, texts and Discord's size limits. Part of [Generator Errors](Generator-Errors), which lists every SDN number.

## Before you start

- Every SDN error is a real error: the build fails until you fix it.
- In each example, the first block is the mistake and the second the fix. They assume `using SimpleDiscordNet.Commands;`.

### SDN019

**Invalid option setting.** An option setting that Discord would refuse: `MinLength` above `MaxLength`, lengths outside 0 to 6000, `MinValue` above `MaxValue`, a value outside the range the type can hold, a `ChannelTypes` that isn't a list of channel numbers like `"0,2"`, or a number option with a choice that isn't a number.

<!-- check: wrong SDN019 -->
```csharp
public class Notes
{
    [SlashCommand("note", "Save a note")]
    public string Note([CommandOption("text", "The note", MinLength = 50, MaxLength = 10)] string text) => text;
}
```

Fix: make the minimum no bigger than the maximum.

```csharp
public class Notes
{
    [SlashCommand("note", "Save a note")]
    public string Note([CommandOption("text", "The note", MinLength = 2, MaxLength = 200)] string text) => text;
}
```

### SDN020

**Wrong autocomplete return type.** An [autocomplete](Autocomplete) method returns the suggestions, so it must return `CommandChoice` items: `IEnumerable<CommandChoice>`, an array or list of them, or a `Task` or `ValueTask` of one.

<!-- check: wrong SDN020 -->
```csharp
public class Suggestions
{
    [SlashCommand("pick", "Pick")]
    public string Pick([CommandOption("item", "Item", Autocomplete = true)] string item) => item;

    [Autocomplete("pick", "item")]
    public string[] Items(InteractionContext ctx) => ["a", "b"];   // plain text isn't enough
}
```

Fix:

```csharp
public class Suggestions
{
    [SlashCommand("pick", "Pick")]
    public string Pick([CommandOption("item", "Item", Autocomplete = true)] string item) => item;

    [Autocomplete("pick", "item")]
    public CommandChoice[] Items(InteractionContext ctx) => [CommandChoice.Create("A", "a"), CommandChoice.Create("B", "b")];
}
```

### SDN021

**Unsupported handler parameter.** Nothing would fill this parameter. A component handler takes the `InteractionContext`, `[ShardContext]` values and the named `{parts}` of its ID. A modal handler takes the context and its form. An autocomplete method takes the context. A parameter that doesn't fit is reported instead of failing later.

<!-- check: wrong SDN021 -->
```csharp
public class Clicks
{
    [ButtonHandler("confirm")]
    public string Confirm(InteractionContext ctx, int amount) => "ok";   // the ID has no {amount}
}
```

Fix: put the part into the ID, or remove the parameter. See [Component IDs and Templates](Component-IDs-and-Templates).

```csharp
public class Clicks
{
    [ButtonHandler("confirm:{amount}")]
    public string Confirm(InteractionContext ctx, int amount) => $"Confirmed {amount}";
}
```

### SDN022

**Invalid command name.** Discord takes slash command, group and option names of 1 to 32 characters: letters, numbers, `-` and `_`, no spaces, and lowercase (the generator lowercases yours first). A user or message menu command's name is 1 to 32 characters, and it may have capitals and spaces. The `Name` of [`[assembly: GenerateHelp]`](Help-Command) follows the slash rule too.

<!-- check: wrong SDN022 -->
```csharp
public class Names
{
    [SlashCommand("my command", "Has a space")]
    public string Spaced() => "x";
}
```

Fix:

```csharp
public class Names
{
    [SlashCommand("my-command", "No space")]
    public string Spaced() => "x";
}
```

### SDN023

**Required option after an optional one.** Discord wants every required option first. A parameter with a default value (`= "x"`) or a nullable one is optional, so it has to come after every required one. See [Command Options](Command-Options).

<!-- check: wrong SDN023 -->
```csharp
public class Order
{
    [SlashCommand("order", "Order")]
    public string Make([CommandOption("size", "Size", Required = false)] string size, [CommandOption("drink", "Drink", Required = true)] string drink) => $"{size} {drink}";
}
```

Fix: put the required one first.

```csharp
public class Order
{
    [SlashCommand("order", "Order")]
    public string Make(string drink, string size = "medium") => $"{size} {drink}";
}
```

### SDN024

**Text too long for Discord.** Descriptions are 1 to 100 characters, choice names 1 to 100, a text choice's value up to 100, and the texts of a modal have limits too (see [Modals](Modals)). The message tells you which text is too long.

<!-- check: wrong SDN024 -->
```csharp
public class Long
{
    [SlashCommand("explain", "This description goes on and on and on and on and on and on and on and on and on and on and on and on")]
    public string Explain() => "x";
}
```

Fix: shorten it, and put the long text in the reply.

```csharp
public class Long
{
    [SlashCommand("explain", "Explain how the bot works")]
    public string Explain() => "This reply can be as long as you like...";
}
```

### SDN025

**Too many.** Discord's counts: at most 25 options per command, 25 choices per option, 25 subcommands in a group, 100 slash commands in one place (global, or in one server), and 15 user and 15 message menu commands in one place. "One place" means all `[Global]` commands together, all commands without `[Global]` or a server list together, and each server list on its own.

<!-- check: wrong SDN025 -->
```csharp
public class TooMany
{
    [SlashCommand("pick", "Pick")]
    public string Pick(
        [CommandOption("a", "x", Choices = "1:1,2:2,3:3,4:4,5:5,6:6,7:7,8:8,9:9,10:10,11:11,12:12,13:13,14:14,15:15,16:16,17:17,18:18,19:19,20:20,21:21,22:22,23:23,24:24,25:25,26:26")] string a) => a;
}
```

Fix: use at most 25 choices. For more, use [autocomplete](Autocomplete) or spread commands over server lists with `[ServerList]`.

```csharp
public class TooMany
{
    [SlashCommand("pick", "Pick")]
    public string Pick([CommandOption("a", "x", Autocomplete = true)] string a) => a;

    [Autocomplete("pick", "a")]
    public CommandChoice[] Suggest(InteractionContext ctx) => [CommandChoice.Create("One", "1")];
}
```

### SDN026

**Choices with autocomplete.** Discord doesn't allow both on one option. Choices are a fixed list; autocomplete is a changing list.

<!-- check: wrong SDN026 -->
```csharp
public class Both
{
    [SlashCommand("color", "Pick a color")]
    public string Color([CommandOption("name", "Color", Choices = "Red:red,Blue:blue", Autocomplete = true)] string name) => name;
}
```

Fix: remove one.

```csharp
public class Both
{
    [SlashCommand("color", "Pick a color")]
    public string Color([CommandOption("name", "Color", Choices = "Red:red,Blue:blue")] string name) => name;
}
```

### SDN027

**Duplicate option name.** Each option of one command needs its own name (compared after lowercasing).

<!-- check: wrong SDN027 -->
```csharp
public class Twice
{
    [SlashCommand("add", "Add")]
    public string Add([CommandOption("number", "First")] int a, [CommandOption("number", "Second")] int b) => $"{a + b}";
}
```

Fix:

```csharp
public class Twice
{
    [SlashCommand("add", "Add")]
    public string Add([CommandOption("first", "First")] int a, [CommandOption("second", "Second")] int b) => $"{a + b}";
}
```

### SDN028

**Command too long for Discord.** Discord counts every character of a command's names, descriptions and choices, including options, subcommands and translations (the longest translation of each text counts). The limit is 8000 per command. You only reach it with very large commands, such as a group with many subcommands, each with long choices. The fix is to split the command, or shorten text.

## Next

- [Generator Errors](Generator-Errors): the list of every number
- [Command Options](Command-Options)
