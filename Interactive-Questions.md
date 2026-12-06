# Interactive Questions

Sometimes a command needs to ask the user something and wait: "Delete this channel? Yes or No". Doing that with buttons normally means two handlers and some way to remember the question. `ConfirmAsync`, `ChooseAsync` and `PaginateAsync` do it in one place, inside your command.

## Before you start

- A [slash command](Slash-Commands) or any other handler with an `InteractionContext`.
- Nothing else. The buttons, their IDs and the waiting are handled for you.

## A simple example: yes or no

```csharp
using SimpleDiscordNet.Commands;

public class CleanupCommands
{
    [SlashCommand("reset", "Reset your settings")]
    public async Task ResetAsync(InteractionContext ctx)
    {
        if (!await ctx.ConfirmAsync("Reset all your settings?"))
        {
            await ctx.RespondAsync("Cancelled.");
            return;
        }

        await ctx.RespondAsync("Settings reset.");
    }
}
```

`ConfirmAsync` shows the question with **Yes** and **No** buttons and waits. It returns `true` for Yes. It returns `false` for No, or if nobody answers within a minute. When the answer comes, the question message is replaced with the question and the choice, and the buttons are gone.

Your code simply continues after the `await`, so what follows is the "yes" path.

## Choosing from a list

`ChooseAsync` shows a button per option and returns the one picked, or `null` if time runs out.

```csharp
public class OrderCommands
{
    [SlashCommand("pizza", "Order a pizza")]
    public async Task PizzaAsync(InteractionContext ctx)
    {
        string? size = await ctx.ChooseAsync("Which size?", ["Small", "Medium", "Large"]);
        if (size is null)
        {
            await ctx.RespondAsync("No answer, no pizza.");
            return;
        }

        await ctx.RespondAsync($"One {size} pizza coming up.");
    }
}
```

You can give 1 to 25 options, each 1 to 80 characters (they become button labels). The first button is blue and the rest are grey.

## Showing pages

`PaginateAsync` shows pages of text or embeds with previous and next buttons.

```csharp
public class RulesCommands
{
    [SlashCommand("rules", "Read the rules")]
    public async Task RulesAsync(InteractionContext ctx)
    {
        await ctx.PaginateAsync(["Rule 1: Be kind", "Rule 2: Stay on topic", "Rule 3: Have fun"]);
    }

    [SlashCommand("tour", "A tour in cards")]
    public async Task TourAsync(InteractionContext ctx)
    {
        var pages = new[]
        {
            new EmbedBuilder().WithTitle("Welcome").WithDescription("Start here."),
            new EmbedBuilder().WithTitle("Channels").WithDescription("Pick a channel."),
        };
        await ctx.PaginateAsync(pages);
    }
}
```

`PaginateAsync` accepts a list of strings or a list of `EmbedBuilder`s. With one page it just shows it. It returns when the buttons time out, so call it **last** in your handler.

## A medium example: options and timeouts

Every method takes a `timeout` and a cancellation token. The labels of `ConfirmAsync` can be changed:

```csharp
public class AskCommands
{
    [Ephemeral]
    [SlashCommand("leave", "Leave the team")]
    public async Task LeaveAsync(InteractionContext ctx)
    {
        bool sure = await ctx.ConfirmAsync(
            "Really leave the team? You can't rejoin for a week.",
            timeout: TimeSpan.FromSeconds(30),
            yes: "Leave",
            no: "Stay");

        await ctx.RespondAsync(sure ? "You left the team." : "You are still on the team.");
    }
}
```

## How it works, and what to know

- **Only the person who ran the command can click.** Anyone else gets a private message "Only the person who started this can use these buttons", and the question keeps waiting for the real person. Strangers' clicks never extend the timeout.
- **Timeouts.** Questions wait 1 minute and pages stay active 3 minutes after the asker's last click. Pass `timeout` to change this. It must be more than zero and at most about 49 days.
- **On a timeout** the buttons are taken off the message. `ConfirmAsync` returns `false` and `ChooseAsync` returns `null`.
- **A restart ends every question.** A click on a button of a question the bot no longer waits for, because the time ran out or the bot restarted, gets a private "This has expired."
- **The labels of `ConfirmAsync` must differ**, or it throws.
- **They work with auto-defer.** If the handler was deferred, the question replaces the "thinking..." message. After the question, `RespondAsync` sends a new message. See [Auto-Defer and Responses](Auto-Defer-and-Responses). With `[Ephemeral]` the question is private.
- The buttons use IDs that begin with `sdn~`, so don't use IDs like that for your own buttons.

## Common mistakes

- **Doing something after `PaginateAsync`.** It only returns when the pages time out. Put it last.
- **Passing an empty list** or more than 25 options: it throws `ArgumentException`.
- **Expecting anyone to be able to click.** Only the asker can. For a vote anyone can join, build your own buttons with [Component IDs and Templates](Component-IDs-and-Templates).

## Next

- [Buttons and Selects](Buttons-and-Selects)
- [Modals](Modals): when you need typed answers
