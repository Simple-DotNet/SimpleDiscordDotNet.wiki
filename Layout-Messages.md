# Layout Messages

Layout components (Discord calls them Components V2) let you build a message from blocks: text, images, a box with a colored edge, and buttons placed beside text. It is an alternative to an embed. `MessageBuilder` does the setup Discord needs.

## Before you start

- You can already send a message. See [Slash Commands](Slash-Commands) and [Embeds](Embeds).
- A layout message **can't also have embeds or a poll**. The builder throws `InvalidOperationException` if you mix them.
- Buttons in a layout message are handled like any other: [Buttons and Selects](Buttons-and-Selects).

## A simple example

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

public class DeployCommands
{
    [SlashCommand("deployed", "Announce a deployment")]
    public async Task DeployedAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync(new MessageBuilder()
            .WithText("# Deployment finished")
            .WithText("All **12** checks passed."));
    }
}
```

`WithText` adds a block of markdown. Headings (`#`), bold and lists work.

## The pieces

| Builder method | Component | Shows |
|----------------|-----------|-------|
| `WithText` | `TextDisplay` | A block of markdown |
| `WithContainer` | `Container` | A box around other components. Give it a colored edge with `.WithColor(...)` |
| `WithSection` | `Section` | Text with a button or `Thumbnail` beside it |
| `WithGallery` | `MediaGallery` | 1 to 10 images or videos |
| `WithSeparator` | `Separator` | Space, with an optional divider line |
| `WithComponents` | any component | For anything else, such as a `FileComponent` for a file added with `AddFile` |

## A medium example: a status card

```csharp
public class StatusCards
{
    public static MessageBuilder Build()
    {
        Container box = new Container(
                new TextDisplay("## Build passed"),
                new TextDisplay("Branch `main`, 12 checks."),
                new Separator(),
                new Section("View the full report", new Button("Open", "open_report")),
                new Button("Roll back", "rollback", style: 4))
            .WithColor(DiscordColor.Green);

        return new MessageBuilder()
            .WithComponents(box)
            .WithGallery("https://example.com/chart.png");
    }
}
```

A `Container` takes its parts in order. Buttons and selects that you put in it are grouped into rows for you. `Section` has text on one side and a button or a `Thumbnail` on the other:

```csharp
public class SectionExamples
{
    public static MessageBuilder Build()
    {
        return new MessageBuilder()
            .WithSection("Meet the bot", new Thumbnail("https://example.com/avatar.png", description: "The bot's avatar"))
            .WithSeparator(divider: true, largeSpacing: true)
            .WithSection("Ready to deploy?", new Button("Deploy", "deploy", style: 3));
    }
}
```

## Files in a layout message

Add the file to the builder, and point a `FileComponent` at its name:

```csharp
public class ReportCards
{
    public static MessageBuilder Build(byte[] pdf)
    {
        return new MessageBuilder()
            .WithText("Here is the report:")
            .AddFile("report.pdf", pdf)
            .WithComponents(new FileComponent("report.pdf"));
    }
}
```

## Rules and limits

- Plain text from `WithContent` is moved into the layout as a text block at the top.
- Embeds and polls can't be used together with layout components.
- A gallery holds 1 to 10 items. A `Section` holds one to three text blocks.

## Common mistakes

- **Adding an embed.** `WithEmbed` plus `WithText` throws. Pick one style.
- **A select menu next to buttons in a `Container`.** Buttons and selects in a row are grouped together, but a select needs a row to itself. Put each select in its own `new ActionRow(select)`.
- **Putting a button in a `Section` with no ID.** Give it an ID and handle it as usual.

## Next

- [Embeds](Embeds)
- [Buttons and Selects](Buttons-and-Selects)
