# Auto-Defer and Responses

Discord wants a first answer to every command within 3 seconds. SimpleDiscordNet gives that answer for you ("the bot is thinking...") before your handler runs, so your handler has plenty of time. This is called **auto-defer**, and it is on purpose. This page explains what it does, how to choose whether replies are private, and every way to send a reply.

## Before you start

- A [slash command](Slash-Commands), button, select menu or modal handler. They all work the same way.
- Nothing else. Auto-defer needs no setup.

## What auto-defer does

Before your handler runs (and after any [checks](Command-Checks-and-Cooldowns) pass), the bot tells Discord "I'm working on it":

| Handler | What the bot sends first |
|---------|--------------------------|
| Slash command, menu command | A "thinking..." reply |
| Button or select menu | A deferred update of the message the user clicked |
| Submitted modal | A deferred update if the modal was opened from a message's button or menu, otherwise a "thinking..." reply |

Your first answer then takes the place of the "thinking..." message, and later answers are new messages. You have up to 15 minutes in total, which is Discord's limit for an interaction.

## A simple example

```csharp
using SimpleDiscordNet.Commands;

public class QuickCommands
{
    [SlashCommand("slow", "Takes a while")]
    public async Task SlowAsync(InteractionContext ctx)
    {
        await Task.Delay(TimeSpan.FromSeconds(5));   // fine: already deferred
        await ctx.RespondAsync("Done thinking!");    // replaces "thinking..."
    }
}
```

## Private replies: `[Ephemeral]`

An ephemeral message is only visible to the person who ran the command. Put `[Ephemeral]` on a method or class and the "thinking..." reply is private, and so is everything you send.

```csharp
public class SecretCommands
{
    [Ephemeral]
    [SlashCommand("secret", "Only you can see the answer")]
    public async Task SecretAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("This is private.");       // the first answer: private
        await ctx.FollowupAsync("This one is private too.");
        await ctx.FollowupAsync("But this one is public.", ephemeral: false);
    }
}
```

The rules, in plain words:

- The visibility of the **first answer** is set by the "thinking..." reply, because Discord turns that message into your answer and a message can't change from public to private. So for a first answer to be private, use `[Ephemeral]`. As a convenience, if the handler is public and you pass `ephemeral: true` for the first answer, the library deletes the "thinking..." message and sends a private message instead.
- With `[Ephemeral]`, `FollowupAsync` is private unless you pass `ephemeral: false`.
- After a private defer, `RespondAsync` is always private, whatever you pass for `ephemeral`. Use `FollowupAsync(..., ephemeral: false)` for a later public message.
- In a `[NoDefer]` handler there is no "thinking..." message, so `ephemeral: true` on the first `RespondAsync` simply makes that reply private.
- On a button or select menu, `[Ephemeral]` means a private new message instead of updating the clicked message.

## Taking control: `[NoDefer]`

Some things must be the very first response. The main one is opening a modal (a pop-up form). Put `[NoDefer]` on the handler and the bot won't defer; you choose.

```csharp
[Modal("Feedback")]
public sealed class FeedbackForm
{
    [ModalText("Your feedback", Paragraph = true)]
    public string Feedback { get; set; } = "";
}

public class FormCommands
{
    [NoDefer]   // needed: a modal must be the first response
    [SlashCommand("feedback", "Send feedback")]
    public async Task FeedbackAsync(InteractionContext ctx)
    {
        await ctx.OpenModalAsync<FeedbackForm>();
    }

    [NoDefer]
    [SlashCommand("instant", "Answer immediately")]
    public async Task InstantAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Instant!");    // this is the first and only response
    }

    [NoDefer]
    [SlashCommand("long", "Defer by yourself")]
    public async Task LongAsync(InteractionContext ctx)
    {
        await ctx.DeferAsync(ephemeral: true);  // you choose when, and how
        await Task.Delay(TimeSpan.FromSeconds(10));
        await ctx.FollowupAsync("All done.");
    }
}
```

`[NoDefer]` can also go on a class, and then every handler in it doesn't defer. If you must answer within 3 seconds yourself, do it quickly: the first answer to a `[NoDefer]` handler is your job. Forms are on [Modals](Modals).

For a button or select menu with `[NoDefer]`, call `ctx.DeferUpdateAsync()` to say "got it" without changing the message, or `ctx.UpdateMessageAsync(...)` to change it.

## All the ways to answer

| Method | What it does |
|--------|--------------|
| `RespondAsync("text")` | The first answer, or a new message after that. Takes an `EmbedBuilder`, a `MessageBuilder`, `ephemeral`, and a file |
| `FollowupAsync("text")` | A new message. Private if the handler is `[Ephemeral]` unless you say `ephemeral: false` |
| `EditOriginalResponseAsync("text")` | Changes the first answer |
| `DeleteOriginalResponseAsync()` | Deletes the first answer |
| `EditFollowupAsync(id, "text")` | Changes a followup, by its message ID |
| `DeleteFollowupAsync(id)` | Deletes a followup |
| `UpdateMessageAsync("text")` or `UpdateAsync` | In a button or select handler, changes the message that holds the component |
| `DeferAsync()` / `DeferUpdateAsync()` | Says "working on it" (only needed with `[NoDefer]`) |
| `ReplyAsync`, `ReplyEphemeralAsync`, `ReplyWithEmbedAsync` | Shorter names for `RespondAsync` |

A second `RespondAsync` before anything was deferred sends nothing: once the interaction has its answer, every other message must be a `FollowupAsync`. With auto-defer you rarely meet this, because after the "thinking..." reply `RespondAsync` already sends followups.

## A medium example: embeds, edits and updates

```csharp
public class StatusCommands
{
    [SlashCommand("status", "Show a status card")]
    public async Task StatusAsync(InteractionContext ctx)
    {
        var embed = new EmbedBuilder()
            .WithTitle("Status")
            .WithDescription("Checking...")
            .WithColor(DiscordColor.Blurple);

        await ctx.RespondAsync(embed: embed);     // replaces "thinking..."

        await Task.Delay(TimeSpan.FromSeconds(2));
        await ctx.EditOriginalResponseAsync(embed: embed.WithDescription("All systems go."));

        await ctx.FollowupAsync("Anything else?", ephemeral: true);
    }

    [ButtonHandler("refresh")]
    public async Task RefreshAsync(InteractionContext ctx)
    {
        // The click was deferred as an update, so this edits the message with the button
        await ctx.UpdateMessageAsync("Refreshed at " + DateTimeOffset.UtcNow.ToString("T"));
    }
}
```

Buttons and where to send them are on [Buttons and Selects](Buttons-and-Selects).

## Sending files

Pass a file name and bytes to `RespondAsync`, or add files to a `MessageBuilder`:

```csharp
public class FileCommands
{
    [SlashCommand("chart", "Send a chart")]
    public async Task ChartAsync(InteractionContext ctx)
    {
        byte[] png = new byte[] { 0x89, 0x50, 0x4E, 0x47 };
        await ctx.RespondAsync("Here is the chart:", fileName: "chart.png", fileData: png);
    }

    [SlashCommand("export", "Send two files")]
    public async Task ExportAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync(new MessageBuilder()
            .WithContent("Your export:")
            .AddFile("data.json", Encoding.UTF8.GetBytes("{}"))
            .AddFile("notes.txt", Encoding.UTF8.GetBytes("hello")));
    }
}
```

When a reply has files, the library defers for you if nothing has been answered yet, because Discord only takes files in a later message. `UpdateMessageAsync` and `EditOriginalResponseAsync` accept files too.

## Common mistakes

- **Opening a modal without `[NoDefer]`.** The handler already answered, so `OpenModalAsync` throws. Add `[NoDefer]`.
- **Expecting a public message from an `[Ephemeral]` handler's first answer.** The first answer takes the "thinking..." message's visibility. Remove `[Ephemeral]`, or send the public part with a second `FollowupAsync(..., ephemeral: false)`.
- **Sending nothing.** A handler that never answers leaves "thinking..." on screen until it expires. Always answer, or return a value (see [Slash Commands](Slash-Commands#return-the-answer-instead)).
- **Putting `[NoDefer]` on a handler that is slow.** Without the defer you only have 3 seconds.

## Next

- [Modals](Modals)
- [Buttons and Selects](Buttons-and-Selects)
- [Command Errors](Command-Errors)
