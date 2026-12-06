# Text Formatting

Make text bold, italic or a code block, and write mentions, links, lists and timestamps for Discord messages.

## Before you start

- Discord reads a small markup language in message text. `DiscordFormatting` writes it for you, so you don't have to remember `**` or `<@...>`.
- It works on text only. It does not send anything: pass the result to `SendMessageAsync`, `RespondAsync` and so on.
- It is in the `SimpleDiscordNet.Extensions` namespace.
- It does not escape text. If the text comes from a user, remember that a `*` or backtick inside it still changes the formatting.

## A simple example

```csharp
using SimpleDiscordNet.Extensions;

public static class FormatSimple
{
    public static string Make()
    {
        string bold = DiscordFormatting.Bold("Important!");
        string italic = DiscordFormatting.Italic("Emphasis");
        string code = DiscordFormatting.Code("variable");

        return $"{bold} {italic} {code}";
    }
}
```

## A medium example: a report with mentions and a time

```csharp
using SimpleDiscordNet.Extensions;

public static class FormatReport
{
    public static string Make(string userId, string channelId, DateTimeOffset when)
    {
        string title = DiscordFormatting.Bold("Daily report");
        string who = DiscordFormatting.MentionUser(userId);
        string where = DiscordFormatting.MentionChannel(channelId);
        string time = DiscordFormatting.Timestamp(when, TimestampStyle.Relative);

        string steps = DiscordFormatting.NumberedList("Check the logs", "Post the summary", "Close the day");
        string link = DiscordFormatting.Link("Full report", "https://example.com/report");

        return $"{title}\n{who} posted in {where} {time}\n{steps}\n{link}";
    }
}
```

## All the helpers

| Method | Result |
|--------|--------|
| `Bold(text)`, `Italic(text)`, `Underline(text)`, `Strikethrough(text)` | Styled text |
| `Code(text)` | Inline code |
| `CodeBlock(text, language)` | A code block, with optional highlighting such as `"csharp"` |
| `Quote(text)` | A quoted line |
| `Spoiler(text)` | Text hidden until clicked |
| `MentionUser(id)`, `MentionChannel(id)`, `MentionRole(id)` | `<@id>`, `<#id>` and `<@&id>` |
| `Link(text, url)` | A link with a label |
| `Timestamp(time, style)` | A time that shows in each reader's own time zone |
| `BulletList(items...)`, `NumberedList(items...)` | A list with one item per line |

The IDs are strings. `Bold`, `Italic`, `Underline`, `Strikethrough`, `Code`, `Quote`, `Spoiler` and the three mentions also take a `ReadOnlySpan<char>`, so text you already hold as a span does not need to be copied.

### Timestamps

`Timestamp` takes a `DateTimeOffset` (or Unix seconds as a `long`) and a `TimestampStyle`:

| Style | Looks like |
|-------|-----------|
| `ShortTime` | 16:20 |
| `LongTime` | 16:20:30 |
| `ShortDate` | 20/04/2021 |
| `LongDate` | 20 April 2021 |
| `ShortDateTime` (the default) | 20 April 2021 16:20 |
| `LongDateTime` | Tuesday, 20 April 2021 16:20 |
| `Relative` | 2 months ago |

## Common mistakes

- Passing a `ulong` to `MentionUser`. It takes a string: use `userId.ToString()`.
- Expecting a mention in text sent through a [message queue](Message-Queues) to ping. Queues do not ping by default.
- Skipping a check on the ID. The helpers do not check what you give them, so `MentionUser("abc")` gives `<@abc>`.

## Next steps

- [Embeds](Embeds) for richer messages
- [Examples](Examples) for complete small bots
