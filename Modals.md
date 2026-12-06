# Modals

A modal is a pop-up form. The user fills in a few fields and presses Submit. In SimpleDiscordNet you describe the form as a small class, open it with one line, and receive it filled in as a parameter.

## Before you start

- A command, button or select menu that will open the form. The form can only be a first response, so that handler needs `[NoDefer]`. See [Auto-Defer and Responses](Auto-Defer-and-Responses).
- The form class and the handler that receives it must be in the **same project** (assembly). A form from another project is error SDN037.

## A simple example

```csharp
using SimpleDiscordNet.Commands;

[Modal("Feedback")]
public sealed class FeedbackForm
{
    [ModalText("Your feedback", Paragraph = true)]
    public string Feedback { get; set; } = "";
}

public sealed class FeedbackCommands
{
    [NoDefer]
    [SlashCommand("feedback", "Send us feedback")]
    public async Task OpenAsync(InteractionContext ctx)
    {
        await ctx.OpenModalAsync<FeedbackForm>();
    }

    [ModalHandler]
    public async Task OnFeedbackAsync(InteractionContext ctx, FeedbackForm form)
    {
        await ctx.RespondAsync($"Thanks for your feedback: {form.Feedback}");
    }
}
```

What happens: `/feedback` opens a pop-up with one big text box titled "Feedback". When the user submits, the bot calls `OnFeedbackAsync` with `form.Feedback` already filled in. There is no ID to match: the handler is found by its form type.

## Fields

Every property with a field attribute becomes a field. A modal holds **1 to 5** fields.

```csharp
using SimpleDiscordNet.Entities;

[Modal("Report a bug")]
public sealed class BugReport
{
    [ModalText("Title", MaxLength = 80, Placeholder = "What went wrong?")]
    public string Title { get; set; } = "";

    [ModalText("Details", Paragraph = true, Description = "Steps to reproduce help a lot")]
    public string? Details { get; set; }

    [ModalSelect("Severity", "Low:low", "Medium:medium", "High:high")]
    public string Severity { get; set; } = "";

    [ModalFile("Screenshots", FileTypes = ["image"])]
    public Attachment[] Screenshots { get; set; } = [];

    [ModalCheckbox("Keep me updated")]
    public bool Subscribe { get; set; }
}

public sealed class BugCommands
{
    [NoDefer]
    [SlashCommand("bug", "Report a bug")]
    public async Task BugAsync(InteractionContext ctx)
    {
        await ctx.OpenModalAsync<BugReport>();
    }

    [Ephemeral]
    [ModalHandler]
    public async Task OnBugReportAsync(InteractionContext ctx, BugReport report)
    {
        await ctx.RespondAsync($"Logged \"{report.Title}\" as {report.Severity}. Files: {report.Screenshots.Length}.");
    }
}
```

| Attribute | Property type | Shows |
|-----------|---------------|-------|
| `[ModalText]` | `string` | A text box. `Paragraph = true` is multi-line; `MinLength`, `MaxLength`, `Placeholder`, `Required` |
| `[ModalSelect]` | `string`, or `string[]` for several | A dropdown. Options are `"Label"` or `"Label:value"` |
| `[ModalRadio]` | `string` | A list where one option is picked |
| `[ModalCheckboxes]` | `string[]` | A list of checkboxes |
| `[ModalCheckbox]` | `bool` | One yes/no checkbox |
| `[ModalUserSelect]` | `ulong`, or `ulong[]` | A user picker (`MaxValues` for an array) |
| `[ModalRoleSelect]` | `ulong`, or `ulong[]` | A role picker |
| `[ModalChannelSelect]` | `ulong`, or `ulong[]` | A channel picker |
| `[ModalFile]` | `Attachment`, or `Attachment[]` | A file upload (`MaxFiles` up to 10, `FileTypes` such as `"image"` or `".pdf"`) |

Things to know about fields:

- A field is **required** unless its property is nullable, such as `string?`. For a text box you can also set `Required = false`.
- Option text is `"Label"` or `"Label:value"`. Your property receives the value.
- Every field attribute accepts `Description`, shown under the label. A label is up to 45 characters and a description up to 100.
- A form's title is up to 45 characters, and a dropdown holds up to 25 options. Going over is error SDN024, and so is an `Id` over 100 characters.
- Pickers give you IDs as `ulong`, not entities.

## Receiving the form

The handler takes the form as a parameter after the `InteractionContext`. Like any handler it is [auto-deferred](Auto-Defer-and-Responses):

- A form opened from a **slash or menu command** gets a "thinking..." reply that your first `RespondAsync` or `FollowupAsync` replaces.
- A form opened from a **button or select menu** is deferred like that button, so `ctx.UpdateMessageAsync(...)` edits the message that held the button, and `RespondAsync` sends a new message.
- `[Ephemeral]` makes the reply private. `[NoDefer]` leaves the first answer to you.

Checks work on the handler too. For instance `[RequireRole("Moderator")]` limits who can submit.

## A medium example: open from a button and pre-fill

Pass an instance to `OpenModalAsync` to fill in text boxes and checkboxes:

```csharp
[Modal("Edit profile")]
public sealed class ProfileForm
{
    [ModalText("Display name", MaxLength = 32)]
    public string Name { get; set; } = "";

    [ModalText("About you", Paragraph = true)]
    public string? About { get; set; }
}

public sealed class ProfileButtons
{
    [NoDefer]   // required: the modal must be the first response
    [ButtonHandler("edit_profile")]
    public async Task EditAsync(InteractionContext ctx)
    {
        await ctx.OpenModalAsync(new ProfileForm { Name = ctx.Username, About = "Hello!" });
    }

    [ModalHandler]
    public async Task SavedAsync(InteractionContext ctx, ProfileForm form)
    {
        // The modal came from a button, so this edits the message with the button
        await ctx.UpdateMessageAsync($"Profile saved: {form.Name}", components: []);
    }
}
```

## What makes a form valid

The generator checks the form while you build:

- The form class is `public` or `internal`, not generic, abstract or static, and has a public or internal parameterless constructor (SDN008, SDN036).
- Each field property has a setter the generated code can reach (`public`, `internal` or `init`), and a getter too for text boxes and checkboxes (SDN006).
- Each property's type suits its attribute, as in the table (SDN006). `Attachment` must be the library's own type.
- A `required` property that isn't a field is not allowed, unless the constructor has `[SetsRequiredMembers]` (SDN036).
- 1 to 5 fields (SDN007).
- A `[ModalHandler]` method has a parameter whose type is a `[Modal]` class of the same assembly (SDN005, SDN037).

The form's ID defaults to its class name. Set `[Modal("Title", Id = "my_form")]` to choose it. IDs can't start with `sdn~`.

## Building a modal by hand

If the fields aren't known until the bot runs, build the modal yourself. Handle it with `[ComponentHandler]` using the same ID, and read values with `ctx.GetModalValue`, `GetModalValues`, `GetModalBool`, `GetModalId`, `GetModalIds` or `GetModalFiles`.

```csharp
public sealed class RenameCommands
{
    [NoDefer]
    [SlashCommand("rename", "Rename something")]
    public async Task RenameAsync(InteractionContext ctx)
    {
        await ctx.OpenModalAsync("rename_form", "Rename", default,
            new Label("New name", new TextInput("name", maxLength: 32)));
    }

    [ComponentHandler("rename_form")]
    public async Task RenamedAsync(InteractionContext ctx)
    {
        string? name = ctx.GetModalValue("name");
        await ctx.RespondAsync($"New name: {name}");
    }
}
```

## Common mistakes

- **No `[NoDefer]` on the handler that opens the modal.** The handler has already answered, so `OpenModalAsync` throws `InvalidOperationException`. Add `[NoDefer]`.
- **The form in another project.** A form class from a library you reference doesn't work (SDN037). Put the form next to its handler.
- **More than 5 fields.** Discord allows 5. Split it into two steps, for example a second form opened from a button after the first.
- **A property with the wrong type**, like `int` on a `[ModalText]`. Take a `string` and parse it.

## Next

- [Buttons and Selects](Buttons-and-Selects): to open the form from a button
- [Generator Errors](Generator-Errors)
