# Command Registration

Registration is how your commands get from your code to Discord's list of commands. Good news: the bot does it for you when it starts. This page explains the two modes, how to choose where a command works, and the few cases where you call something yourself.

## Before you start

- A bot with at least one `[SlashCommand]`. See [Slash Commands](Slash-Commands).
- The source generator, which comes with the package. If the bot has no generated commands at all, there is nothing to register.

## What happens by default

You write nothing:

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Primitives;

var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .Build();

await bot.StartAsync();
// Your commands are now being sent to Discord.
```

In the default mode, `CommandRegistration.Global`:

1. The bot sends **one global list** when it starts. Global commands work in every server the bot is in, but Discord can take up to an hour to show a change.
2. Each server also gets its **own list** as the server arrives, at every start. It holds only that server's own commands (the ones limited with `[ServerList]`), or is empty. The empty list is on purpose: it removes server commands left by an older version of your bot.
3. Within one run, a server's list is only sent again when it changes. A failed send is retried by itself, with longer and longer waits (from 30 seconds up to 10 minutes, eight times).

Step 2 costs one low-priority call per server at every start.

## Choosing a mode: global or per server

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .WithCommandRegistration(CommandRegistration.PerServer)
    .Build();
```

| Mode | What it does | Use it when |
|------|--------------|-------------|
| `Global` (default) | One global list. Changes can take up to an hour to show | Your bot is public and stable |
| `PerServer` | Every server gets its own copy of your commands as it arrives. Changes show at once | You are developing, or your bot is in a few servers |

A good routine: use `PerServer` while you build and test, so every change shows straight away, then switch to `Global` for release.

## Forcing a command to be global

In `PerServer` mode a command only exists in the servers the bot is in. Mark it `[Global]` and it goes in the global list whatever the mode:

```csharp
public class PublicCommands
{
    [Global]
    [SlashCommand("invite", "Get the bot invite")]
    public string Invite() => "https://example.com/invite";

    [Global(AllowDMs = true)]
    [SlashCommand("about", "About this bot")]
    public string About() => "A friendly bot.";
}
```

## Where a command can be used

By default a command works in servers only. These attributes widen that:

| Attribute | Works in |
|-----------|----------|
| none | Servers only |
| `[Global(AllowDMs = true)]` | Servers, and in direct messages with the bot. DMs only work for global commands |
| `[UserInstallable]` | Servers, DMs with the bot, and anywhere else a person has installed the app to their own account |

For `[UserInstallable]`, also turn on **User Install** for your app in the Developer Portal. `[UserInstallable]` makes the command global too.

These can go on a method, or on a command group class (and then count for the classes that inherit from it too).

## More options

Limiting commands to a named list of servers (`[ServerList]`), a bot that lives in one server (`ForServer`, used by clients of a host), and loading plugins while the bot runs are on [Command Registration: Advanced](Command-Registration-Advanced). Most bots don't need them.

## Calling it yourself

You almost never need to. Both exist for special cases, such as forcing a refresh:

```csharp
// Send these servers' lists now
await bot.SyncSlashCommandsAsync(new[] { "123456789012345678" });

// Send the global list now (Discord can take up to an hour to show it)
await bot.SyncGlobalCommandsAsync();
```

- `SyncSlashCommandsAsync` sends the per-server commands (`PerServer`, `[ServerList]`, `ForServer`) for each server given. A server with none gets an empty list. It throws if Discord refuses.
- `SyncGlobalCommandsAsync` sends the global commands. It throws when the bot has no generated commands and never sent a list, which usually means the generator isn't referenced.

## Common mistakes

- **Waiting for a global command to appear.** It can take up to an hour. Switch to `PerServer` while developing.
- **Calling `SyncGlobalCommandsAsync` on every start.** The bot already does, and sends again only if something changed.
- **Removing a command and still seeing it.** Discord updates global lists slowly. Server lists update at once.

## Next

- [Translating commands](Command-Translations)
- [Command Permissions](Permissions)
- [Command Registration: Advanced](Command-Registration-Advanced)
