# Feature Examples

A map of every feature to the page that shows it, each with a one-line example. Every linked page starts with a simple example and then a more realistic one.

## Before you start

- New to Discord bots? Start with [Getting Started](Getting-Started) and the [Beginners Guide](Beginners-Guide).
- Complete small bots you can copy are on [Examples](Examples).
- A handler class needs no registration. The library finds it when you build. For example:

```csharp
using SimpleDiscordNet.Commands;

public sealed class MyCommands
{
    [SlashCommand("hello", "Say hello")]
    public string Hello() => "Hello!";
}
```

## Commands

| Feature | One line | Page |
|---------|----------|------|
| Replying | Return text from the method: `public string Ping() => "Pong!";` | [Slash Commands](Slash-Commands) |
| Taking input and choice lists | Add parameters; an `enum` becomes a choice list | [Command Options](Command-Options) |
| Private replies | `[Ephemeral]` on the command | [Auto Defer and Responses](Auto-Defer-and-Responses) |
| Cooldowns | `[Cooldown(10)]` | [Command Checks and Cooldowns](Command-Checks-and-Cooldowns) |
| Limiting who can use a command | `[RequirePermissions]`, `[RequireRole]` and friends | [Command Checks and Cooldowns](Command-Checks-and-Cooldowns), [Permissions](Permissions) |
| Choosing where a command works | `[Global]`, `[ServerList]`, registration mode | [Command Registration](Command-Registration) |
| Translating commands | Names and descriptions per language | [Command Translations](Command-Translations) |
| A help command | Generated from your commands | [Help Command](Help-Command) |
| Handling errors | `[OnCommandError]` | [Command Errors](Command-Errors) |
| Autocomplete and context menus | Suggestions as the user types; right-click commands | [Autocomplete](Autocomplete), [Context Menus](Context-Menus) |
| Commands added while the bot runs | Runtime commands | [Runtime Commands](Runtime-Commands) |

## Buttons, forms and messages

| Feature | One line | Page |
|---------|----------|------|
| Buttons and select menus | `[ButtonHandler("id")]` | [Buttons and Selects](Buttons-and-Selects), [Components](Components) |
| Buttons that carry data | `[ButtonHandler("kick:{userId}")]` | [Component IDs and Templates](Component-IDs-and-Templates) |
| Asking yes or no, choosing from a list, showing pages | `await ctx.ConfirmAsync("Are you sure?")` | [Interactive Questions](Interactive-Questions) |
| Forms (modals) | A pop-up form made from a simple class | [Modals](Modals) |
| Layout messages | Containers, text and sections (Components V2) | [Layout Messages](Layout-Messages) |
| Embeds | `new EmbedBuilder().WithTitle(...)` | [Embeds](Embeds) |
| Text formatting | `DiscordFormatting.Bold("Hi")` | [Text Formatting](Text-Formatting) |
| Polls, pinning, forwarding, searching, application emojis | `message.PinAsync()` | [Messages](Entity-Messages) |
| Threads, forum posts, hidden channels | `channel.CreateThreadAsync("name")` | [Channels](Entity-Channels) |
| Many log lines in few messages | `bot.EnqueueMessage(channelId, "text")` | [Message Queues](Message-Queues) |

## Your bot

| Feature | One line | Page |
|---------|----------|------|
| Reacting to events | `[OnMemberJoined]` on a method | [Events](Events), [Event Examples](Event-Examples) |
| Moderation: ban, kick, time out, roles | `await member.BanAsync()` | [Moderation](Moderation), [Voice Moderation](Voice-Moderation) |
| Bulk bans | `guild.BulkBanAsync(userIds)` | [Moderation](Moderation#bans) |
| Audit log | `bot.GetAuditLogAsync(guildId)` | [Audit Logs](Audit-Logs) |
| Presence and status | `await bot.SetGameAsync("Chess")` | [Presence](Presence) |
| Using services (dependency injection) | A constructor parameter | [Configuration](Configuration#dependency-injection) |
| Servers, members, roles and the cache | `DiscordContext.GetGuild(id)` | [Entities](Entities), [Entity Cache and Preload](Entity-Cache-and-Preload) |
| Statistics and warnings | `bot.GetStatistics()` | [Statistics](Statistics) |
| Sharing the request limit between servers | `bot.Traffic.SetServerRule(...)` | [Traffic Control](Traffic-Control) |
| Finding servers by name or label | `bot.FindServersByName("Gaming")` | [Server Index](Server-Index) |
| Calling a REST route yourself | `bot.SendRawRestAsync(...)` | [Raw REST Calls](Raw-REST-Calls) |
| Running in many servers | `WithShards()` | [Sharding](Sharding) |
| Hosting other bots (raw mode, clients) | | [Raw Mode](Raw-Mode), [Server Hosting](Server-Hosting) |

## Next steps

- [Examples](Examples)
- [API Reference](API-Reference)
