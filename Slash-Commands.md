# Slash Commands

A slash command is something users type in Discord, like `/hello`. In SimpleDiscordNet you write one as a normal C# method with `[SlashCommand]` on it.

## Before you start

- A bot that is built and started. If you don't have one yet, see [Getting Started](Getting-Started).
- The SimpleDiscordNet package, which includes the source generator. The generator reads your attributes while you build, so there is no list of commands to keep up to date. See [Installation](Installation).

## A first command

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

That is everything. Start the bot and the command appears in your servers. How and where it is sent to Discord is on [Command Registration](Command-Registration); in short, the bot does it for you when it starts.

What the pieces mean:

- `[SlashCommand("hello", "Says hello")]` is the name users type, and the short text Discord shows next to it.
- `InteractionContext ctx` is everything about this one use of the command: who ran it, where, and the methods that answer it. The command's first parameter is the context, and it can be left out if you don't need it.
- `ctx.RespondAsync(...)` sends the answer. More on answering in [Auto-Defer and Responses](Auto-Defer-and-Responses).

## Return the answer instead

A handler can return its reply. Return a `string`, an `EmbedBuilder` or a `MessageBuilder`, or a `Task` or `ValueTask` of one of them. Returning `null` sends nothing.

```csharp
public class ShortCommands
{
    [SlashCommand("ping", "Check that the bot is alive")]
    public string Ping() => "Pong!";

    [SlashCommand("stats", "Show some numbers")]
    public async Task<EmbedBuilder> StatsAsync(InteractionContext ctx)
    {
        await Task.Delay(100);
        return new EmbedBuilder().WithTitle("Stats").AddField("Server", ctx.GuildId ?? "none");
    }
}
```

This is a shortcut for `ctx.RespondAsync`, so `[Ephemeral]` still applies. It works for slash commands, [context menu commands](Context-Menus), and button, select and modal handlers.

## Names

- A command name is 1 to 32 lowercase letters, numbers, `-` or `_`, with no spaces.
- The library lowercases the name you write. A name Discord would refuse, such as one with a space, stops the build with error SDN022 (see [Generator Errors](Generator-Errors)).
- A description is 1 to 100 characters. If you leave it out, the library sends `command`.
- Two commands can't share a name. That is error SDN003.
- You can have up to 100 slash commands in one place (globally, or in one server), and each can be at most 8000 characters in total, counting names, descriptions and choices.

## Groups: `/admin ban` and `/admin kick`

Put `[SlashCommandGroup]` on a class and every `[SlashCommand]` in it becomes a subcommand. The name in `[SlashCommand]` is then the subcommand name.

```csharp
[SlashCommandGroup("admin", "Admin commands")]
public class AdminCommands
{
    [SlashCommand("ban", "Ban a member")]
    public async Task BanAsync(InteractionContext ctx, DiscordUser user, string reason = "no reason")
    {
        await ctx.RespondAsync($"Banned {user.Username}: {reason}");
    }

    [SlashCommand("kick", "Kick a member")]
    public async Task KickAsync(InteractionContext ctx, DiscordUser user)
    {
        await ctx.RespondAsync($"Kicked {user.Username}");
    }
}
```

Users see `/admin ban` and `/admin kick`. Discord shows a group as one command, so a group counts as one of your 100 and can hold up to 25 subcommands. The group's description comes from the class attribute.

You can spread one group over several classes by giving each the same `[SlashCommandGroup("admin", ...)]`. Discord has one description and one set of settings for the group, so the classes must agree: different descriptions, translations, or `[Global]` / `[ServerList]` settings are error SDN018.

## Subgroups: `/config user set`

For three levels, add `[SlashCommandSubGroup]` to a class that also has `[SlashCommandGroup]`.

```csharp
[SlashCommandGroup("config", "Settings")]
[SlashCommandSubGroup("user", "Your own settings")]
public class UserConfigCommands
{
    [SlashCommand("set", "Change a setting")]
    public async Task SetAsync(InteractionContext ctx, string key, string value)
    {
        await ctx.RespondAsync($"Set {key} to {value}");
    }

    [SlashCommand("get", "Read a setting")]
    public async Task GetAsync(InteractionContext ctx, string key)
    {
        await ctx.RespondAsync($"{key} is not set");
    }
}
```

This gives `/config user set` and `/config user get`. A subgroup with no `[SlashCommandGroup]` on the same class is error SDN002. A group can have up to 25 subcommands and subgroups together; a subgroup up to 25 subcommands.

Everything that goes on a command (checks, `[Ephemeral]`, `[NoDefer]`, `[Global]`) can also go on the group class. See the pages linked at the bottom.

## What your handler can take

After the `InteractionContext`, each parameter becomes a command option: `string name, int count, DiscordUser user`. All of that is on [Command Options](Command-Options).

A handler class:

- needs a public parameterless constructor, or constructor parameters the bot can fill from its services (`builder.WithServices(...)`). Otherwise it is error SDN001. A `static` method needs no instance.
- is created once per bot and reused, so fields on it live as long as the bot. Don't keep per-user state in them without a lock.
- must be reachable from generated code: the method and its classes are `public` or `internal`, not generic, and the method has no `ref` or `out` parameters. Otherwise it is error SDN029.

## Common mistakes

- **Forgetting that the command takes a moment to show up.** Global commands can take up to an hour to appear. Use a development server while building; see [Command Registration](Command-Registration).
- **Using a capital letter in a name.** `[SlashCommand("Hello")]` is registered as `hello`.
- **Putting `[SlashCommand]` on a method that is private.** It must be `public` or `internal` (SDN029).

## Next

- [Command Options](Command-Options): the values users type in
- [Command Checks and Cooldowns](Command-Checks-and-Cooldowns): who can use a command, and how often
- [Auto-Defer and Responses](Auto-Defer-and-Responses): how answering works
- [Command Registration](Command-Registration): global or per server
- [Context Menus](Context-Menus), [Autocomplete](Autocomplete), [Help Command](Help-Command)
