# Beginner's Guide

How a Discord bot works and how the pieces of SimpleDiscordDotNet fit together, for someone who has never built one.

## Before you start

- Follow [Getting Started](Getting-Started) first. It creates the bot in Discord, makes the project, and runs your first command. This page explains the ideas behind it and shows the next steps.
- You need the .NET 10 SDK and basic C#: classes, methods and `async` and `await`.

## What is a Discord bot?

A bot is a program that logs in to Discord with a token and then reacts to what happens. It can answer commands, send messages, manage channels, roles and members, and react to events such as someone joining. Your program runs on your computer or a server; Discord does not host it.

## The pieces

| Piece | What it is | Where to read more |
|-------|-----------|--------------------|
| The bot | The `DiscordBot` object you build with `DiscordBot.NewBuilder()`. It holds the connection | [Getting Started](Getting-Started) |
| Intents | A list of the kinds of events you ask Discord to send. Fewer intents means less traffic. Three are "privileged": you must also switch them on in the Developer Portal | [Events](Events#required-intents) |
| Slash commands | Commands users type, such as `/ping`. You write a method with `[SlashCommand]`; the library registers it for you | [Commands](Commands) |
| Components | Buttons, select menus and forms (modals) in messages | [Components](Components) |
| Events | Things that happen: a message, a new member, a channel change | [Events](Events) |
| Entities | C# objects for servers, channels, members, messages and roles | [Entities](Entities) |
| Embeds | Rich messages with a title, colour and fields | [Embeds](Embeds) |

## A simple example: three commands

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;

public sealed class MyCommands
{
    [SlashCommand("hello", "Say hello")]
    public async Task HelloAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync($"Hello, {ctx.User?.Username}!");
    }

    [SlashCommand("echo", "Repeat your message")]
    public async Task EchoAsync(InteractionContext ctx,
        [CommandOption("message", "The message to repeat")] string message)
    {
        await ctx.RespondAsync(message);
    }

    [SlashCommand("serverinfo", "Get information about this server")]
    public async Task ServerInfoAsync(InteractionContext ctx)
    {
        DiscordGuild? guild = ctx.Guild;
        if (guild is null)
        {
            await ctx.RespondAsync("This command only works in a server.");
            return;
        }

        EmbedBuilder embed = new EmbedBuilder()
            .WithTitle(guild.Name)
            .WithDescription($"Server ID: {guild.Id}")
            .AddField("Owner", $"<@{guild.Owner_Id}>", inline: true)
            .AddField("Channels", guild.Channels.Count.ToString(), inline: true)
            .WithColor(DiscordColor.Blurple);

        await ctx.RespondAsync(embed: embed);
    }
}
```

There is nothing to register and nothing to sync by hand. The source generator finds these methods when you build, and the bot sends the command list to Discord when it starts. The first parameter is always the `InteractionContext`; the rest become the command's options. With the default setting a new command can take up to an hour to appear; `.WithCommandRegistration(CommandRegistration.PerServer)` on the builder shows it at once ([Getting Started](Getting-Started#why-perserver)).

## Reacting to events

An event is something that happened. Mark a method with the event's attribute, and the library calls it:

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Events;

public sealed class Greeter
{
    // Needs the GuildMembers intent (privileged)
    [OnMemberJoined]
    public async Task WelcomeAsync(MemberEvent e)
    {
        DiscordChannel? welcome = e.Guild.Channels.FirstOrDefault(c => c.Name == "welcome");
        if (welcome is not null)
            await welcome.SendMessageAsync($"Welcome to {e.Guild.Name}, {e.User.Username}!");
    }

    // Needs the GuildMessages and MessageContent intents
    [OnMessageCreated]
    public async Task OnMessageAsync(MessageCreateEvent e)
    {
        if (e.Author.IsBot) return; // never answer bots, or two bots can loop forever
        if (e.Content == "!ping")
            await e.Channel.SendMessageAsync("Pong!");
    }
}
```

The intents go on the builder: `.WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMembers | DiscordIntents.GuildMessages | DiscordIntents.MessageContent)`. A missing intent does not give an error: Discord simply does not send the event. Every event is on the [Events](Events) page.

## A medium example: a button

A message can carry buttons. The command sends the message; a second method with `[ButtonHandler]` runs when someone clicks:

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;

public sealed class RoleMenu
{
    private const ulong UpdatesRoleId = 123456789012345678; // your role's ID

    [SlashCommand("rolemenu", "Post a button that gives a role")]
    public async Task MenuAsync(InteractionContext ctx)
    {
        MessageBuilder message = new MessageBuilder()
            .WithContent("Want update notifications?")
            .WithButton("Get Updates", "role_updates", style: 1); // 1 = primary, 2 = secondary, 3 = success, 4 = danger

        await ctx.RespondAsync(message);
    }

    [Ephemeral]
    [ButtonHandler("role_updates")]
    public async Task GiveRoleAsync(InteractionContext ctx)
    {
        if (ctx.Member is null) return;

        await ctx.Member.AddRoleAsync(UpdatesRoleId);
        await ctx.RespondAsync("Role added!");
    }
}
```

The bot needs the Manage Roles permission, and its own role must be above the role it gives. More on buttons: [Components](Components).

## Sending a message from code

```csharp
using SimpleDiscordNet.Context;

DiscordChannel? channel = DiscordContext.GetChannel(channelId);
if (channel is not null)
    await channel.SendMessageAsync("Hello from code!");
```

`DiscordContext` reads what the bot has in memory, so it finds a channel only after the bot has received it. See [Entity Cache and Preload](Entity-Cache-and-Preload).

## Protect your token

Never put the token in code or in a file you commit. Read it from an environment variable (`Environment.GetEnvironmentVariable("DISCORD_TOKEN")`), as [Getting Started](Getting-Started) does. If a token leaks, use **Reset Token** in the Developer Portal at once.

## Common issues

| Symptom | Likely cause |
|---------|--------------|
| The command does not appear | The bot was added without the `applications.commands` scope, or the default registration is still updating (up to an hour). Use `PerServer` while developing |
| "Missing Access" or "Missing Permissions" | The bot lacks the permission in that server or channel, or its role is below the role it changes |
| An event never runs | The intent is missing, or not switched on in the Developer Portal |
| `e.Content` is empty | The `MessageContent` intent is missing |
| "Token is invalid" | Copy the token again, with no spaces around it |
| The bot connects and then stops with code 4014 | An intent is requested but not enabled in the Developer Portal |

## Tips

1. Start small, with one command, and add one feature at a time.
2. Test in your own server, not a big one.
3. Read the error text. It usually says what is wrong, and the build tells you when an attribute is used wrongly ([Generator Errors](Generator-Errors)).
4. Ask only for the intents you use.
5. Use `[Ephemeral]` on a command that should reply only to the person who used it.

## Next steps

- [Examples](Examples) for complete small bots
- [Feature Examples](Feature-Examples) for a list of every feature with a simple and a realistic example
- [Entities](Entities), [Commands](Commands), [Events](Events), [Embeds](Embeds), [Moderation](Moderation)
- [Configuration](Configuration) for dependency injection and settings
- [FAQ](FAQ) for common questions
