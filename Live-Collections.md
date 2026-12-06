# Live Collections

Lists of servers, channels and members that tell your user interface when something is added, removed or changed.

## Before you start

- This is for desktop apps (WPF, MAUI, Avalonia) that show Discord data in lists. A normal bot does not need it: use the ordinary lookups in [Entities](Entities).
- The collections read from the entity cache, so they hold only what the cache holds. See [Entity Cache and Preload](Entity-Cache-and-Preload). Members need the `GuildMembers` intent.
- Raw mode keeps no cache, so there are no live collections there ([Raw Mode](Raw-Mode)).
- Give the builder your UI thread's `SynchronizationContext` (`WithSynchronizationContext`), so the library delivers the change notifications on that thread.

## A simple example

`DiscordContext.LiveGuilds` is a dictionary of servers. Its `Values` is a list you can give straight to a list control:

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Context;

// A stand-in for your own control, such as a WPF ListView
public sealed class GuildListControl { public System.Collections.IEnumerable? ItemsSource { get; set; } }

public static class LiveSimple
{
    public static async Task StartAsync(string token, GuildListControl guildList)
    {
        DiscordBot bot = DiscordBot.NewBuilder()
            .WithToken(token)
            .WithIntents(DiscordIntents.Guilds)
            .WithSynchronizationContext(SynchronizationContext.Current)
            .Build();

        await bot.StartAsync();

        guildList.ItemsSource = DiscordContext.LiveGuilds!.Values;
    }
}
```

Run `StartAsync` from your UI thread (for example in a window's `Loaded` handler), so that `SynchronizationContext.Current` is the UI one.

## A medium example: members and channels of one server

```csharp
using SimpleDiscordNet.Context;

public sealed class ItemsControl { public System.Collections.IEnumerable? ItemsSource { get; set; } }

public static class LiveServerView
{
    public static void Show(ulong guildId, ItemsControl memberList, ItemsControl channelList)
    {
        // Each call returns null when the cache holds nothing for that server yet
        memberList.ItemsSource = DiscordContext.GetLiveMembersForGuild(guildId);
        channelList.ItemsSource = DiscordContext.GetLiveChannelsForGuild(guildId);
    }
}
```

These lists implement `INotifyCollectionChanged`, so a bound control updates itself when a member joins, leaves or changes, or a channel is created or deleted. Large updates, such as a server's member list arriving in chunks, are applied in batches, so the control is not redrawn once per member.

## Snapshots or live lists

| You want | Use |
|----------|-----|
| One look at the data (a command, a report) | The snapshots: `DiscordContext.Guilds`, `Channels`, `Members`, `Roles`, `Users`, `GetMembersInGuild(id)` |
| A list that keeps itself current for a UI | The live ones: `LiveGuilds`, `GetLiveMembersForGuild(id)`, `GetLiveChannelsForGuild(id)` |

`DiscordContext.LiveChannels` and `LiveMembers` flatten every server into one list. They work, but for binding to a control the per-server lists above are faster.

## Common mistakes

- Binding before the bot has started: the lists are empty or `null`. Bind after `StartAsync`, and expect servers to arrive over the next moments.
- Forgetting `WithSynchronizationContext` in a UI app. The notifications then are not marshaled to your UI thread.

## Next steps

- [Entity Cache and Preload](Entity-Cache-and-Preload)
- [Entities](Entities)
