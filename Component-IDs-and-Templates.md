# Component IDs and Templates

Every button, select menu and form has an ID. The ID is how the bot finds the right handler, and it can also carry a little data, like which poll a button belongs to. This page shows the three ways to match an ID: exactly, by prefix, and by template.

## Before you start

- You know how to send a button and handle it. See [Buttons and Selects](Buttons-and-Selects).
- An ID is 1 to 100 characters. IDs that start with `sdn~` are reserved for the library's own buttons ([Interactive Questions](Interactive-Questions)); using one in a handler is error SDN030.

## Exact match: the simple case

```csharp
using SimpleDiscordNet.Commands;

public class PingButtons
{
    [ButtonHandler("ping_again")]
    public async Task PingAgainAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Pong again!");
    }
}
```

A button whose ID is exactly `ping_again` goes to this handler.

## Templates: data in the ID

Put a name in `{braces}` where the data goes. Each name is filled into the handler parameter with the same name.

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

public class PollCommands
{
    [SlashCommand("poll", "Start a poll")]
    public async Task PollAsync(InteractionContext ctx)
    {
        ulong pollId = 4821;
        await ctx.RespondAsync(new MessageBuilder()
            .WithContent("Do you like pizza?")
            .WithButton("Yes", $"vote:{pollId}:yes", style: 3)
            .WithButton("No", $"vote:{pollId}:no", style: 4));
    }

    // Handles vote:4821:yes, vote:4821:no, and any other poll
    [ButtonHandler("vote:{pollId}:{choice}")]
    public async Task VoteAsync(InteractionContext ctx, ulong pollId, string choice)
    {
        await ctx.FollowupAsync($"You voted {choice} on poll {pollId}.", ephemeral: true);
    }
}
```

What happens: the button with the ID `vote:4821:yes` matches the template, `pollId` becomes `4821` and `choice` becomes `yes`, and the handler runs.

A part can bind to a parameter of type `string`, `int`, `long`, `ulong`, `bool` or an `enum`. A part that can't be read as that type (like `abc` for an `int`) makes the handler throw, which goes to [Command Errors](Command-Errors).

## A medium example: an enum and several templates

```csharp
public enum Verdict
{
    Approve,
    Reject
}

public class ReviewButtons
{
    public static MessageBuilder Card(int requestId)
    {
        return new MessageBuilder()
            .WithContent($"Request #{requestId}")
            .WithButton("Approve", $"review:{requestId}:Approve", style: 3)
            .WithButton("Reject", $"review:{requestId}:Reject", style: 4);
    }

    [ButtonHandler("review:{requestId}:{action}")]
    [RequireRole("Moderator")]
    public async Task ReviewAsync(InteractionContext ctx, int requestId, Verdict action)
    {
        await ctx.UpdateMessageAsync($"Request #{requestId}: {action} by {ctx.Username}", components: []);
    }

    [ButtonHandler("review:{requestId}:note")]
    public async Task NoteAsync(InteractionContext ctx, int requestId)
    {
        // Same message, a more specific template. It wins when the ID is review:5:note
        await ctx.FollowupAsync($"Add a note to #{requestId}.", ephemeral: true);
    }
}
```

An enum part matches the member's name. If you prefer, read a part yourself with `ctx.GetIdValue("requestId")`, which returns `string?`.

## Prefix match

`prefix: true` matches every ID that starts with the text. The handler reads the whole ID from `ctx.CustomId`.

```csharp
public class PageButtons
{
    [ButtonHandler("page_", prefix: true)]
    public async Task PageAsync(InteractionContext ctx)
    {
        string id = ctx.CustomId ?? "";               // for example "page_3"
        int page = int.Parse(id["page_".Length..]);
        await ctx.UpdateMessageAsync($"Showing page {page}");
    }
}
```

A template is usually cleaner than a prefix, because the bot reads the parts for you.

## Which handler wins

When more than one handler could take an ID:

1. A handler for the exact ID wins over everything.
2. Otherwise the match with the most fixed text wins (`review:{requestId}:note` beats `review:{requestId}:{action}`).

Two handlers for the same ID and the same kind of component is error SDN031, because one would never run.

## Rules the compiler checks

- A template needs fixed text between parts: `{a}:{b}` is fine, `{a}{b}` is error SDN010, because the bot couldn't tell where one ends.
- A parameter must match a part of the ID and be one of the allowed types, or it is error SDN010. For an ID with no `{braces}`, extra parameters are error SDN021.
- An empty ID, an ID over 100 characters of fixed text, or one that starts with `sdn~` is error SDN030.
- The compiler can't see the data you put into an ID when you send the button, so keep the whole ID within 100 characters yourself.

See [Generator Errors](Generator-Errors) for each.

## Common mistakes

- **Secrets in the ID.** Anyone who can read the message's components can read the ID. Use it for small values like an ID or a choice, and check the value like any user input.
- **Going over 100 characters.** Keep the data short: an ID and a word.
- **Using `:` in the data.** The separators are yours. If a part can contain your separator, pick one it can't.

## Next

- [Buttons and Selects](Buttons-and-Selects)
- [Modals](Modals): forms use an ID too, set by the form class
