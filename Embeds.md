# Embeds

Make rich messages with a title, colour, fields, images and a footer.

## Before you start

- An embed is built with `EmbedBuilder` and sent with a message: `channel.SendMessageAsync`, `ctx.RespondAsync` or `MessageBuilder`.
- Embeds need no intent. The bot needs permission to send messages in the channel.
- The library does not check Discord's size limits for you. See "Limits" below.

## A simple example

```csharp
using SimpleDiscordNet;

public sealed class HelloCommands
{
    [SlashCommand("hello", "Say hello with an embed")]
    public async Task HelloAsync(InteractionContext ctx)
    {
        EmbedBuilder embed = new EmbedBuilder()
            .WithTitle("Hello, world!")
            .WithDescription("This is an embed message.")
            .WithColor(DiscordColor.Blue);

        await ctx.RespondAsync(embed: embed);
    }
}
```

Every `With...` and `AddField` method returns the builder, so you can chain them.

## A medium example: a server info card

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Entities;

public static class ServerCard
{
    public static EmbedBuilder Create(DiscordGuild guild) => new EmbedBuilder()
        .WithTitle(guild.Name ?? "Server")
        .WithDescription("Here are the current server statistics.")
        .WithColor(DiscordColor.Blurple)
        .WithThumbnail(guild.GetIconUrl() ?? "https://example.com/default.png")
        .AddField("Members", guild.Member_Count?.ToString() ?? "Unknown", inline: true)
        .AddField("Channels", guild.Channels.Count.ToString(), inline: true)
        .AddField("Owner", $"<@{guild.Owner_Id}>", inline: true)
        .WithFooter($"Server ID: {guild.Id}")
        .WithTimestamp(DateTimeOffset.UtcNow);
}
```

Send it with `await channel.SendMessageAsync("", ServerCard.Create(guild));` or, in a command, `await ctx.RespondAsync(embed: ServerCard.Create(guild));`.

## What you can set

| Method | What it does |
|--------|--------------|
| `WithTitle(text)`, `WithUrl(url)` | The bold title, and the address it links to |
| `WithDescription(text)` | The main text. Markdown works |
| `WithColor(color)` | The bar on the left (see Colours) |
| `AddField(name, value, inline)` | A titled block. Inline fields sit side by side, up to 3 in a row. `AddFields(...)` adds several at once |
| `WithFooter(text, iconUrl)` | Small text at the bottom |
| `WithAuthor(name, url, iconUrl)` | A line above the title. The order is name, link, icon |
| `WithThumbnail(url)` | A small picture at the top right |
| `WithImage(url)` | A large picture below the text |
| `WithTimestamp(time)` | A time shown next to the footer |

Each has a `Clear...` method (`ClearFields`, `ClearFooter`, `ClearAuthor`, `ClearThumbnail`, `ClearImage`, `ClearTimestamp`) so you can reuse a builder.

```csharp
EmbedBuilder embed = new EmbedBuilder()
    .WithAuthor("Release bot", url: "https://example.com", iconUrl: "https://example.com/icon.png")
    .WithTitle("Version 2.0")
    .WithUrl("https://example.com/releases")
    .WithImage("https://example.com/banner.png")
    .WithFooter("Posted by the release bot", "https://example.com/icon.png");
```

## Colours

Pass any named colour, or make your own:

```csharp
EmbedBuilder embed = new EmbedBuilder().WithTitle("Colours");

embed.WithColor(DiscordColor.Green);                 // a name
embed.WithColor(DiscordColor.FromRgb(255, 100, 50)); // red, green, blue (0 to 255 each)
embed.WithColor(DiscordColor.FromHex("#FF6432"));    // "#RRGGBB", "RRGGBB", "0xRRGGBB" or "#RGB"
embed.WithColor(0xFF6432);                           // a number also converts
```

`FromRgb` throws `ArgumentOutOfRangeException` for a value outside 0 to 255, and `FromHex` throws `FormatException` for a string that is not 3 or 6 hex digits. `DiscordColor.TryFromHex(text, out color)` returns `false` instead of throwing.

Common names (there are many more, such as the web colours Coral and Crimson):

| Name | Colour | Name | Colour |
|------|--------|------|--------|
| `Blue` | #3498DB | `Green` | #2ECC71 |
| `Red` | #E74C3C | `Yellow` | #F1C40F |
| `Orange` | #E67E22 | `Purple` | #9B59B6 |
| `Teal` | #1ABC9C | `Grey` | #95A5A6 |
| `Blurple` | #5865F2 | `DiscordGreen` | #57F287 |
| `DiscordRed` | #ED4245 | `DiscordYellow` | #FEE75C |
| `Fuchsia` | #EB459E | `White`, `Black` | #FFFFFF, #000000 |

Note that names such as `Gold`, `DarkBlue` and `Magenta` are the web colours (#FFD700, #00008B, #FF00FF), not the Discord palette.

## Ready-made embeds: `EmbedPresets`

For the common cases, `EmbedPresets` gives you a finished builder that you can still change:

```csharp
await ctx.RespondAsync(embed: EmbedPresets.Success("The user was banned.", title: "Done"));
await ctx.RespondAsync(embed: EmbedPresets.Error("You can't do that here."));
```

| Preset | Look |
|--------|------|
| `Success(message, title?)` | Green |
| `Error(message, title?)` | Red |
| `Warning(message, title?)` | Yellow |
| `Info(message, title?)` | Blue |
| `Loading(message)` | Blurple, with an hourglass |
| `Help(title, description)` | Purple, with a timestamp |
| `UserProfile(username, avatarUrl?)` | Teal, with the avatar as thumbnail |
| `ServerInfo(serverName, iconUrl?)` | Green, with the icon as thumbnail |
| `Announcement(title, description)` | Fuchsia, with a timestamp |
| `List(title, items)` | Blurple |
| `Quote(text, author)` | Grey, the text in quotes and the author in the footer |

A title given to `Success`, `Error`, `Warning` and `Info` gets an icon in front of it.

## Several embeds in one message

```csharp
EmbedBuilder first = new EmbedBuilder().WithTitle("First");
EmbedBuilder second = new EmbedBuilder().WithTitle("Second");

await channel.SendMessageAsync(new MessageBuilder().WithContent("Two embeds:").WithEmbeds(first, second));
```

A message holds at most 10 embeds (`DiscordLimits.EmbedsPerMessage`).

## Limits

Discord rejects embeds over its limits, and this library does not check them first. These are Discord's limits: title 256 characters, description 4096, 25 fields, field name 256, field value 1024, footer text 2048, author name 256, and **6000 characters in all** across one message's embeds. `DiscordLimits.EmbedCharacters` and `DiscordLimits.EmbedsPerMessage` hold the last two. Cut long text yourself before you add it.

```csharp
public static class EmbedText
{
    public static string Cut(string text, int max) => text.Length <= max ? text : text[..(max - 1)] + "…";
}

// embed.WithDescription(EmbedText.Cut(longText, 4096));
```

## Common mistakes

- Giving `WithAuthor` the avatar as its second argument. The second is the link; the icon is the third.
- Passing an empty string to `WithThumbnail` or `WithImage` when you have no picture. Skip the call instead.
- Writing a field value longer than 1024 characters.
- Using `new DiscordColor(255, 100, 50)`. The constructor takes one number; use `FromRgb`.

## Next steps

- [Commands](Commands) to use embeds in slash commands
- [Components](Components) for buttons and menus under an embed
- [Events](Events) to send embeds when something happens
