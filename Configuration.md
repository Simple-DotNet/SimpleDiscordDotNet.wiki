# Configuration

How to set up a bot: with the builder or with `DiscordBotOptions`, plus the settings most bots need (intents, preloading, services). Every other setting has its own page, linked below.

**Before you start:** a bot token from the [Discord Developer Portal](https://discord.com/developers/applications) and the intents your bot needs (see [Gateway intents](#gateway-intents)).

## Two ways to configure a bot

Both ways build the same bot. Pick the one that fits your app.

**The builder** reads like a sentence. Good for small apps and `Program.cs`:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMessages)
    .Build();

await bot.StartAsync();
```

**`DiscordBotOptions`** is one settings object. Good for dependency injection and for settings you read from a file:

```csharp
var options = new DiscordBotOptions
{
    Token = "YOUR_BOT_TOKEN",
    Intents = DiscordIntents.Guilds | DiscordIntents.GuildMessages
};

var bot = DiscordBot.FromOptions(options);
await bot.StartAsync();
```

Only the token is required. `Build()` and `FromOptions` both throw `InvalidOperationException` ("Token is required") when it is empty. `FromOptions` also checks the numbers and addresses you gave and throws `ArgumentException` or `ArgumentOutOfRangeException` with a message that says which setting is wrong.

Never write a real token into code you share. Read it from an environment variable or a file:

```csharp
string token = Environment.GetEnvironmentVariable("DISCORD_TOKEN")
    ?? throw new InvalidOperationException("Set the DISCORD_TOKEN environment variable.");

var bot = DiscordBot.NewBuilder().WithToken(token).Build();
```

## Where every setting is explained

| You want to | Page |
|---|---|
| See every builder method and option, with its default | [Bot Options Reference](Bot-Options-Reference) and [Bot Options Reference: Advanced](Bot-Options-Reference-Advanced) |
| Send calls to a proxy, a host or a test server, or skip the system proxy | [Custom Addresses and Proxy](Custom-Addresses-and-Proxy) |
| Forward Discord's events instead of handling them | [Raw Mode](Raw-Mode) |
| Run client bots through your bot | [Server Hosting](Server-Hosting) |
| Run many shards | [Sharding](Sharding) |
| Read the application's flags (which privileged intents are on) | [Application Info](Application-Info) |

## Gateway intents

Intents tell Discord which events your bot wants. Ask only for what you use.

```csharp
// Just server events
DiscordIntents intents = DiscordIntents.Guilds;

// Server events, messages in servers, and the text of messages
DiscordIntents more = DiscordIntents.Guilds
    | DiscordIntents.GuildMessages
    | DiscordIntents.MessageContent;

// Every intent that doesn't need a switch in the Developer Portal
DiscordIntents safe = DiscordIntents.AllUnprivileged;
```

| Intent | What it gives you | Privileged |
|---|---|---|
| `Guilds` | Server, channel and role events | No |
| `GuildMessages` | Message events in servers | No |
| `MessageContent` | The text of messages | Yes |
| `GuildMembers` | Members joining and leaving | Yes |
| `DirectMessages` | Direct message events | No |

A privileged intent must be switched on for your bot in the Developer Portal. If you don't pass `Intents`, the default is `Guilds | GuildMessages | DirectMessages | MessageContent`, which includes `MessageContent`, so switch that one on or pass your own. Without it, Discord closes the connection with code 4014 and the bot stops reconnecting.

To check from code which privileged intents are switched on, see [Application Info](Application-Info).

## UI binding

In a desktop app (WPF, MAUI, Avalonia) the library keeps live collections, such as `DiscordContext.LiveGuilds`, that your lists can bind to. Give the bot the UI thread's `SynchronizationContext` and it raises the collection's change notifications on that thread:

```csharp
// Build the bot on the UI thread, so SynchronizationContext.Current is the UI's
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMembers)
    .WithSynchronizationContext(SynchronizationContext.Current)
    .Build();

await bot.StartAsync();

myListView.ItemsSource = DiscordContext.LiveGuilds.Values;
myMemberList.ItemsSource = DiscordContext.GetLiveMembersForGuild(guildId);
```

With options, set `SynchronizationContext = SynchronizationContext.Current`. Without it the collections still work, but change notifications can arrive on a background thread, which is fine for apps with no UI. In [raw mode](Raw-Mode) there is no cache, so there is nothing to bind.

## Preloading the cache

The cache fills from Discord's events by itself. Preloading also reads servers, channels and members with REST calls at start, so they are there before their events arrive. It is **off** unless you ask, with the builder and with `DiscordBotOptions` alike.

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .WithPreloadOnStart(
        guilds: true,    // read the server list
        channels: true,  // read every server's channels
        members: false)  // members are heavy; needs the GuildMembers intent
    .Build();
```

The same with options: `PreloadGuilds = true, PreloadChannels = true, PreloadMembers = false`.

- Preloading members needs the `GuildMembers` privileged intent, and a server with thousands of members takes a while.
- Raw mode ignores preloading, and so does a distributed coordinator (it runs no shard). See [Bot Options Reference](Bot-Options-Reference#cache) for the details.

## Dependency injection

Register the bot with your container. This sample uses ASP.NET Core's `IServiceCollection`:

```csharp
services.AddSingleton<IDiscordBot>(provider =>
{
    var options = new DiscordBotOptions
    {
        Token = configuration["Discord:Token"]!,
        Intents = DiscordIntents.Guilds | DiscordIntents.GuildMessages,
        Services = provider // lets handler classes take services, see below
    };
    return DiscordBot.FromOptions(options);
});
```

Keep the token in a secret store or environment variable, not in a committed `appsettings.json`. A binding like this one reads it from `configuration`:

```json
{
  "Discord": {
    "Token": "set-me-from-a-secret-store"
  }
}
```

### Services in handlers

Command, component and event classes can take services through their constructors. Pass your service provider to the bot, and the source generator does the rest, with no reflection.

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithServices(serviceProvider)
    .Build();

public sealed class ShopCommands(IDatabase database, IDiscordBot bot)
{
    [SlashCommand("balance", "Show your balance")]
    public async Task<string> BalanceAsync(InteractionContext ctx)
    {
        decimal balance = await database.GetBalanceAsync(ctx.UserId);
        return $"You have {balance} coins.";
    }
}
```

`DiscordBot` and `IDiscordBot` are always available to a handler class, even without `WithServices`. When you build from options, set `Services`.

Each bot builds its own instance of a handler class the first time it uses it, so treat the class as a singleton. To use scoped services such as a database context, inject a factory and create a scope inside the handler.

## Common mistakes

- **No token, or the wrong intents.** The bot throws on `Build()`, or Discord closes the connection with 4014 (intent not switched on).
- **Expecting preloaded servers.** Preloading is off by default. Wait for the events, or turn it on.
- **Binding live collections from a background thread.** Pass `SynchronizationContext.Current` from the UI thread.

## Next steps

- [Bot Options Reference](Bot-Options-Reference) - every setting
- [Commands](Commands) - slash commands
- [Events](Events) - Discord events
- [API Reference](API-Reference) - detailed API documentation
