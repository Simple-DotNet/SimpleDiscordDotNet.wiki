# Channels

Read a channel, send messages to it, change it, and work with threads and forum posts.

Part of [Entities](Entities).

## Before you start

- A `DiscordChannel` comes from an event (`e.Channel`), from `guild.Channels`, from `DiscordContext.GetChannel(id)` or from `await bot.GetChannelAsync(id)`. See [Entity Cache and Preload](Entity-Cache-and-Preload) for which of these reads Discord and which reads memory.
- The bot needs the matching permission in the channel (Send Messages, Manage Channels and so on). A call Discord refuses throws `HttpRequestException`.
- Channel permission overwrites have their own page: [Channel Permission Overwrites](Channel-Permission-Overwrites).

## Properties

Each `DiscordChannel` has (the names keep Discord's spelling, such as `Parent_Id`):
- `Id` - Channel ID
- `Name` - Channel name
- `Type` - Channel type (text, voice, category, etc.)
- `ChannelType` - Typed enum for channel type
- `Guild` - The guild this channel belongs to (null for DMs)
- `Parent_Id` - Category ID (if in a category)
- `Guild_Id` - The server's ID, also set when `Guild` is not available
- `Permission_Overwrites` - The channel's role and member overwrites ([Channel Permission Overwrites](Channel-Permission-Overwrites))
- `Rate_Limit_Per_User` - Slow mode, in seconds
- `IsThread`, `IsForum`, `IsObfuscated` - Quick checks used further down

## Channel Types

```csharp
// Check channel type
if (channel.IsTextChannel)
    Console.WriteLine("This is a text channel");

if (channel.IsVoiceChannel)
    Console.WriteLine("This is a voice channel");

if (channel.IsCategory)
    Console.WriteLine("This is a category");

// Or use the enum
if (channel.ChannelType == ChannelType.GuildText)
    Console.WriteLine("Text channel");
```

## Sending Messages

```csharp
// Send a simple text message
var message = await channel.SendMessageAsync("Hello, world!");

// Send with an embed
var embed = new EmbedBuilder()
    .WithTitle("Important Announcement")
    .WithDescription("This is the content")
    .WithColor(0xFF0000);

await channel.SendMessageAsync("Check this out!", embed);

// Send with a MessageBuilder (for components)
var builder = new MessageBuilder()
    .WithContent("Click a button!")
    .WithComponents(new Button("Click me", "button_id"));

await channel.SendMessageAsync(builder);
```

## Changing a Channel

```csharp
// Set channel name
await channel.SetNameAsync("new-channel-name");

// Set channel topic
await channel.SetTopicAsync("Welcome to our channel!");

// Set NSFW flag
await channel.SetNsfwAsync(true);

// Set slowmode (5 seconds between messages)
await channel.SetSlowmodeAsync(5);

// Move channel to a different category
await channel.MoveAsync(parentId: categoryId.ToString());

// Change channel position
await channel.MoveAsync(position: 5);

// Voice channel settings
await voiceChannel.SetBitrateAsync(96000); // 96 kbps
await voiceChannel.SetUserLimitAsync(10); // Max 10 users
```
## Deleting a Channel

```csharp
await channel.DeleteAsync();
```

## Threads

```csharp
// A public thread, or a private one with isPrivate: true
var thread = await channel.CreateThreadAsync("Planning");

// A thread attached to a message
var discussion = await message.CreateThreadAsync("Discussion");

// Find existing threads
var active = await guild.GetActiveThreadsAsync();
var archived = await channel.GetArchivedThreadsAsync();
```

A thread is a `DiscordChannel`, so `SendMessageAsync` works on it. Check `IsThread`, and read `Thread_Metadata` for details such as `Archived` and `Locked`.

## Forum Posts

```csharp
var post = new MessageBuilder()
    .WithContent("Version 2 is out!")
    .WithAppliedTags(forum.Available_Tags![0].Id.ToString());

// The returned message's ChannelId is the new post's thread
var first = await forum.CreateForumPostAsync("Patch notes", post);
```

`IsForum` is true for forum and media channels, and `Available_Tags` lists their tags. `WithForumPost` on a `MessageBuilder` does the same job through `SendMessageAsync`.

## Hidden Channels

Discord hides the details of channels the bot can't view. They still appear in the cache, with a placeholder name.

```csharp
foreach (var channel in guild.Channels)
{
    if (channel.IsObfuscated)
        continue; // Only the ID, type, position and parent are reliable
}
```

If the bot gains access, a `ChannelUpdated` event delivers the full channel.

## Common mistakes

- Reading `channel.Guild` for a DM channel. It is `null` there; use `channel.Guild_Id` to check.
- Calling a moderation method on a channel the bot can't see. Discord hides the details of those channels (see Hidden Channels above); check `channel.IsObfuscated` first.
- Creating a thread in a channel that doesn't allow threads. Discord refuses the call.

## Next steps

- [Channel Permission Overwrites](Channel-Permission-Overwrites)
- [Guilds, Members, Roles and Users](Entity-Guilds-Members-Roles)
- [Messages](Entity-Messages)
