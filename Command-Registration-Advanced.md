# Command Registration: Advanced

> **Advanced.** A normal bot doesn't need this page: [Command Registration](Command-Registration) covers global and per-server commands. Read on if you limit commands to a list of servers, run a bot that lives in one server as a client of a host, or load plugins while the bot runs. Not sure which setup you have? See [Choosing Your Setup](Choosing-Your-Setup).

## Before you start

- Read [Command Registration](Command-Registration) first. This page builds on it.

## Only in certain servers

`[ServerList("name")]` registers a command only in the servers in a named list that you fill while the bot runs. It is explained, with examples, on [Command Checks and Cooldowns](Command-Checks-and-Cooldowns#named-lists-of-users-and-servers). A command can't have both `[Global]` and `[ServerList]` (SDN017).

## A bot for one server

`ForServer` says this bot lives in one server. It is what a client of a host uses.

```csharp
var oneServerBot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds)
    .ForServer(123456789012345678)
    .Build();
```

Everything it has is registered in that server as soon as it starts, and nowhere else. It has no global list, so `[Global]` and `WithCommandRegistration` do nothing for it, and `SyncGlobalCommandsAsync` throws.

## Adding and removing code while the bot runs

If you load an assembly while the bot is running, such as a plugin, tell the bot:

```csharp
public static class PluginLoader
{
    public static void Load(DiscordBot bot, System.Reflection.Assembly plugin)
    {
        int added = bot.AddCommands(plugin);        // its commands, buttons, modals, autocomplete
        Console.WriteLine($"Added {added} sets of handlers");
    }

    public static void Unload(DiscordBot bot, System.Reflection.Assembly plugin)
    {
        bot.RemoveCommands(plugin);                 // takes them all off again, in every server
    }
}
```

`RemoveCommands` also removes the assembly's event handlers, forms, error handler and owner-only handlers, so the assembly can be unloaded. Call it on each bot that uses the assembly. Code that registers itself the first time it is used is picked up without `AddCommands`; the call makes sure for an assembly nothing has touched yet. On a stopped bot nothing is sent to Discord.

Commands you create in code, with no attributes, are on [Runtime Commands](Runtime-Commands).

## Common mistakes

- **Expecting `[Global]` to work in a `ForServer` bot.** It has no global list.
- **Putting `[Global]` and `[ServerList]` on one command.** That is build error SDN017.
- **Unloading a plugin without `RemoveCommands`.** Its handlers stay registered, so the assembly can't be unloaded.

## Next

- [Server Hosting](Server-Hosting): the host that one-server client bots connect to
- [Runtime Commands](Runtime-Commands): commands made in code, with no attributes
- [Command Checks and Cooldowns](Command-Checks-and-Cooldowns#named-lists-of-users-and-servers): filling named server lists
