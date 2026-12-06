# Components

Components are the interactive parts of a message: buttons, dropdown menus and pop-up forms. You send them with a message, and write a method with an attribute that runs when someone uses one. This page is the map; each topic has its own short page.

## A first example

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;

public class WelcomeCommands
{
    [SlashCommand("welcome", "Show a welcome button")]
    public async Task WelcomeAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync(new MessageBuilder()
            .WithContent("Welcome!")
            .WithButton("Say hi", "say_hi"));
    }

    [ButtonHandler("say_hi")]
    public async Task SayHiAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Hi there!", ephemeral: true);
    }
}
```

The button and its handler are joined by the ID `say_hi`. Like commands, clicks are [deferred automatically](Auto-Defer-and-Responses), and the source generator finds the handler while you build.

## Pick a topic

| I want to... | Read |
|--------------|------|
| Add buttons or dropdown menus, and handle clicks | [Buttons and Selects](Buttons-and-Selects) |
| Carry data in a button's ID, or match many IDs with one handler | [Component IDs and Templates](Component-IDs-and-Templates) |
| Show a pop-up form and get the answers as a class | [Modals](Modals) |
| Ask "are you sure?", a choice, or show pages | [Interactive Questions](Interactive-Questions) |
| Arrange text, images, a colored box and buttons | [Layout Messages](Layout-Messages) |
| Send files with a message | [Auto-Defer and Responses](Auto-Defer-and-Responses#sending-files) |
| Limit who can click | [Command Checks and Cooldowns](Command-Checks-and-Cooldowns) |
| Add components to commands you create in code | [Runtime Commands](Runtime-Commands) |
| Understand a build error `SDN0xx` | [Generator Errors](Generator-Errors) |

## Things that apply to all components

- **An ID joins a component to its handler.** It is 1 to 100 characters, and IDs starting with `sdn~` are reserved for the library.
- **Handlers are checked while you build.** Two handlers for the same ID, or an ID that is too long, stop the build. See [Generator Errors](Generator-Errors).
- **Checks work on handlers.** `[RequireRole]`, `[Cooldown]` and the others apply to the person who clicks.
- **`[Ephemeral]` and `[NoDefer]` work on handlers.** To open a form from a click, the handler needs `[NoDefer]`.

## Where things moved

This page used to hold everything. If you followed an old link:

| Old section | Now |
|-------------|-----|
| Buttons, button styles | [Buttons and Selects](Buttons-and-Selects) |
| String, user, role, channel and mentionable selects, default values, emoji | [Buttons and Selects](Buttons-and-Selects) |
| Component handlers, specialized handlers, prefix matching | [Buttons and Selects](Buttons-and-Selects) and [Component IDs and Templates](Component-IDs-and-Templates) |
| Resolved entity data | [Buttons and Selects](Buttons-and-Selects#resolved-data) |
| File attachments | [Auto-Defer and Responses](Auto-Defer-and-Responses#sending-files) |
| Modals | [Modals](Modals) |
| Layout messages | [Layout Messages](Layout-Messages) |
| Best practices, state in custom IDs | [Component IDs and Templates](Component-IDs-and-Templates) |
