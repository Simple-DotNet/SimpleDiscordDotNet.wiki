# Guilds, Members, Roles and Users

Read a server (guild), its members and roles, and the users behind them.

Part of [Entities](Entities).

## Before you start

- Discord calls a server a "guild". The two words mean the same thing in this library.
- Members need the `GuildMembers` intent (privileged: also turn it on in the Developer Portal). Without it Discord sends no member events, so `GetMemberAsync` reads the member from Discord on every call. See [Entity Cache and Preload](Entity-Cache-and-Preload).
- In [raw mode](Raw-Mode) the library keeps no cache, so cache lookups find nothing, and entities such as roles have a `null` `Guild`.

## Guilds (servers)

### Properties

Each `DiscordGuild` has:
- `Id` - Guild ID
- `Name` - Guild name
- `Icon` - Icon hash
- `Owner_Id` - Owner user ID
- `Roles` - Array of roles
- `Members` - Live collection of cached members
- `Channels` - Live collection of cached channels

### Creating Channels

```csharp
// Create a text channel
var textChannel = await guild.CreateChannelAsync(
    "general",
    ChannelType.GuildText
);

// Create a channel in a category
var category = guild.Channels.FirstOrDefault(c => c.IsCategory);
var channelInCategory = await guild.CreateChannelAsync(
    "chat",
    ChannelType.GuildText,
    parent: category
);

// Create a voice channel
var voiceChannel = await guild.CreateChannelAsync(
    "Voice Chat",
    ChannelType.GuildVoice
);

// Create a category
var newCategory = await guild.CreateCategoryAsync("General Channels");
```

### Accessing Guild Data

```csharp
// Get all members
foreach (var member in guild.Members)
{
    Console.WriteLine($"{member.User.Username} joined at {member.Joined_At}");
}

// Get all channels
foreach (var channel in guild.Channels)
{
    if (channel.IsTextChannel)
        Console.WriteLine($"Text channel: {channel.Name}");
}

// Check guild features
if (guild.IsCommunity)
    Console.WriteLine("This is a community guild");

if (guild.IsVerified)
    Console.WriteLine("This guild is verified");
```

## Members

### Properties

Each `DiscordMember` has:
- `User` - The underlying Discord user
- `Guild` - The guild this member belongs to
- `Nick` - Nickname (null if no nickname set)
- `Roles` - Array of role IDs
- `Joined_At` - When they joined
- `Avatar` - Guild-specific avatar hash

### Managing Roles

```csharp
// Add a role
await member.AddRoleAsync(roleId);

// Remove a role
await member.RemoveRoleAsync(roleId);

// Check if member has a role
bool hasRole = member.HasRole(roleId);
```

### Getting Member Information

```csharp
// Get effective avatar URL (guild avatar or user avatar)
string avatarUrl = member.GetEffectiveAvatarUrl();

// Get guild-specific avatar
string? guildAvatar = member.GetGuildAvatarUrl();

// Access user properties
Console.WriteLine($"Username: {member.User.Username}");
Console.WriteLine($"User ID: {member.User.Id}");
```

### Finding Members

```csharp
// Members whose username or nickname starts with "sam"
var members = await guild.SearchMembersAsync("sam");
```
## Roles

### Properties

Each `DiscordRole` has:
- `Id` - Role ID
- `Name` - Role name
- `Guild` - The guild this role belongs to (`null` in raw mode)
- `Color` - Role color (integer RGB)
- `Position` - Role position in hierarchy
- `Permissions` - Permission bitfield

### Working with Roles

```csharp
// Get role from guild
var role = guild.Roles?.FirstOrDefault(r => r.Name == "Moderator");

if (role != null)
{
    Console.WriteLine($"Role: {role.Name}");
    Console.WriteLine($"Color: {role.Color}");
    Console.WriteLine($"Position: {role.Position}");
}

// Assign role to member
await member.AddRoleAsync(role.Id);
```

## Users

### Properties

Each `DiscordUser` has:
- `Id` - User ID
- `Username` - Username
- `Guilds` - Array of all guilds the bot shares with this user
- `IsBot` - Whether this is a bot account
- `IsCurrentBot` - Whether this is the currently running bot

### Sending Direct Messages

```csharp
// Send a DM to a user
var message = await user.SendDMAsync("Hello from the bot!");

// Send a DM with an embed
var embed = new EmbedBuilder()
    .WithTitle("Welcome!")
    .WithDescription("Thanks for using our bot");

await user.SendDMAsync("Welcome!", embed);
```

### Checking User Context

```csharp
// Check if user is a bot
if (user.IsBot)
    return; // Ignore bot messages

// Check if user is the current bot
if (user.IsCurrentBot)
    return; // Ignore self

// Get all mutual guilds
foreach (var guild in user.Guilds)
{
    Console.WriteLine($"Shared guild: {guild.Name}");
}
```

## Common mistakes

- Using `member.Roles?.Contains(roleId)`: `Roles` is an array of IDs that is never null, and `member.HasRole(roleId)` says it more clearly.
- Awaiting a cached lookup twice. `GetGuildAsync`, `GetMemberAsync`, `GetUserAsync` and the other cached reads return a `ValueTask`: await each result once. To pass one to `Task.WhenAll`, call `.AsTask()` first.
- Expecting a cached user to be current. A cached `DiscordUser` changes only when the bot sees a message or member event for it; pass `useCache: false` to read the current one.

## Next steps

- [Entity Cache and Preload](Entity-Cache-and-Preload)
- [Moderation](Moderation) for what you can do to members
- [Messages](Entity-Messages) and [Channels](Entity-Channels)
