# Server Index

> **Advanced tool.** Any bot can use this, but most don't need it. If you are just starting, see [Getting Started](Getting-Started) and [Choosing Your Setup](Choosing-Your-Setup).

Find a server by its ID, its name or a label you gave it, without loading the whole cache.

## Before you start

- The index is kept from Discord's server events, so it works in [raw mode](Raw-Mode) too, where there is no cache.
- It is on the bot object (`bot.GetIndexedServer` and the others below).
- Server names repeat and owners rename servers. Keep the server's ID, or a label you chose, and treat the name as something to show.

## A simple example

```csharp
using SimpleDiscordNet;

public static class IndexSimple
{
    public static void Show(DiscordBot bot, ulong guildId)
    {
        IndexedServer? server = bot.GetIndexedServer(guildId);
        if (server is null)
        {
            Console.WriteLine("The bot has not seen that server.");
            return;
        }

        Console.WriteLine($"{server.GuildId}: {server.Name} on shard {server.ShardId}, label {server.Label ?? "none"}");
    }
}
```

An `IndexedServer` has `GuildId`, `Name` (empty until Discord sends it), `ShardId` (`-1` while the bot does not know the shard count yet) and `Label` (or `null`).

## Finding servers

```csharp
// By name: always a list, because names are not unique
foreach (IndexedServer s in bot.FindServersByName("Gaming"))
    Console.WriteLine(s.GuildId);

// By a label you set (see below)
IndexedServer? mine = bot.FindServerByLabel("client-1042");

Console.WriteLine($"{bot.IndexedServerCount} servers in the index");
```

`FindServersByName` ignores case unless you pass `ignoreCase: false`.

## A medium example: labels for your own customers

If you run the bot for customers, give each server a label such as the customer's ID. Labels are unique: giving a label another server has throws `InvalidOperationException`. Labels live in memory only, so set them again after a restart. A server may be labelled before the bot has seen it, and leaving a server removes its label.

```csharp
using SimpleDiscordNet;

public static class Customers
{
    public static void Load(DiscordBot bot, IReadOnlyDictionary<string, ulong> customerServers)
    {
        foreach ((string customer, ulong guildId) in customerServers)
            bot.SetServerLabel(guildId, customer);
    }

    public static void Rename(DiscordBot bot, ulong guildId) => bot.SetServerLabel(guildId, "new-label");

    public static void Unlabel(DiscordBot bot, ulong guildId) => bot.SetServerLabel(guildId, null);
}
```

## Common mistakes

- Using the name as a key. Two servers can share a name, and a rename changes it.
- Expecting labels to be saved. They are not; load them again at start.
- Setting the same label on two servers. The second call throws.

## Next steps

- [Statistics](Statistics) for per-server figures
- [Entity Cache and Preload](Entity-Cache-and-Preload)
