# Buttons and Selects

Buttons and select menus (dropdowns) are components: things you attach to a message that people can click. You send them with a message and handle the click with an attribute.

## Before you start

- A bot that can send a message, usually from a [slash command](Slash-Commands).
- Every component needs an ID (called a **custom ID**) so the bot knows which one was clicked. It can be up to 100 characters. IDs starting with `sdn~` are reserved for the library's own buttons.
- Clicks are [auto-deferred](Auto-Defer-and-Responses) like commands, so your handler can take its time.

## A simple button

Send a button with a message, and write a handler with the same ID.

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

public class WelcomeCommands
{
    [SlashCommand("welcome", "Show a welcome button")]
    public async Task WelcomeAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync(new MessageBuilder()
            .WithContent("Welcome! Click to continue.")
            .WithButton("Continue", "welcome_continue"));
    }

    [ButtonHandler("welcome_continue")]
    public async Task ContinueAsync(InteractionContext ctx)
    {
        await ctx.UpdateMessageAsync("Thanks for clicking!");
    }
}
```

`UpdateMessageAsync` changes the message the user clicked. To send a new message instead, use `RespondAsync` or `FollowupAsync`. More on that on [Auto-Defer and Responses](Auto-Defer-and-Responses).

## Button styles

```csharp
public class StyleExamples
{
    public static MessageBuilder Build()
    {
        return new MessageBuilder()
            .WithContent("Pick one")
            .WithButtons(
                ButtonBuilder.Primary("Approve", "approve"),
                ButtonBuilder.Secondary("Later", "later"),
                ButtonBuilder.Success("Yes", "yes"),
                ButtonBuilder.Danger("Delete", "delete", disabled: true),
                ButtonBuilder.Link("Docs", "https://github.com/Simple-DotNet/SimpleDiscordDotNet/wiki"));
    }
}
```

The same with the `Button` class: `new Button("Approve", "approve", style: 1)`. Styles: `1` Primary (blue), `2` Secondary (grey), `3` Success (green), `4` Danger (red), `5` Link. A link button takes a URL instead of an ID, opens the address when clicked, and sends your bot nothing. A disabled button can't be clicked.

Buttons you add in a row, one after another, are grouped into one row of up to 5.

## A simple select menu

A string select is a dropdown with options you choose.

```csharp
public class ColorCommands
{
    [SlashCommand("color", "Pick a favourite color")]
    public async Task ColorAsync(InteractionContext ctx)
    {
        var options = new[]
        {
            new SelectOption("Red", "red", description: "Like a fire truck"),
            new SelectOption("Blue", "blue", description: "Like the sea"),
            new SelectOption("Green", "green", emojiName: "\U0001F7E2")
        };
        var select = new StringSelect("color_pick", options, placeholder: "Choose a color...");

        await ctx.RespondAsync(new MessageBuilder()
            .WithContent("Which color?")
            .WithComponents(new ActionRow(select)));
    }

    [SelectMenuHandler("color_pick")]
    public async Task ColorPickedAsync(InteractionContext ctx)
    {
        string? chosen = ctx.GetSelectedValue();
        await ctx.UpdateMessageAsync($"You picked {chosen}", components: []);
    }
}
```

- Wrap each select in its own `new ActionRow(...)`. A select menu needs a row to itself.
- `ctx.GetSelectedValue()` gives the first chosen value. `ctx.SelectedValues` gives all of them, for a menu where people can pick more than one (`min:` and `max:` in the constructor).
- A string select holds up to 25 options. Passing `components: []` removes the menu after the choice.

## Menus that pick users, roles and channels

There are menus that let people pick real server things. You get the actual objects back, no extra lookup.

```csharp
public class TeamCommands
{
    [SlashCommand("team", "Choose team members and a channel")]
    public async Task TeamAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync(new MessageBuilder()
            .WithContent("Build your team:")
            .WithComponents(
                new ActionRow(new UserSelect("team_users", placeholder: "Members...", min: 1, max: 5)),
                new ActionRow(new RoleSelect("team_role", placeholder: "Role...", max: 1)),
                new ActionRow(new ChannelSelect("team_channel",
                    channelTypes: new[] { ChannelType.GuildText, ChannelType.GuildAnnouncement },
                    placeholder: "Channel..."))));
    }

    [UserSelectHandler("team_users")]
    public async Task UsersAsync(InteractionContext ctx)
    {
        string names = string.Join(", ", ctx.GetResolvedUsers().Select(u => u.Username));
        await ctx.FollowupAsync($"Members: {names}", ephemeral: true);
    }

    [RoleSelectHandler("team_role")]
    public async Task RoleAsync(InteractionContext ctx)
    {
        DiscordRole? role = ctx.GetResolvedRoles().FirstOrDefault();
        await ctx.FollowupAsync($"Role: {role?.Name}", ephemeral: true);
    }

    [ChannelSelectHandler("team_channel")]
    public async Task ChannelAsync(InteractionContext ctx)
    {
        DiscordChannel? picked = ctx.GetResolvedChannels().FirstOrDefault();
        await ctx.FollowupAsync($"Channel: {picked?.Name}", ephemeral: true);
    }
}
```

`MentionableSelect` lets people pick users or roles; read them with `GetResolvedUsers()` and `GetResolvedRoles()`.

### The handler attributes

| Attribute | Handles |
|-----------|---------|
| `[ButtonHandler("id")]` | Buttons |
| `[SelectMenuHandler("id")]` | String selects |
| `[UserSelectHandler("id")]` | User selects |
| `[RoleSelectHandler("id")]` | Role selects |
| `[ChannelSelectHandler("id")]` | Channel selects |
| `[MentionableSelectHandler("id")]` | Mentionable selects |
| `[ComponentHandler("id")]` | Any component, and submitted modals |

A typed attribute only matches its own kind of component. Put an attribute twice on one method to handle two IDs. Two handlers for the same ID and the same kind is error SDN031. To match many IDs at once, see [Component IDs and Templates](Component-IDs-and-Templates).

### Resolved data

| Method | Returns |
|--------|---------|
| `GetResolvedUsers()`, `GetResolvedMembers()` | All selected users or members |
| `GetResolvedRoles()` | All selected roles |
| `GetResolvedChannels()` | All selected channels |
| `GetResolvedUser(id)`, `GetResolvedMember(id)`, `GetResolvedRole(id)`, `GetResolvedChannel(id)` | One by ID, or `null` |
| `IsButton()`, `IsSelectMenu()` | What kind of component was used |

`GetResolvedMembers()` has the server data too (nickname, roles).

## Pre-filling a menu

`defaultValues` shows what is already chosen:

```csharp
public class EditTeam
{
    public static MessageBuilder Build(ulong first, ulong second, ulong modRole)
    {
        return new MessageBuilder()
            .WithContent("Edit the team")
            .WithComponents(
                new ActionRow(new UserSelect("edit_team", defaultValues: new[]
                {
                    SelectDefaultValue.User(first),
                    SelectDefaultValue.User(second)
                })),
                new ActionRow(new RoleSelect("edit_role", defaultValues: new[] { SelectDefaultValue.Role(modRole) })));
    }
}
```

`SelectDefaultValue.Channel(id)` works for channel menus. Each takes a `ulong` or a `string` ID.

## Checks and ephemeral

Handlers for buttons and selects take the same attributes as commands. Put `[RequireRole]`, `[Cooldown]` and the others on them: the check applies to whoever clicks, not to who sent the message. See [Command Checks and Cooldowns](Command-Checks-and-Cooldowns). `[Ephemeral]` on a button handler sends a private message instead of updating the clicked one.

## Common mistakes

- **Two handlers for one ID.** The second never runs (SDN031).
- **A select and a button in the same `WithComponents` without an `ActionRow`.** They end up in one row. Wrap the select in its own `ActionRow`.
- **Forgetting to answer.** An unanswered click shows "This interaction failed" once the time runs out. With auto-defer the library answers for you, but your own `[NoDefer]` handler must.
- **IDs that clash across the app.** Use a prefix per feature: `ticket_close`, `poll_vote`.
- **Using a link button and waiting for a click.** Link buttons never reach your bot.

## Next

- [Component IDs and Templates](Component-IDs-and-Templates): carry data in the ID
- [Modals](Modals): forms
- [Interactive Questions](Interactive-Questions): yes/no questions and pages without writing handlers
- [Layout Messages](Layout-Messages): arrange text, images and buttons
