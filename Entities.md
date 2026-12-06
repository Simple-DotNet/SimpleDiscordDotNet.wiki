# Working with Entities

Entities are the C# objects for Discord things: servers, channels, members, messages, roles and users. This page shows how to get one. The topic pages show what you can do with each.

## Before you start

- Entities come to you from events (`e.Guild`, `e.Channel`), from command parameters (`DiscordMember member`, `DiscordChannel channel`), from the bot's lookups (`await bot.GetGuildAsync(id)`) and from the cache (`DiscordContext`).
- Most actions are methods on the entity itself: `await channel.SendMessageAsync("Hi")`, `await member.AddRoleAsync(roleId)`, `await message.DeleteAsync()`.
- Intents decide what Discord sends you. For members you need `GuildMembers`; for message text you need `MessageContent`. Both are privileged: turn them on in the Developer Portal too.

## A simple example

A command that is given a channel and sends a message to it:

```csharp
public sealed class SayCommands
{
    [SlashCommand("announce", "Post a message in a channel")]
    public async Task AnnounceAsync(InteractionContext ctx, DiscordChannel channel, string text)
    {
        await channel.SendMessageAsync(text);
        await ctx.RespondAsync($"Sent to {channel.Name}.");
    }
}
```

## A medium example: find things anywhere in your code

`DiscordContext` is a static class. From any code in your app (no bot object needed), it reads what the bot has in memory:

```csharp
using SimpleDiscordNet.Context;
using SimpleDiscordNet.Entities;

public static class Lookups
{
    public static async Task WelcomeAsync(ulong guildId, ulong userId)
    {
        DiscordGuild? guild = DiscordContext.GetGuild(guildId);
        DiscordMember? member = DiscordContext.GetMember(guildId, userId);
        if (guild is null || member is null) return;

        DiscordChannel? general = guild.Channels.FirstOrDefault(c => c.Name == "general");
        if (general is not null)
            await general.SendMessageAsync($"Welcome, {member.DisplayName}!");
    }
}
```

This reads memory only, so it returns `null` for anything the bot has not received yet. When you need a copy that is read from Discord if it is missing, use the bot's `Get...Async` methods. [Entity Cache and Preload](Entity-Cache-and-Preload) explains which one to use.

## The entity pages

| Page | What is on it |
|------|---------------|
| [Channels](Entity-Channels) | Sending, editing and deleting channels; threads, forum posts, hidden channels |
| [Channel Permission Overwrites](Channel-Permission-Overwrites) | Allow or deny things in one channel for a role or member |
| [Guilds, Members, Roles and Users](Entity-Guilds-Members-Roles) | Servers, members and their roles, users and DMs |
| [Messages](Entity-Messages) | Pins, forwards, polls, searching, application emojis |
| [Entity Cache and Preload](Entity-Cache-and-Preload) | What is cached, `useCache`, preload options |
| [Live Collections](Live-Collections) | Lists that notify a user interface when they change |
| [Moderation](Moderation) | Ban, kick, timeout and roles |
| [Embeds](Embeds) | Rich messages |

## Common mistakes

- Using `DiscordContext` before the bot has started or before a server has arrived: its lists are empty then.
- Using entities in raw mode, where there is no cache. See [Raw Mode](Raw-Mode).

## Next steps

- [Events](Events) to react when entities change
- [API Reference](API-Reference) for every member
