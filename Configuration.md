# Configuration

Learn how to configure SimpleDiscordNet for your bot's needs.

## Basic Configuration

Configure your bot with the builder:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMessages)
    .Build();
```

Or with `DiscordBotOptions`, which suits dependency injection:

```csharp
var options = new DiscordBotOptions
{
    Token = "YOUR_BOT_TOKEN",
    Intents = DiscordIntents.Guilds | DiscordIntents.GuildMessages
};

var bot = DiscordBot.FromOptions(options);
```

## Bot Options

### Required Options

- **Token** - Your Discord bot token from the [Discord Developer Portal](https://discord.com/developers/applications)
- **Intents** - Gateway intents your bot needs

### Optional Options

- **PreloadGuilds** - Preload guild cache on startup using REST (default: true with `DiscordBotOptions`, off with the builder unless you call `WithPreloadOnStart`)
- **PreloadChannels** - Preload channel cache on startup using REST (default: true with `DiscordBotOptions`, off with the builder)
- **PreloadMembers** - Preload member cache on startup using REST (default: false, requires `GuildMembers` intent)
- **AutoLoadFullGuildData** - Automatically load complete guild data after `GUILD_CREATE` (default: true)
- **DevelopmentMode** - Sync slash commands immediately on startup (default: false)
- **DevelopmentGuildIds** - Guild IDs for development command sync
- **SynchronizationContext** - Thread context for UI marshaling (see [UI Binding](#ui-binding))
- **MinimumLogLevel** - Minimum log level to emit (default: `LogLevel.Trace`)
- **LogSink** - Optional log sink to mirror logs to your application
- **EnableGatewayDebug** - Log outgoing gateway payloads at Debug level. Identify and Resume payloads are hidden because they carry your token

## Gateway Intents

Intents control what events your bot receives:

```csharp
// Minimal intents
var intents = DiscordIntents.Guilds;

// Multiple intents
var intents = DiscordIntents.Guilds
    | DiscordIntents.GuildMessages
    | DiscordIntents.MessageContent;

// All non-privileged intents
var intents = DiscordIntents.AllUnprivileged;
```

### Common Intents

| Intent | Purpose | Privileged |
|--------|---------|-----------|
| `Guilds` | Guild/channel/role events | No |
| `GuildMessages` | Message events in guilds | No |
| `MessageContent` | Access message content | Yes |
| `GuildMembers` | Member join/leave events | Yes |
| `DirectMessages` | DM events | No |

**Note:** Privileged intents must be enabled in the Discord Developer Portal. The default intents include `MessageContent`, so if you don't pass your own, enable it there. Without it, Discord closes the connection with code 4014 and the bot stops reconnecting.

## UI Binding

SimpleDiscordNet supports live observable collections for UI frameworks like WPF, MAUI, and Avalonia. Configure the `SynchronizationContext` to marshal collection change notifications to the UI thread:

### Using Builder API

```csharp
// Capture the UI thread's synchronization context
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .WithSynchronizationContext(SynchronizationContext.Current) // Capture current thread
    .Build();

await bot.StartAsync();

// Bind live collections to UI
myListView.ItemsSource = DiscordContext.LiveGuilds.Values;
myMemberList.ItemsSource = DiscordContext.GetLiveMembersForGuild(guildId);
```

### Using Options API

```csharp
var options = new DiscordBotOptions
{
    Token = token,
    Intents = DiscordIntents.Guilds | DiscordIntents.GuildMembers,
    SynchronizationContext = SynchronizationContext.Current // Capture UI thread
};

var bot = DiscordBot.FromOptions(options);
await bot.StartAsync();
```

### WPF Example

```csharp
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();

        // Configure bot on UI thread
        var bot = DiscordBot.NewBuilder()
            .WithToken(token)
            .WithIntents(intents)
            .WithSynchronizationContext(SynchronizationContext.Current)
            .Build();

        _ = bot.StartAsync();

        // Bind to live observable collection
        GuildListBox.ItemsSource = DiscordContext.LiveGuilds.Values;
    }
}
```

### MAUI Example

```csharp
public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        var bot = DiscordBot.NewBuilder()
            .WithToken(token)
            .WithIntents(intents)
            .WithSynchronizationContext(SynchronizationContext.Current)
            .Build();

        _ = bot.StartAsync();

        // Bind CollectionView to live members
        MemberCollectionView.ItemsSource = DiscordContext.GetLiveMembersForGuild(guildId);
    }
}
```

**Benefits:**
- **Automatic Updates**: UI reflects changes immediately as Discord events occur
- **Thread-Safe**: All updates are marshaled to the UI thread
- **Batch Operations**: Large updates (like 1000+ member chunks) fire single notifications
- **No Polling**: No need to manually refresh or poll for changes

**Without SynchronizationContext:**
If you don't configure `SynchronizationContext`, observable collections still work but change notifications may fire on background threads. This is fine for non-UI scenarios or if you manually marshal updates.

## Preloading Cache

Control what gets preloaded on startup:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .WithPreloadOnStart(
        guilds: true,    // Preload guilds via REST
        channels: true,  // Preload channels via REST
        members: false   // Don't preload members (heavy operation)
    )
    .Build();
```

**Notes:**
- Preloading members requires the `GuildMembers` privileged intent
- Large servers with 1000+ members may take significant time to preload
- All entities are automatically cached from gateway events regardless of preload settings

## Dependency Injection

Register with ASP.NET Core:

```csharp
services.AddSingleton<IDiscordBot>(provider =>
{
    var options = new DiscordBotOptions
    {
        Token = configuration["Discord:Token"],
        Intents = DiscordIntents.Guilds | DiscordIntents.GuildMessages
    };
    return DiscordBot.FromOptions(options);
});
```

### Services in Handlers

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

`DiscordBot` and `IDiscordBot` are always available, even without `WithServices`. When building from options, set `Services`.

Each handler class is created once, on first use, so treat it as a singleton. To use scoped services such as a database context, inject a factory and create a scope inside your handler.

## Environment Variables

Store your token securely:

```csharp
var token = File.ReadAllText("token.txt").Trim();
var options = new DiscordBotOptions
{
    Token = token,
    Intents = DiscordIntents.Guilds
};
```

Or use `appsettings.json`:

```json
{
  "Discord": {
    "Token": "YOUR_BOT_TOKEN",
    "Intents": "Guilds,GuildMessages"
  }
}
```

## Next Steps

- [Commands](Commands) - Set up slash commands
- [Events](Events) - Handle Discord events
- [API Reference](API-Reference) - Detailed API documentation
