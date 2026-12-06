# Command Options

Options are the values a user fills in when they run a slash command, such as `/ban user:@Sam reason:spam`. In SimpleDiscordNet, each parameter of your method after the `InteractionContext` is one option.

## Before you start

- A working [slash command](Slash-Commands).
- Nothing else. Options need no extra setup, and the `[CommandOption]` attribute is optional.

## The simplest option

Add a parameter. Its type decides what Discord shows the user.

```csharp
using SimpleDiscordNet.Commands;

public class SayCommands
{
    [SlashCommand("say", "Repeat a message")]
    public async Task SayAsync(InteractionContext ctx, string message)
    {
        await ctx.RespondAsync(message);
    }
}
```

The user sees `/say message:` and must fill it in. Without `[CommandOption]` the option is named after the parameter (lowercased) and its description is `option`.

## Naming and describing an option

Put `[CommandOption(name, description)]` on the parameter for a real description:

```csharp
public class ProfileCommands
{
    [SlashCommand("profile", "Update your profile")]
    public async Task ProfileAsync(
        InteractionContext ctx,
        [CommandOption("name", "Your display name")] string name,
        [CommandOption("age", "Your age", MinValue = 13, MaxValue = 120)] int age,
        [CommandOption("bio", "A short bio")] string? bio = null)
    {
        await ctx.RespondAsync($"Saved {name}, {age}. Bio: {bio ?? "none"}");
    }
}
```

The names are 1 to 32 lowercase characters and the description 1 to 100 characters. `bio` is optional because it can be `null` and has a default.

## Types you can use

| C# type | What the user sees |
|---------|--------------------|
| `string` | Text. `MinLength` and `MaxLength` (up to 6000) limit it |
| `int`, `long` | A whole number. `MinValue` and `MaxValue` limit it |
| `double`, `float` | A number with decimals |
| `ulong` | Text that must be a whole number, for IDs. Discord's integer options can't hold an ID, so it is sent as text |
| `bool` | True or false |
| `DiscordUser` | A user picker |
| `DiscordMember` | A user picker; the user must be in the server, or they get a private "must be a member of this server" |
| `DiscordChannel` | A channel picker. `ChannelTypes` limits which kinds |
| `DiscordRole` | A role picker |
| `Attachment` | A file upload |
| any `enum` | A list with one choice per value |

Only the library's own types count: `SimpleDiscordNet.Entities.DiscordUser`, `DiscordMember`, `DiscordChannel`, `DiscordRole` and `Attachment`. A class of your own with one of those names is an unsupported type (error SDN004). Anything else, such as `Guid` or `DateTime`, is also SDN004; take a `string` and parse it.

## Required and optional options

An option is **required** unless its parameter is nullable (`string?`, `int?`) or has a default value (`int count = 5`). When the user leaves an optional option out, you get `null` or the default.

Discord needs required options first, then optional ones. A required option after an optional one is error SDN023. You can also set it yourself with `[CommandOption("x", "y", Required = true)]`.

## Choices: a fixed list

Give the user a list to pick from. Three ways, from easiest:

### An enum

```csharp
public enum Paint
{
    Red,
    DarkBlue,
    Green
}

public class PaintCommands
{
    [SlashCommand("paint", "Pick a color")]
    public async Task PaintAsync(InteractionContext ctx, Paint color, Paint finish = Paint.Green)
    {
        await ctx.RespondAsync($"{color} with a {finish} finish");
    }
}
```

Names like `DarkBlue` are shown as "Dark Blue". An enum must have 1 to 25 values (otherwise SDN009).

### `[CommandChoice]` attributes

```csharp
public class StyleCommands
{
    [SlashCommand("greet", "Greet someone")]
    public async Task GreetAsync(
        InteractionContext ctx,
        [CommandOption("name", "Who to greet")] string name,
        [CommandOption("style", "How to greet")]
        [CommandChoice("Formal", "formal")]
        [CommandChoice("Casual", "casual")]
        string style = "casual")
    {
        await ctx.RespondAsync($"Hello {name}! ({style})");
    }
}
```

### The `Choices` text

```csharp
public class OrderCommands
{
    [SlashCommand("order", "Order a drink")]
    public async Task OrderAsync(
        InteractionContext ctx,
        [CommandOption("size", "Drink size", Choices = "Small:S,Medium:M,Large:L")] string size,
        [CommandOption("quantity", "How many", Choices = "One:1,Two:2,Three:3")] int quantity)
    {
        await ctx.RespondAsync($"{quantity} x {size}");
    }
}
```

The format is `Label:value`, joined by commas. For a number option, each value must be a number (otherwise SDN019).

Choice rules: up to 25 per option (SDN025), each name and each text value 1 to 100 characters (SDN024). `[CommandChoice]` beats `Choices` if you use both. A user can only pick from the list. For a list that depends on what they type, see [Autocomplete](Autocomplete). You can't use choices and autocomplete on one option (SDN026).

## Limiting what can be entered

```csharp
public class LimitCommands
{
    [SlashCommand("register", "Register a username")]
    public async Task RegisterAsync(
        InteractionContext ctx,
        [CommandOption("username", "3 to 20 characters", MinLength = 3, MaxLength = 20)] string username)
    {
        await ctx.RespondAsync($"Registered {username}");
    }

    [SlashCommand("announce", "Post in a text channel")]
    public async Task AnnounceAsync(
        InteractionContext ctx,
        [CommandOption("channel", "Where to post", ChannelTypes = "0,5")] DiscordChannel channel,
        [CommandOption("text", "What to say", MaxLength = 500)] string text)
    {
        await ctx.RespondAsync($"Would post in {channel.Name}: {text}");
    }
}
```

- `MinLength` / `MaxLength` for text (0 to 6000, and MinLength not above MaxLength).
- `MinValue` / `MaxValue` for numbers. Whole numbers must stay within plus or minus 2^53 - 1.
- `ChannelTypes` is a list of Discord channel type numbers, such as `"0,5"` for text and announcement channels. The numbers match the `ChannelType` enum: 0 text, 2 voice, 4 category, 5 announcement, 13 stage, 15 forum.

A setting Discord would refuse (like `MinLength = 50, MaxLength = 10`) is error SDN019.

## Users, roles and files

```csharp
public class PeopleCommands
{
    [SlashCommand("whois", "Show a member")]
    public async Task WhoisAsync(InteractionContext ctx, DiscordMember member)
    {
        await ctx.RespondAsync($"{member.User.Username} has {member.Roles.Length} roles");
    }

    [SlashCommand("giverole", "Name a role")]
    public async Task GiveRoleAsync(InteractionContext ctx, DiscordUser user, DiscordRole role)
    {
        await ctx.RespondAsync($"Would give {role.Name} to {user.Username}");
    }

    [SlashCommand("upload", "Describe a file")]
    public async Task UploadAsync(InteractionContext ctx, Attachment file)
    {
        await ctx.RespondAsync($"{file.Filename}: {file.Size} bytes");
    }
}
```

Use `DiscordMember` when you need the member's server data (nickname, roles). Use `DiscordUser` when the person may not be in the server.

## Reading an option without a parameter

Inside a handler, `ctx.GetOption("name")` returns text, and `GetOptionInt`, `GetOptionNumber` and `GetOptionBool` return the other kinds, or `null` if it wasn't given. Prefer parameters; the `GetOption` methods are for [autocomplete handlers](Autocomplete) and runtime commands, which have no parameters to bind.

## Limits

- Up to 25 options on one command (SDN025).
- An option name can only be used once per command (SDN027).
- A command's names, descriptions and choices together can be at most 8000 characters (SDN028).

## Common mistakes

- **A capital letter or space in an option name.** `[CommandOption("First Name", ...)]` is error SDN022.
- **Optional before required.** Put optional options (nullable or with a default) last (SDN023).
- **Expecting a `DateTime` or `Guid`.** Take a `string` and parse it.
- **Mixing up a user and a member.** A `DiscordMember` option is refused for someone who isn't in the server.

## Next

- [Autocomplete](Autocomplete): suggestions while typing
- [Command Checks and Cooldowns](Command-Checks-and-Cooldowns)
- [Generator Errors](Generator-Errors): what each SDN number means
