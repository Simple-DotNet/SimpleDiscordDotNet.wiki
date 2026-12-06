# Command Errors

When code in a command, button, select or modal handler throws an exception, the bot doesn't crash. This page shows what the user sees, and how to take over with `[OnCommandError]`.

## Before you start

- A command or component handler. See [Slash Commands](Slash-Commands).
- Nothing else. The default behavior needs no setup.

## What happens by default

Without any setup, when a handler throws:

1. The error is written to the bot's log, with the exception.
2. The user gets a private message: "An error occurred while executing the command." (for buttons, selects and modals: "An error occurred while handling this interaction."). They never see the exception text.
3. The bot keeps running.

Failed [checks](Command-Checks-and-Cooldowns) are not errors. They answer with their own private message and your handler doesn't run.

## Taking over: `[OnCommandError]`

To answer errors yourself, in one place, add `[OnCommandError]` to a method that takes an `InteractionContext` and the `Exception`:

```csharp
using SimpleDiscordNet.Commands;

public class ErrorHandling
{
    [OnCommandError]
    public async Task OnErrorAsync(InteractionContext ctx, Exception ex)
    {
        await ctx.RespondAsync("Sorry, something went wrong. We've been told about it.", ephemeral: true);
    }
}
```

This one method now handles the errors of every command, button, select and modal in your project. Use it **once per project**. A second one is error SDN012, as is a method with other parameters.

## A medium example: log and tell the user what you can

```csharp
public class SmartErrors
{
    [OnCommandError]
    public async Task OnErrorAsync(InteractionContext ctx, Exception ex)
    {
        Console.WriteLine($"[{ctx.Type}] user {ctx.UserId} in {ctx.GuildId}: {ex}");

        string message = ex switch
        {
            TimeoutException => "That took too long. Please try again.",
            UnauthorizedAccessException => "I'm not allowed to do that here.",
            ArgumentException => "Something about your input didn't work.",
            _ => "Sorry, something went wrong."
        };

        await ctx.FollowupAsync(message, ephemeral: true);
    }
}
```

What to know:

- By default, handlers are [auto-deferred](Auto-Defer-and-Responses), so `RespondAsync` and `FollowupAsync` both work in an error handler: the first one replaces "thinking...".
- In a `[NoDefer]` handler that had already answered before it threw, `ctx.RespondAsync` sends nothing, because the interaction already has its answer. Use `ctx.FollowupAsync`.
- If your error handler throws too, the default message is sent instead.
- Errors from autocomplete aren't sent here. They are logged, and the user just sees no suggestions.

## Catching errors yourself

For an error you expect, catch it in the handler and answer in your own way. `[OnCommandError]` is for what you didn't expect.

```csharp
public class LookupCommands
{
    [Ephemeral]
    [SlashCommand("lookup", "Look something up")]
    public async Task LookupAsync(InteractionContext ctx, string name)
    {
        try
        {
            await Task.Delay(10);
            if (name == "missing") throw new KeyNotFoundException();
            await ctx.RespondAsync($"Found {name}.");
        }
        catch (KeyNotFoundException)
        {
            await ctx.RespondAsync($"I couldn't find {name}.");
        }
    }
}
```

## Plugins

Which handler's errors an `[OnCommandError]` method sees depends on where it is:

- One in your own project (the entry assembly), or in a project you trust with `builder.TrustAssembly(...)`, handles the errors of **all** handlers.
- One in another assembly, such as a plugin loaded later, handles only the errors of handlers from that same assembly.
- All bots in the process share these methods. Check `ctx.ApplicationId` or `ctx.GuildId` if your bots need different answers.
- `bot.RemoveCommands(assembly)` removes an assembly's error handler.

## Common mistakes

- **Two `[OnCommandError]` methods.** Only one per project (SDN012).
- **Swallowing errors silently.** Log them; otherwise you won't know what broke.
- **Showing `ex.Message` to users.** It may reveal paths, names or secrets.
- **Putting a check attribute on the error method.** Nothing checks anyone there; it's error SDN035.

## Next

- [Command Checks and Cooldowns](Command-Checks-and-Cooldowns)
- [Owner Events](Owner-Events): your own hooks for things like shard connections
