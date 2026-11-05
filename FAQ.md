# Frequently Asked Questions

Common questions and answers about SimpleDiscordNet.

## General Questions

### What is SimpleDiscordNet?

SimpleDiscordNet is a modern, lightweight .NET library for building Discord bots. It focuses on simplicity, performance, and ease of use while providing all the essential features for bot development.

### What makes SimpleDiscordNet different?

- **Lightweight**: Minimal dependencies and memory-optimized performance
- **Source Generators**: Compile-time code generation for zero reflection overhead
- **Modern .NET**: Built for .NET 10 with Span<T>, Memory<T>, and native AOT support
- **Simple API**: Intuitive, easy-to-learn interface
- **Type-safe**: Strong typing throughout the library

### What .NET versions are supported?

SimpleDiscordNet requires .NET 10.0 or later for optimal performance with modern span-based APIs.

### Is SimpleDiscordNet production-ready?

Yes! SimpleDiscordNet is stable and suitable for production use. The library follows semantic versioning.

## Getting Started

### How do I get a bot token?

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application"
3. Go to the "Bot" section
4. Click "Add Bot"
5. Copy the token under "TOKEN"

**Important**: Never share your bot token publicly!

### What intents do I need?

It depends on your bot's functionality:

- **Basic bot**: `DiscordIntents.Guilds`
- **Read messages**: Add `DiscordIntents.GuildMessages`
- **Read message content**: Add `DiscordIntents.MessageContent` (privileged)
- **Track members**: Add `DiscordIntents.GuildMembers` (privileged)

Privileged intents must be enabled in the Discord Developer Portal.

### My bot isn't responding to commands

Check these common issues:

1. Did you call `await bot.StartAsync()`?
2. Did you sync commands with `await bot.SyncSlashCommandsAsync(...)` or `await bot.SyncGlobalCommandsAsync()`?
3. Does your project reference the package normally, so the source generator runs?
4. Are you using the correct guild ID for guild commands?
5. Does the bot have the `applications.commands` scope?

### Commands take an hour to appear

This happens when using **global commands**. Use guild commands during development:

```csharp
await bot.SyncSlashCommandsAsync(new[] { "YOUR_GUILD_ID" });
```

Guild commands update instantly!

## Commands

### How do I create a slash command?

```csharp
public class MyCommands
{
    [SlashCommand("hello", "Says hello")]
    public async Task HelloAsync(InteractionContext context)
    {
        await context.RespondAsync("Hello!");
    }
}
```

The source generator finds it automatically. Then send your commands to Discord:

```csharp
await bot.SyncSlashCommandsAsync(new[] { "YOUR_GUILD_ID" });
```

### How do I add command parameters?

Add parameters to your method. They become command options:

```csharp
[SlashCommand("say", "Say something to someone")]
public async Task SayAsync(InteractionContext context, string message, DiscordUser user)
{
    await context.RespondAsync($"{user.Username}: {message}");
}
```

Supported types are `string`, `int`, `long`, `ulong`, `bool`, `double`, `float`, `DiscordUser`, `DiscordMember`, `DiscordChannel`, `DiscordRole` and `Attachment`.

### Can I have optional parameters?

Yes! Use default values:

```csharp
[SlashCommand("echo", "Repeat a message")]
public async Task EchoAsync(InteractionContext context, string message, string suffix = "!")
{
    await context.RespondAsync(message + suffix);
}
```

### How do I create command groups?

Use `[SlashCommandGroup]`:

```csharp
[SlashCommandGroup("admin", "Admin commands")]
public class AdminCommands
{
    [SlashCommand("ban", "Ban a user")]
    public async Task BanAsync(InteractionContext context, DiscordUser user) { }

    [SlashCommand("kick", "Kick a user")]
    public async Task KickAsync(InteractionContext context, DiscordUser user) { }
}
```

### How do I create subcommand groups? (🆕 v1.8.3)

Use `[SlashCommandSubGroup]` alongside `[SlashCommandGroup]` on the same class:

```csharp
[SlashCommandGroup("config", "Configuration commands")]
[SlashCommandSubGroup("user", "User settings")]
public class UserConfigCommands
{
    [SlashCommand("set", "Set a user setting")]
    public async Task SetAsync(InteractionContext context, DiscordUser user, string key, string value) { }
}
```

This creates `/config user set`.

### My command takes longer than 3 seconds

**As of v1.6.0, all commands automatically defer!** You don't need to do anything - long-running commands just work.

If you need to disable auto-defer (e.g., for modals or instant responses), use `[NoDefer]`:

```csharp
[SlashCommand("ping", "Quick response")]
[NoDefer]  // Disable auto-defer for instant response
public async Task ExecuteAsync(InteractionContext context)
{
    await context.RespondAsync("Pong!");
}
```

## Events

### How do I handle messages?

Subscribe to the `MessageCreated` event:

```csharp
DiscordEvents.MessageCreated += (sender, e) =>
{
    if (e.Author.IsBot) return;
    Console.WriteLine($"{e.Author.Username}: {e.Content}");
};
```

**Note**: Requires `MessageContent` intent for content access.

### I can't see message content

Enable the `MessageContent` privileged intent:

1. In Discord Developer Portal, enable "Message Content Intent"
2. In your code, add the intent:

```csharp
var options = new DiscordBotOptions
{
    Intents = DiscordIntents.Guilds
        | DiscordIntents.GuildMessages
        | DiscordIntents.MessageContent
};
```

### How do I detect when a user joins?

Subscribe to `MemberJoined`:

```csharp
DiscordEvents.MemberJoined += (sender, e) =>
{
    Console.WriteLine($"{e.User.Username} joined!");
};
```

**Note**: Requires `GuildMembers` privileged intent.

### Can I have multiple event handlers?

Yes! Subscribe multiple handlers to the same event:

```csharp
void LogMessage(object? sender, MessageCreateEvent e) => Console.WriteLine(e.Content);
void CheckSpam(object? sender, MessageCreateEvent e) { /* ... */ }

DiscordEvents.MessageCreated += LogMessage;
DiscordEvents.MessageCreated += CheckSpam;
```

## Embeds

### How do I create an embed?

Use `EmbedBuilder`:

```csharp
var embed = new EmbedBuilder()
    .WithTitle("Title")
    .WithDescription("Description")
    .WithColor(DiscordColor.Blue);

await channel.SendMessageAsync("", embed);
```

### How many fields can an embed have?

Maximum 25 fields per embed.

### Can I send multiple embeds?

Yes, up to 10 embeds per message:

```csharp
await channel.SendMessageAsync(embeds: new[] { embed1, embed2, embed3 });
```

### What are embed character limits?

- Title: 256 characters
- Description: 4096 characters
- Field name: 256 characters
- Field value: 1024 characters
- Footer: 2048 characters
- Total: 6000 characters

## Permissions

### How do I check user permissions?

```csharp
if (context.Member?.HasPermission(PermissionFlags.Administrator) == true)
{
    // User is admin
}
```

### How do I check bot permissions?

Find the bot's member, then check its roles. A member's own `Permissions` value is only filled in for the person using an interaction.

```csharp
var botMember = await bot.GetMemberAsync(guildId, bot.BotUser!.Id.ToString());
bool canBan = context.Guild!.Roles!
    .Where(role => botMember!.HasRole(role.Id))
    .Any(role => role.HasPermission(PermissionFlags.BanMembers));
```

### How do I give my bot permissions?

When creating the invite link, select the permissions your bot needs. Or use this URL format:

```
https://discord.com/api/oauth2/authorize?client_id=YOUR_BOT_ID&permissions=PERMISSION_INTEGER&scope=bot%20applications.commands
```

## Performance

### Is SimpleDiscordNet optimized for performance?

Yes. JSON is parsed and written directly as UTF-8, cache lookups by ID are dictionary lookups, and rate limits are tracked per bucket. See [Performance](Performance-Optimizations) for what the library does and what you can do to help.

### Does SimpleDiscordNet use caching?

Yes. Guilds, channels, roles, members and users are cached from gateway events. `DiscordContext` reads from that cache.

### How does source generation improve performance?

Commands and components are discovered at compile time, so startup needs no reflection.

### Can I use SimpleDiscordNet with AOT?

Yes. Commands and components use source-generated handlers and JSON uses source-generated metadata. CI publishes and runs a Native AOT smoke test.

The exception is the `object` payloads on auto moderation and scheduled event methods. See [Native AOT](Performance-Optimizations#native-aot).

### Are there span-based API overloads?

Yes, for the formatting methods such as `Bold`, `Italic`, `Code`, `MentionUser`, `MentionChannel` and `MentionRole`:

```csharp
ReadOnlySpan<char> userId = "123456789012345678";
string mention = DiscordFormatting.MentionUser(userId);
```

## Troubleshooting

### The bot connects but doesn't respond

1. Check you have the `applications.commands` scope
2. Verify commands are synced with `SyncSlashCommandsAsync()` or `SyncGlobalCommandsAsync()`
3. Check the bot has permission to respond in the channel
4. Look for errors in console output

### "Unknown Interaction" error

This error typically means Discord didn't receive a response within 3 seconds. **As of v1.6.0, all commands automatically defer**, so this should rarely happen.

If you're still seeing this error:
1. Check that you're not using `[NoDefer]` unnecessarily
2. Ensure your handler doesn't throw exceptions (check logs)
3. Verify network connectivity to Discord's API

### Bot disconnects frequently

Check your internet connection and firewall settings. Discord's gateway requires a stable connection.

### Rate limit errors

You're making too many API requests. Implement rate limiting or caching to reduce requests.

### Missing Access error

The bot lacks permissions. Check:
1. Bot has required permissions in the guild
2. Channel-specific permission overrides
3. Role hierarchy (bot role is high enough)

## Best Practices

### Should I use global or guild commands?

- **Development**: Guild commands (instant updates)
- **Production**: Global commands (work in all guilds)

### How do I store my bot token securely?

Use environment variables or a configuration file (excluded from version control):

```csharp
// Store your bot token in token.txt (excluded from version control)
var token = File.ReadAllText("token.txt").Trim();
```

Never commit tokens to Git!

### How do I handle errors?

Catch the errors you expect and tell the user what happened. Keep details such as exception messages in your logs:

```csharp
[Ephemeral]
[SlashCommand("kick", "Kick a member")]
public async Task KickAsync(InteractionContext context, DiscordMember member)
{
    try
    {
        await member.KickAsync();
        await context.RespondAsync("Done.");
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex);
        await context.RespondAsync("I couldn't kick that member.");
    }
}
```

Commands are deferred automatically, and Discord takes the visibility of the first reply from the defer. Use `[Ephemeral]` on the command, because an `ephemeral: true` argument on that first reply has no effect.

### Should I respond ephemerally?

Use ephemeral responses for:
- Error messages
- Permission denials
- User-specific information
- Commands that don't need to be public

## Getting Help

### Where can I get help?

- Check the [documentation](Home)
- Review [examples](Getting-Started)
- Search existing GitHub issues
- Create a new GitHub issue

### How do I report a bug?

Create an issue on GitHub with:
1. Description of the problem
2. Steps to reproduce
3. Expected vs actual behavior
4. Code samples
5. Library version

### Can I contribute?

Yes! Contributions are welcome. Check the repository for contribution guidelines.

## Sharding

### When should I use sharding?

- **< 2,500 guilds**: No sharding needed (SingleProcess mode)
- **2,500-10,000 guilds**: Use SingleProcess with sharding (manual)
- **10,000+ guilds**: Use Distributed mode (coordinator + workers)

Discord **requires** sharding at 2,500 guilds.

### How do I enable sharding?

**One shard per process**:
```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .WithSharding(shardId: 0, totalShards: 4)
    .Build();
```

**Distributed mode (experimental)**:
```csharp
// Coordinator
var coordinator = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithDistributedCoordinator("http://+:8080/")
    .Build();

// Worker
var worker = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(intents)
    .WithDistributedWorker("http://coordinator:8080/", "http://worker-1:8081/", "worker-1")
    .Build();
```

See [Sharding](Sharding) for complete guide.

### How do I access shard information in commands?

```csharp
[SlashCommand("info", "Get shard info")]
public async Task InfoAsync(InteractionContext ctx)
{
    var shardId = ctx.ShardId;
    await ctx.RespondAsync($"Shard {shardId}");
}
```

### Can I query data across all shards?

No. Each process caches only its own shards' guilds. Use REST calls such as `bot.GetGuildAsync(guildId)` for data on other shards.

## Next Steps

- [Getting Started](Getting-Started) - Build your first bot
- [Commands](Commands) - Create slash commands
- [Sharding](Sharding) - Scale horizontally with sharding
- [Events](Events) - Handle Discord events
- [API Reference](API-Reference) - Full API documentation
