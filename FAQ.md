# Frequently Asked Questions

Short answers to common questions, with links to the page that explains each topic.

## Before you start

- New here? Read [Getting Started](Getting-Started) first. Most answers below link to a longer page.
- If something fails, the console shows why when you subscribe to `DiscordEvents.Log` and `DiscordEvents.Error` (see [Getting Started](Getting-Started)).

## General

### What is SimpleDiscordDotNet?

A .NET library for building Discord bots. Commands and components are found by a source generator when you build, so you mark methods with attributes such as `[SlashCommand]` and the library does the rest.

### What does it need?

The .NET 10 SDK. The library has no other package dependencies. See [Installation](Installation).

### Does it work with Native AOT and trimming?

Yes. The library is marked AOT and trim compatible. See [Performance](Performance-Optimizations#native-aot). The methods that take a raw JSON body (auto moderation rules and scheduled events) take a `JsonElement`, not your own classes.

### Where do I see what changed in 1.13.1?

[Changelog 1.13.1](Changelog-1.13.1). Older releases: [Changelog 1.13.0](Changelog-1.13.0), [Changelog 1.12.0](Changelog-1.12.0), [Changelog 1.11.0](Changelog-1.11.0) and [Version History](Version-History).

## Getting started

### How do I get a bot token?

In the [Developer Portal](https://discord.com/developers/applications), create an application, open **Bot** and choose **Reset Token**. Never share it or commit it. Read it from an environment variable. Step by step: [Getting Started](Getting-Started#1-create-the-bot-in-discord).

### What intents do I need?

| You want | Intent |
|----------|--------|
| Slash commands and buttons only | `Guilds` (or none) |
| Messages in servers | `GuildMessages` |
| The text of messages | `MessageContent` (privileged) |
| Members joining, leaving, changing | `GuildMembers` (privileged) |
| Online status | `GuildPresences` (privileged) |

Privileged intents must also be switched on in the Developer Portal. The full table is in [Events](Events#required-intents).

### My bot isn't responding to commands

1. Did you call `await bot.StartAsync()`?
2. Is the project referencing the package normally, so the source generator runs? Rebuild.
3. Was the bot added with the `applications.commands` scope?
4. Are the commands still updating? With the default registration a change can take up to an hour. Use `.WithCommandRegistration(CommandRegistration.PerServer)` to show them at once ([Command Registration](Command-Registration)).
5. Does the bot have permission to see and answer in the channel?

You do not need to call `SyncSlashCommandsAsync` or `SyncGlobalCommandsAsync`: the bot sends the lists itself when it starts and when commands change.

## Commands

### How do I create a slash command?

```csharp
using SimpleDiscordNet.Commands;

public sealed class MyCommands
{
    [SlashCommand("hello", "Says hello")]
    public async Task HelloAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Hello!");
    }
}
```

Nothing to register. See [Commands](Commands) and [Slash Commands](Slash-Commands).

### How do I add options (parameters)?

Add parameters to the method. They become options. Use `[CommandOption]` to name and describe them, and a default value to make one optional:

```csharp
[SlashCommand("echo", "Repeat a message")]
public async Task EchoAsync(
    InteractionContext ctx,
    [CommandOption("message", "What to say")] string message,
    [CommandOption("suffix", "Added at the end")] string suffix = "!")
{
    await ctx.RespondAsync(message + suffix);
}
```

The supported types, limits and choices are on [Command Options](Command-Options).

### How do I make command groups?

Put `[SlashCommandGroup("admin", "Admin commands")]` on the class. For a group inside a group use `[SlashCommandSubGroup]` too. See [Slash Commands](Slash-Commands).

### My command takes longer than 3 seconds

Nothing to do. Slash commands defer on their own: the library tells Discord "thinking..." and sends your reply when it is ready. This is on purpose. To answer instantly, or to open a modal, put `[NoDefer]` on the command. Details: [Auto Defer and Responses](Auto-Defer-and-Responses).

### How do I show a reply only to the user?

Put `[Ephemeral]` on the command. Discord takes the visibility from the first reply, and the auto-defer is that first reply, so an `ephemeral: true` argument on the reply itself has no effect.

### How do I handle a command's errors?

Catch what you expect and tell the user in plain words. For the rest, see [Command Errors](Command-Errors).

## Events

### How do I handle messages?

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Events;

public sealed class Logger
{
    [OnMessageCreated]
    public void Seen(MessageCreateEvent e)
    {
        if (e.Author.IsBot) return;
        Console.WriteLine($"{e.Author.Username}: {e.Content}");
    }
}
```

You need `GuildMessages`, and `MessageContent` to read the text.

### I can't see message content

Turn on **Message Content Intent** in the Developer Portal and add `DiscordIntents.MessageContent` in your builder (`.WithIntents(...)`).

### How do I detect when a user joins?

Use `[OnMemberJoined]` with a `MemberEvent`. It needs the privileged `GuildMembers` intent. See [Events](Events).

### Can I have several handlers for one event?

Yes. Each handler is called on its own. One that throws does not stop the others; the exception goes to `DiscordEvents.Error`.

## Embeds

### How do I create an embed?

```csharp
EmbedBuilder embed = new EmbedBuilder()
    .WithTitle("Title")
    .WithDescription("Description")
    .WithColor(DiscordColor.Blue);

await channel.SendMessageAsync("", embed);
```

### What are the limits?

Up to 10 embeds in a message, 25 fields in an embed, and 6000 characters in all. The library does not check them for you. See [Embeds](Embeds#limits).

## Permissions

### How do I check a user's permissions?

```csharp
if (ctx.Member?.HasPermission(PermissionFlags.Administrator) == true)
{
    // the member is an administrator
}
```

To limit who can use a command, use `[RequirePermissions]`. See [Permissions](Permissions).

### How do I give my bot permissions?

When you make the invite link, select the permissions the bot needs. If an action fails with "Missing Permissions", check the server and channel permissions and that the bot's role is above the role it changes.

## Performance and data

### Does the library cache data?

Yes. Servers, channels, roles and users are kept from Discord's events, and members when the bot has the `GuildMembers` intent. `DiscordContext` and the bot's `Get...Async` methods read that cache. See [Entity Cache and Preload](Entity-Cache-and-Preload).

### The bot is slow or rate limited

See [Performance](Performance-Optimizations), [Rate Limit Monitoring](Rate-Limit-Monitoring), [Message Queues](Message-Queues) and [Traffic Control](Traffic-Control).

### Are there span-based overloads?

Yes, for the formatting helpers such as `Bold`, `Italic`, `Code`, `MentionUser`, `MentionChannel` and `MentionRole`:

```csharp
ReadOnlySpan<char> userId = "123456789012345678";
string mention = DiscordFormatting.MentionUser(userId);
```

## Troubleshooting

### "Unknown Interaction" or "The application did not respond"

Discord got no answer in 3 seconds. Commands defer on their own, so check that you do not use `[NoDefer]` on a command that is slow, that the handler does not throw (see the logs), and that the bot has a working connection. [Statistics](Statistics) counts missed interactions per server.

### Bot disconnects often

The library reconnects by itself. If it happens a lot, check your network and firewall, and `DiscordEvents.Disconnected` for the reason.

### Disallowed intents (code 4014)

You asked for a privileged intent that is not switched on in the Developer Portal.

### A request fails with `RestRateLimitedException`

Discord kept answering 429 after the library's 5 retries. Slow down, or see [Rate Limit Monitoring](Rate-Limit-Monitoring).

### "Missing Access" or "Missing Permissions"

Check the bot's permissions in the server and the channel, channel overrides, and the role order.

## Best practices

### Global or per-server commands?

Use `PerServer` while developing (changes show at once). For production the default `Global` list works in every server but can take up to an hour to show a change. See [Command Registration](Command-Registration).

### How do I store the token?

In an environment variable, or a configuration file that is not committed. See [Configuration](Configuration).

## Sharding

### When do I need sharding?

At 2,500 servers or more Discord requires it. Below that you do not need it. See [Sharding](Sharding).

### How do I find a command's shard?

Handler code has no `ctx.ShardId`. Use a `[ShardContext]` parameter. See [Shard Info and Shared Data](Shard-Info-and-Shared-Data).

### Can I query data across all shards?

Not from the cache alone. A process caches only the servers of the shards it runs. A server on another process is always read from Discord with a REST call such as `bot.GetGuildAsync(guildId)`, and the result is not kept. To share data between shards, see [Shard Info and Shared Data](Shard-Info-and-Shared-Data) and [Distributed Sharding](Distributed-Sharding).

## Getting help

- The [wiki home](Home) lists every page.
- Search or open an issue on [GitHub](https://github.com/Simple-DotNet/SimpleDiscordDotNet/issues). Include a description, the steps, what you expected, a code sample and the library version.
- Contributions are welcome: see the repository.

## Next steps

- [Getting Started](Getting-Started)
- [Commands](Commands)
- [Events](Events)
- [API Reference](API-Reference)
