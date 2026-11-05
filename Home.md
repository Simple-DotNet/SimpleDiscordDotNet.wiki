# Welcome to SimpleDiscordDotNet

A lightweight, dependency-free Discord bot SDK for .NET 10 that provides direct access to Discord API v10 (REST + Gateway).

## 🚀 Quick Links

- **[Beginner's Guide](Beginners-Guide)** - Complete guide for Discord bot beginners
- **[Command Permissions](Permissions)** **⭐ NEW v1.8.0** - Control who can use slash commands with dual-layer permissions
- **[Working with Entities](Entities)** - Comprehensive guide to channels, guilds, members, and more
- **[Components](Components)** - Buttons, select menus, file attachments, and interactive components
- **[Getting Started](Getting-Started)** - Build your first bot in minutes
- **[Installation](Installation)** - NuGet and source reference setup
- **[Examples](Examples)** - Easy-to-follow examples for beginners
- **[API Reference](API-Reference)** - Complete API documentation
- **[Discord Community](https://discord.gg/2KrUPCgh)** - Join our Discord server for support and discussions

## 📦 Installation

```bash
dotnet add package SimpleDiscordDotNet
```

**NuGet:** https://www.nuget.org/packages/SimpleDiscordDotNet/
**GitHub:** https://github.com/Simple-DotNet/SimpleDiscordDotNet

## ✨ Key Features

### Core Features
- **Slash commands with full option support** - Attribute-based handlers with constraints, choices, autocomplete, and all Discord option types (STRING, INTEGER, NUMBER, BOOLEAN, USER, CHANNEL, ROLE)
- **🆕 v1.8.0: Dual-layer command permissions** - Discord-level defaults + runtime per-guild custom rules
- **Components and modals** - Buttons, select menus, and forms
- **Zero external dependencies** - BCL only
- **Builder pattern** and DI-friendly
- **Global static event hub** for logs and domain events
- **Source generator** for zero-reflection command/component discovery
- **Native AOT compatible** - Trimming and AOT support, verified by a native smoke test in CI
- **Horizontal sharding** - One shard per process, or distributed coordinator/worker (experimental)
- **Enhanced InteractionContext** - Direct Member and Guild access without cache lookups
- **File attachments on responses** - Auto-defer + multipart upload for files on slash commands, followups, and edits
- **Typed entities** - `DiscordWebhook`, `DiscordSticker`, `DiscordInvite` for strongly-typed API results

### Rich Discord API v10 Support
- **Messages:** send, edit, delete, bulk delete, pin/unpin
- **Reactions:** add, remove, clear, get users who reacted
- **Embeds & Components:** rich embeds, buttons, selects, modals
- **Permissions:** channel overwrites (per-role and per-member)
- **Roles:** create, edit, delete, assign/remove, permission checking
- **Channels:** create, edit, delete, categories, text, voice
- **Threads:** create, join, leave, add/remove members
- **Moderation:** kick, ban, unban, role assignment
- **Events:** comprehensive gateway events for all entity changes
- **Rate Limiting:** advanced bucket tracking, monitoring, and zero message loss

### Ambient DiscordContext
- Access cached **Guilds/Channels/Members/Users/Roles** from anywhere
- **🆕 Live observable collections** - Thread-safe `INotifyCollectionChanged` for WPF/MAUI/Avalonia UI binding
- **Filtered collections** (Categories, TextChannels, VoiceChannels, Threads)
- **Helper methods** for querying by guild, category, role
- **Type-safe, read-only snapshots** (backward compatible)

## 📚 Documentation

### Getting Started
- **[Getting Started](Getting-Started)** - Your first Discord bot
- **[Installation](Installation)** - Setup and configuration
- **[Configuration](Configuration)** - Builder, options, and dependency injection

### Commands & Interactions
- **[Commands](Commands)** - Slash command creation and handling
- **[Command Permissions](Permissions)** - Control who can use commands
- **[Components](Components)** - Buttons, selects, modals, and forms

### Messages & Server Management
- **[Embeds](Embeds)** - Sending rich messages
- **[Working with Entities](Entities)** - Channels, guilds, members, messages, and roles
- **[Moderation](Moderation)** - Member moderation tools

### Data Access & Events
- **[Events](Events)** - Handling Discord gateway events

### Advanced Topics
- **[Sharding](Sharding)** - Horizontal scaling with distributed coordinator/worker architecture
- **[Performance](Performance-Optimizations)** - How the library stays fast, and tips for your bot
- **[Rate Limit Monitoring](Rate-Limit-Monitoring)** - Advanced rate limiting with monitoring
- **[API Reference](API-Reference)** - Quick method reference
- **[FAQ](FAQ)** - Common questions and troubleshooting

## 💡 Quick Example

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

// Define your commands with options
public sealed class MyCommands
{
    [Ephemeral]
    [SlashCommand("greet", "Greet someone")]
    public async Task GreetAsync(
        InteractionContext ctx,
        [CommandOption("name", "Person's name", MinLength = 2, MaxLength = 32)]
        string name,
        [CommandOption("style", "Greeting style", Choices = "Friendly:👋,Formal:🤝,Casual:✌️")]
        string style)
    {
        // ✨ NEW in v1.4.0: Direct access to Member and Guild
        string memberName = ctx.Member?.User.Username ?? "Unknown";
        string guildName = ctx.Guild?.Name ?? "DM";

        await ctx.RespondAsync($"{style} Hello, {name}! Called by {memberName} in {guildName}");
    }
}

// Build and start your bot
var bot = DiscordBot.NewBuilder()
    .WithToken(File.ReadAllText("token.txt").Trim())
    .WithIntents(DiscordIntents.Guilds)
    .WithDevelopmentMode(true)
    .WithDevelopmentGuild("YOUR_DEV_GUILD_ID")
    .Build();

await bot.StartAsync();
await Task.Delay(Timeout.Infinite);
```

## 🎯 Design Philosophy

SimpleDiscordDotNet is designed with these principles:

1. **Simplicity First** - Extremely easy to use with minimal boilerplate
2. **Zero Dependencies** - No external packages, only BCL
3. **Performance** - Keyed cache lookups, batched member loading, and allocation-aware gateway and REST paths
4. **Modern C#** - Built with C# 14 and .NET 10 features including span-based APIs
5. **AOT Ready** - Compatible with Native AOT, with no runtime reflection
6. **Well Documented** - Guides for each feature and a full [API Reference](API-Reference)

## 🆕 What's New in v1.11.0

A large release with new attribute-based features, plus reliability fixes for entity parsing, DMs, reconnects, rate limits, command parameters, context menus and sharding.

**Before you upgrade:**

- Re-sync your commands. `ulong` parameters are now string options, and context menu commands have changed.
- POST requests are no longer retried on 5xx responses, because Discord may have already processed them.
- In distributed sharding, upgrade all nodes together. Cluster traffic now requires a secret derived from your bot token.

New in this release:

- [Checks](Commands#checks): `[Cooldown]`, `[RequireRole]`, `[RequireBotPermissions]` and `[RequireOwner]`
- [Enum parameters](Commands#enum-parameters), and [returning a reply](Commands#returning-a-reply) from a handler
- [Data in component IDs](Commands#data-in-component-ids), such as `[ButtonHandler("vote:{pollId}:{choice}")]`
- [`ctx.ConfirmAsync`, `ctx.ChooseAsync` and `ctx.PaginateAsync`](Commands#asking-questions-and-showing-pages)
- [Event attributes](Events#event-attributes) such as `[OnMemberJoined]`, and [services in handlers](Configuration#services-in-handlers)
- [`[OnCommandError]`](Commands#error-handling) and a [generated help command](Commands#help-command)
- [Modals defined as classes](Components#modals) with `[Modal]`, field attributes and `[ModalHandler]`
- [`[GuildOnly]`, `[AllowInDMs]` and `[UserInstallable]`](Commands#where-a-command-works) to choose where a command works
- [`[Localized]`](Commands#translating-commands) to translate commands
- [Layout messages](Components#layout-messages) with containers, sections and galleries
- [Polls](Entities#polls), [threads and forum posts](Entities#threads), and message forwarding
- Bulk bans, member search, message search and application emojis
- `DiscordUser`, `DiscordMember`, `DiscordChannel`, `DiscordRole`, attachment, `double` and `float` command parameters
- `ctx.TargetUser`, `ctx.TargetMember` and `ctx.TargetMessage` for context menu commands
- An audit log `reason` on kicks, bans, unbans and timeouts
- `member.KickAsync()` and `member.BanAsync()`
- `bot.RateLimitMonitor`

[Feature Examples](Feature-Examples) shows all of these with a simple example and a more realistic one. See the [full release notes](https://github.com/Simple-DotNet/SimpleDiscordDotNet#v1110) for everything else.

## 🆕 What's New in v1.10.9

### File Attachments on Interaction Responses
```csharp
// Single-file response — auto-defers behind the scenes
[SlashCommand("chart", "Send a chart")]
public async Task ChartAsync(InteractionContext ctx)
{
    await ctx.RespondAsync("Latest chart:",
        fileName: "chart.png", fileData: GenerateChart());
}

// Followup with files (after manual or auto-defer)
await ctx.FollowupAsync(new MessageBuilder()
    .WithContent("Report ready:")
    .AddFile("report.pdf", pdfBytes));

// Edit original with updated file
await ctx.EditOriginalResponseAsync(new MessageBuilder()
    .WithContent("Updated:")
    .AddFile("updated.png", newBytes));
```

### [Ephemeral] Propagation
```csharp
[Ephemeral]
[SlashCommand("admin", "Admin only")]
public async Task AdminAsync(InteractionContext ctx)
{
    // No ephemeral: true needed — follows [Ephemeral]
    await ctx.FollowupAsync("Private response");
    await ctx.FollowupAsync("Public override", ephemeral: false);
}
```

### New Typed Entities
`DiscordWebhook`, `DiscordSticker`, `DiscordInvite`, `DiscordStageInstance`, `DiscordScheduledEvent`, `DiscordAutoModerationRule` — webhook/sticker/invite/stage/scheduled-event/auto-mod API methods now return strongly-typed entities instead of `IEnumerable<object>`.

### AOT Serialization Fixes
Missing `[JsonSerializable]` registrations added: `DiscordMessage[]`, `IEnumerable<DiscordBan>`, `Nullable<int>`, plus all new entity types.

## 🆕 What's New in v1.10.0

### Critical Bug Fixes
This release is a comprehensive hardening pass with fixes across the entire codebase:

- **Rate Limiter Fix** — Route-to-bucket mapping corrected; ratelimiting is now fully functional. Deadlock in `AcquireAsync`/`UpdateFromResponseAsync` eliminated.
- **Gateway Reliability** — `async void` heartbeat replaced with `async Task`; `ReceiveLoop` no longer dies on reconnect contention; heartbeat survives transient exceptions.
- **Memory Safety** — `EntityCache` now has LRU eviction (max 100k users) with stale-entry draining; event handler leaks closed in `Shard`, `DiscordBot`.
- **Thread Safety** — Dozens of race conditions fixed: `_ctsHeartbeat` TOCTOU, `PeerNode.AssignedShards` concurrent reads, `EntityCache` role array writes, `RemoveChannel`/`RemoveMember` atomicity.
- **Autocomplete Fix** — `Focused` field now parsed from gateway; handler key includes subcommand group/subcommand paths; full AOT compatibility.
- **AOT Compatibility** — Zero anonymous types remain in any serialization path. 30+ new `[JsonSerializable]` registrations. `IComponent` polymorphic serialization with `[JsonDerivedType]` for all 8 component types. All `object`/`object[]` payload properties replaced with typed alternatives.
- **Double-Acknowledge Fix** — `InteractionContext` now guards against duplicate `DeferAsync`/`RespondAsync` calls (40060 errors).
- **Dispose Safety** — Re-entrancy guards added to `DiscordBot`, `Shard`, `ShardCoordinator`; fire-and-forget tasks tracked and awaited on shutdown.

See the [full changelog](https://github.com/Simple-DotNet/SimpleDiscordDotNet) for the complete list.

## 🆕 What's New in v1.9.0

### Bot Presence & Status
```csharp
using SimpleDiscordNet.Gateway;

await bot.SetGameAsync("Minecraft");           // "Playing Minecraft"
await bot.SetWatchingAsync("YouTube");         // "Watching YouTube"
await bot.SetListeningAsync("Spotify");        // "Listening to Spotify"
await bot.SetStreamingAsync("Live!", "https://twitch.tv/...");
await bot.SetCompetingAsync("a tournament");
await bot.SetStatusAsync(PresenceStatus.DoNotDisturb);
```

### Context Menu Commands
```csharp
// Right-click user → "User Info"
[UserContextMenu("User Info")]
public async Task UserInfoAsync(InteractionContext ctx) { ... }

// Right-click message → "Report"
[MessageContextMenu("Report")]
public async Task ReportAsync(InteractionContext ctx) { ... }
```

### Autocomplete Handlers
```csharp
[SlashCommand("search", "Search stuff")]
public async Task SearchAsync(InteractionContext ctx,
    [CommandOption("query", "What to find?", Autocomplete = true)]
    string query) { ... }

[Autocomplete("search", "query")]
public IEnumerable<CommandChoice> SearchAutocomplete(InteractionContext ctx)
    => [new() { name = "Result 1", value = "r1" }];
```

### Guild & Moderation
```csharp
await bot.ModifyGuildAsync(guildId, name: "New Name");
await bot.PruneMembersAsync(guildId, days: 7);
await bot.LeaveGuildAsync(guildId);
await bot.ModifyCurrentUserAsync(username: "NewBotName");
```

### Message Replies & Forum Posts
```csharp
await channel.ReplyAsync(messageId, "I agree!");
var msg = new MessageBuilder().WithReply(messageId).WithContent("Replied!");
var post = new MessageBuilder().WithForumPost("New Topic", "tag-id");
```

### Full Management APIs
```csharp
// Webhooks
await bot.CreateWebhookAsync(channelId, "MyHook");
// Emojis
await bot.CreateEmojiAsync(guildId, "cool_emoji", imageBase64);
// Invites
await bot.CreateInviteAsync(channelId, maxAge: 86400, maxUses: 10);
// Followup editing
await ctx.EditOriginalResponseAsync("Updated response!");
```

---

## 🆕 What's New in v1.6.0

### Live Observable Collections for UI Binding
Thread-safe collections with `INotifyCollectionChanged` support for real-time UI data binding:

```csharp
// WPF Example
public class MainViewModel
{
    public MainViewModel()
    {
        // Bind directly to live collections
        Guilds = DiscordContext.LiveGuilds;

        var guildId = 123456789;
        Channels = DiscordContext.GetLiveChannelsForGuild(guildId);
        Members = DiscordContext.GetLiveMembersForGuild(guildId);
    }

    public ObservableConcurrentDictionary<ulong, DiscordGuild> Guilds { get; }
    public ObservableConcurrentList<DiscordChannel> Channels { get; }
    public ObservableConcurrentList<DiscordMember> Members { get; }
}

// Configure UI thread marshaling
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithSynchronizationContext(SynchronizationContext.Current) // ✨ UI thread marshaling
    .Build();
```

**Features:**
- **Thread-safe** - Built on `ConcurrentDictionary` and `ReaderWriterLockSlim`
- **Batch operations** - `BeginBatchUpdate()`, `AddOrUpdateRange()` to prevent UI thrashing on large servers
- **UI thread marshaling** - Optional `SynchronizationContext` for automatic UI thread dispatching
- **Backward compatible** - All existing snapshot APIs preserved

See **[Working with Entities](Entities)** for complete examples (WPF, MAUI, Avalonia).

## 🆕 What's New in v1.5.0

### Advanced Components & Select Menus
Full support for advanced Discord component features:

```csharp
// Default values in select menus
var userSelect = new UserSelect("team",
    defaultValues: new[] { SelectDefaultValue.User(userId) });

// Access resolved entity data
[UserSelectHandler("team")]
public async Task HandleTeam(InteractionContext ctx)
{
    var users = ctx.GetResolvedUsers(); // Full user objects!
    foreach (var user in users)
        Console.WriteLine($"{user.Username}#{user.Discriminator}");
}

// Emoji support in options
var options = new[]
{
    new SelectOption("Red", "red", emojiName: "🔴"),
    new SelectOption("Blue", "blue", emojiName: "🔵")
};
```

### Specialized Component Handler Attributes
Type-safe handler registration:

```csharp
[ButtonHandler("confirm")]          // Buttons only
[UserSelectHandler("users")]        // User selects only
[RoleSelectHandler("roles")]        // Role selects only
[ChannelSelectHandler("channels")]  // Channel selects only
[MentionableSelectHandler("any")]   // Users and roles
```

### File Attachments in MessageBuilder
Send files easily with multiple overloads:

```csharp
var builder = new MessageBuilder()
    .WithContent("Here are the files!")
    .AddFile("report.pdf", pdfBytes)
    .AddFile("data.json", jsonStream);

await ctx.RespondAsync(builder);

// Async stream support
await builder.AddFileAsync("download.zip", httpStream);
```

### Message Collection Methods
Fetch and manage message history:

```csharp
// Get recent messages
var messages = await channel.GetMessagesAsync(50);
foreach (var msg in messages)
    Console.WriteLine(msg.Content);

// Bulk delete
await channel.BulkDeleteMessagesAsync(10);
```

### IEnumerable Returns
All collection methods now return `IEnumerable<T>` for better LINQ support:

```csharp
var channels = await bot.GetGuildChannelsAsync(guildId);
var textChannels = channels.Where(c => c.ChannelType == ChannelType.GuildText);
```

## 🤝 Contributing

Issues and PRs are welcome on GitHub! Keep the code dependency-free and aligned with the existing style.

## 📄 License

SimpleDiscordDotNet is licensed under the **Apache License, Version 2.0**.

---

**Ready to get started?** Head to **[Getting Started](Getting-Started)** to build your first bot!
