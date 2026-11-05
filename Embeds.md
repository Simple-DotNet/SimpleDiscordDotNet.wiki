# Embeds

Create rich, visually appealing embed messages with SimpleDiscordNet.

## Quick Start

Use `EmbedBuilder` to create embeds:

```csharp
var embed = new EmbedBuilder()
    .WithTitle("Hello, World!")
    .WithDescription("This is an embed message")
    .WithColor(DiscordColor.Blue);

await channel.SendMessageAsync("", embed);
```

## EmbedBuilder

### Title and Description

```csharp
var embed = new EmbedBuilder()
    .WithTitle("Bot Status")
    .WithDescription("The bot is online and ready!");
```

### Colors

Use predefined colors or create custom ones:

```csharp
// Predefined colors
.WithColor(DiscordColor.Blue)
.WithColor(DiscordColor.Red)
.WithColor(DiscordColor.Green)
.WithColor(DiscordColor.Gold)

// Custom RGB color
.WithColor(new DiscordColor(255, 100, 50))

// Custom hex color
.WithColor(DiscordColor.FromHex("#FF6432"))
```

### Fields

Add multiple fields to organize information:

```csharp
var embed = new EmbedBuilder()
    .WithTitle("Server Info")
    .AddField("Members", "1,234", inline: true)
    .AddField("Channels", "42", inline: true)
    .AddField("Owner", "John#1234", inline: true);
```

**Inline fields** appear side-by-side (up to 3 per row).

### Timestamps

Add timestamps to embeds:

```csharp
var embed = new EmbedBuilder()
    .WithTitle("Event Log")
    .WithDescription("User joined the server")
    .WithTimestamp(DateTimeOffset.Now);
```

### Footer

Add footer text and icon:

```csharp
var embed = new EmbedBuilder()
    .WithFooter("Bot v1.0", "https://example.com/icon.png");
```

### Images and Thumbnails

```csharp
var embed = new EmbedBuilder()
    .WithTitle("Image Example")
    .WithImage("https://example.com/image.png")
    .WithThumbnail("https://example.com/thumb.png");
```

### Author

Add author information:

```csharp
var embed = new EmbedBuilder()
    .WithAuthor("John Doe", "https://example.com/avatar.png", "https://example.com");
```

### URL

Make the title clickable:

```csharp
var embed = new EmbedBuilder()
    .WithTitle("Visit our website")
    .WithUrl("https://example.com");
```

## Complete Example

```csharp
var embed = new EmbedBuilder()
    .WithTitle("Server Statistics")
    .WithDescription("Here are the current server statistics")
    .WithColor(DiscordColor.Blue)
    .WithThumbnail(guild.GetIconUrl() ?? string.Empty)
    .AddField("Total Members", guild.Member_Count?.ToString() ?? "Unknown", inline: true)
    .AddField("Channels", guild.Channels.Count.ToString(), inline: true)
    .AddField("Roles", guild.Roles?.Length.ToString() ?? "0", inline: true)
    .AddField("Owner", $"<@{guild.Owner_Id}>", inline: true)
    .WithFooter($"Server ID: {guild.Id}")
    .WithTimestamp(DateTimeOffset.Now);

await channel.SendMessageAsync("", embed);
```

## Embed Limits

Discord enforces the following limits:

- **Title**: 256 characters
- **Description**: 4096 characters
- **Fields**: 25 fields maximum
- **Field name**: 256 characters
- **Field value**: 1024 characters
- **Footer**: 2048 characters
- **Author name**: 256 characters
- **Total characters**: 6000 characters across all fields

## Colors Reference

SimpleDiscordNet provides these predefined colors:

```csharp
DiscordColor.Default    // #000000
DiscordColor.Blue       // #3498db
DiscordColor.Green      // #2ecc71
DiscordColor.Red        // #e74c3c
DiscordColor.Gold       // #f1c40f
DiscordColor.Orange     // #e67e22
DiscordColor.Purple     // #9b59b6
DiscordColor.Magenta    // #e91e63
DiscordColor.DarkBlue   // #206694
DiscordColor.DarkGreen  // #1f8b4c
DiscordColor.DarkRed    // #992d22
DiscordColor.DarkGold   // #c27c0e
DiscordColor.LightGray  // #95a5a6
DiscordColor.DarkGray   // #607d8b
```

## Using Embeds in Commands

```csharp
public class StatusCommands
{
    [SlashCommand("status", "Check bot status")]
    public async Task StatusAsync(InteractionContext context)
    {
        var embed = new EmbedBuilder()
            .WithTitle("Bot Status")
            .WithDescription("All systems operational")
            .WithColor(DiscordColor.Green)
            .AddField("Guilds", DiscordContext.Guilds.Count.ToString(), inline: true)
            .WithTimestamp(DateTimeOffset.Now);

        await context.RespondAsync(embed: embed);
    }
}
```

## Multiple Embeds

Send up to 10 embeds in one message:

```csharp
var embed1 = new EmbedBuilder().WithTitle("First Embed");
var embed2 = new EmbedBuilder().WithTitle("Second Embed");

await channel.SendMessageAsync(new MessageBuilder().WithEmbeds(embed1, embed2));
```

## Embed with Text

Combine regular text with embeds:

```csharp
await channel.SendMessageAsync("Check out this information:", embed);
```

## User Profile Example

```csharp
public class ProfileCommands
{
    [SlashCommand("userinfo", "Get user information")]
    public async Task UserInfoAsync(InteractionContext context, DiscordMember member)
    {
        DiscordUser user = member.User;

        var embed = new EmbedBuilder()
            .WithTitle($"{member.DisplayName}'s Profile")
            .WithThumbnail(user.GetAvatarUrl() ?? user.GetDefaultAvatarUrl())
            .WithColor(DiscordColor.Blue)
            .AddField("Username", user.Username, inline: true)
            .AddField("ID", user.Id.ToString(), inline: true)
            .AddField("Joined Server", member.Joined_At ?? "Unknown", inline: true)
            .AddField("Roles", member.Roles.Length.ToString(), inline: true)
            .WithFooter($"Requested by {context.Username}")
            .WithTimestamp(DateTimeOffset.Now);

        await context.RespondAsync(embed: embed);
    }
}
```

## Error Messages

Use red embeds for errors:

```csharp
var errorEmbed = new EmbedBuilder()
    .WithTitle("❌ Error")
    .WithDescription("You don't have permission to use this command.")
    .WithColor(DiscordColor.Red);

await context.RespondAsync(embed: errorEmbed);
```

To show an error only to the user, put `[Ephemeral]` on the command. See [Commands](Commands).

## Success Messages

Use green embeds for success:

```csharp
var successEmbed = new EmbedBuilder()
    .WithTitle("✅ Success")
    .WithDescription($"Successfully banned {user.Username}")
    .WithColor(DiscordColor.Green);

await context.RespondAsync(embed: successEmbed);
```

## Best Practices

1. **Use colors meaningfully** - Red for errors, green for success, blue for info
2. **Keep descriptions concise** - Use fields for structured data
3. **Add timestamps** - Help users understand when information was generated
4. **Use inline fields** - For compact, side-by-side information
5. **Include footers** - Add context or attribution
6. **Add thumbnails** - Make embeds more visually appealing
7. **Respect limits** - Stay within Discord's character limits
8. **Use emojis sparingly** - Enhance readability without cluttering

## Next Steps

- [Commands](Commands) - Use embeds in slash commands
- [Events](Events) - Send embeds in response to events
- [API Reference](API-Reference) - Full API documentation
