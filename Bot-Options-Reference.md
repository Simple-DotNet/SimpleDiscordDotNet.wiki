# Bot Options Reference

Every setting for the everyday parts of a bot, with its default, as a builder method and as a `DiscordBotOptions` property. Sharding, addresses, raw mode and hosting are in [Bot Options Reference: Advanced](Bot-Options-Reference-Advanced).

**Before you start:** read [Configuration](Configuration) first. It shows the two ways to set a bot up, the builder and `DiscordBotOptions`. Each row below gives both.

## A simple example

Most bots set three things:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMessages)
    .WithLogger(new NativeLogger(LogLevel.Information))
    .Build();
```

## A medium example

The same bot with options, for an app that reads settings from a file and logs into its own logger:

```csharp
var options = new DiscordBotOptions
{
    Token = settings.Token,
    Intents = DiscordIntents.Guilds | DiscordIntents.GuildMessages | DiscordIntents.GuildMembers,
    MinimumLogLevel = LogLevel.Information,
    LogSink = message => myLogger.Write(message.ToString()),
    PreloadGuilds = true,
    PreloadChannels = true,
    CommandRegistration = CommandRegistration.PerServer,
    Services = serviceProvider,
};

var bot = DiscordBot.FromOptions(options);
```

## The basics

| Option | Builder method | Default | What it does |
|---|---|---|---|
| `Token` | `WithToken(string)` | none, required | The bot token. A blank token makes `Build()` and `FromOptions` throw. |
| `Intents` | `WithIntents(DiscordIntents)` | `Guilds`, `GuildMessages`, `DirectMessages`, `MessageContent` | Which events Discord sends. `MessageContent` and `GuildMembers` are privileged: switch them on in the Developer Portal. |
| `Services` | `WithServices(IServiceProvider)` | none | Services for the constructors of your handler classes. See [Configuration](Configuration#services-in-handlers). |
| `JsonOptions` | `WithJsonOptions(JsonSerializerOptions)` | the library's source-generated options | How payloads are written and read. Change it only if you know why: it must keep the library's resolver for AOT. |
| `TimeProvider` | `WithTimeProvider(TimeProvider)` | the system clock | A clock for tests. |
| `SynchronizationContext` | `WithSynchronizationContext(SynchronizationContext?)` | none | Thread that raises live-collection change notifications. See [UI binding](Configuration#ui-binding). |
| `Server` | `ForServer(ulong)` | none: every server the bot is in | Makes the bot for one server only, as a client of a [host](Hosting-Clients) is. `0` is refused. |

```csharp
// One bot that serves a single server, and registers its commands there only
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .ForServer(123456789012345678)
    .Build();
```

## Logging

| Option | Builder method | Default | What it does |
|---|---|---|---|
| `MinimumLogLevel` | `WithLogger(new NativeLogger(level))` | `LogLevel.Trace` (everything) | Messages below this level are dropped. Levels, lowest first: `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical`. |
| `LogSink` | `WithLogger(new NativeLogger(level, sink))` | none | A method that also receives every log message, so you can pass them to your own logger. |
| `EnableGatewayDebug` | `WithGatewayDebug()` | off | Logs the payloads the bot sends on the gateway, at `Debug` level. Login and resume payloads are hidden because they carry the token. Use it to diagnose close code 4002. |

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    // The debug payloads are logged at Debug level, so the minimum level must be Debug or lower to see them
    .WithLogger(new NativeLogger(LogLevel.Debug, message => Console.WriteLine(message)))
    .WithGatewayDebug() // only while you chase a gateway problem
    .Build();
```

## Cache

The cache fills from Discord's events by itself. These settings add reads at start. The first three are **off** unless you turn them on, with the builder and with options alike.

| Option | Builder method | Default | What it does |
|---|---|---|---|
| `PreloadGuilds` | `WithPreloadOnStart(guilds: true, ...)` | off | Reads the server list with REST at start. |
| `PreloadChannels` | `WithPreloadOnStart(channels: true, ...)` | off | Reads every server's channels at start. |
| `PreloadMembers` | `WithPreloadOnStart(members: true, ...)` | off | Reads every server's members at start. Needs the `GuildMembers` intent and can be heavy. |
| `AutoLoadFullGuildData` | `WithAutoLoadFullGuildData(bool)` | on | After a server's `GUILD_CREATE`, loads its missing channels, asks for the full member list through the gateway and caches roles and emojis, then raises `GuildReady`. Turn it off to load data yourself. Members need the `GuildMembers` intent. |

`WithPreloadOnStart` takes `guilds: true, channels: true, members: false` as its own defaults, so calling it with no arguments turns on guilds and channels only.

Preloading is ignored in [raw mode](Raw-Mode) and on a distributed coordinator, which runs no shard. A distributed worker preloads once, when its first shard exists, for the servers of the shards it runs by then. The servers of a shard it is given later are filled by their `GUILD_CREATE`, and their members are not preloaded.

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMembers)
    .WithPreloadOnStart(guilds: true, channels: true, members: true)
    .WithAutoLoadFullGuildData(false) // you ask for members yourself
    .Build();
```

## Commands

| Option | Builder method | Default | What it does |
|---|---|---|---|
| `CommandRegistration` | `WithCommandRegistration(CommandRegistration)` | `Global` | `Global`: one list for every server, which Discord can take up to an hour to show. `PerServer`: each server gets its own list as it arrives at every start, so a change shows at once. A command marked `[Global]` or `[UserInstallable]` stays global either way, and `[ServerList]` keeps a command in its listed servers either way. A bot made with `ForServer` ignores this setting. See [Commands](Commands). |
| `TrustedAssemblies` | `TrustAssembly(Assembly)` (call it once per assembly) | only your own app | Lets the owner-only handlers (`[OnRawEvent]`, `[OnShardConnected]` and the rest) in another assembly run, such as a library of yours. Your app's own assembly is always trusted. |

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithCommandRegistration(CommandRegistration.PerServer) // changes show at once while you develop
    .TrustAssembly(typeof(MyMonitoring).Assembly)
    .Build();
```

## Traffic

| Option | Builder method | Default | What it does |
|---|---|---|---|
| `HeavyServers` | `WithHeavyServers(HeavyServerSettings)` | the defaults of `HeavyServerSettings` | When a server counts as heavy and what the bot does about it. You can change it while running with `bot.Traffic.HeavyServers`. |
| `MessageQueue` | `WithMessageQueueDefaults(MessageQueueSettings)` | the defaults of `MessageQueueSettings` | Default settings for the per-channel message queues (`bot.EnqueueMessage`). A channel's own settings, from `bot.ConfigureMessageQueue`, win. |

Both settings objects check their numbers when you build the bot and throw if one is out of range.

## Common mistakes

- **Expecting a preload by default.** `DiscordBotOptions` and the builder both default to off.
- **A log sink that throws.** The logger skips a sink that throws and still gives the message to the others, so you won't see the failure. Catch errors inside your sink.
- **`CommandRegistration.PerServer` with `ForServer`.** The bot for one server registers there anyway; the setting does nothing.

## Next steps

- [Bot Options Reference: Advanced](Bot-Options-Reference-Advanced) - sharding, addresses, raw mode, hosting
- [Configuration](Configuration) - the short entry point
