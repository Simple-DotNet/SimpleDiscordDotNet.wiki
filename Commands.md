# Commands

SimpleDiscordNet provides a powerful command system with automatic registration and source generation.

## Quick Start

Create a command class:

```csharp
using SimpleDiscordNet.Commands;

[SlashCommand("hello", "Says hello")]
public class HelloCommand
{
    public async Task ExecuteAsync(InteractionContext context)
    {
        await context.RespondAsync("Hello, World!");
    }
}
```

Register commands:

```csharp
var commandService = new CommandService(bot);
commandService.RegisterCommands(Assembly.GetExecutingAssembly());
await commandService.SyncCommandsAsync();
```

## Command Attributes

### SlashCommand

Define a slash command:

```csharp
[SlashCommand("ping", "Check bot latency")]
public class PingCommand
{
    public async Task ExecuteAsync(InteractionContext context)
    {
        await context.RespondAsync($"Pong! Latency: {context.Bot.Latency}ms");
    }
}
```

### SlashCommandGroup

Create command groups:

```csharp
[SlashCommandGroup("admin", "Admin commands")]
public class AdminCommands
{
    [SlashCommand("ban", "Ban a user")]
    public async Task BanAsync(InteractionContext context, User user, string reason)
    {
        // Ban logic
        await context.RespondAsync($"Banned {user.Username}");
    }

    [SlashCommand("kick", "Kick a user")]
    public async Task KickAsync(InteractionContext context, User user)
    {
        // Kick logic
        await context.RespondAsync($"Kicked {user.Username}");
    }
}
```

### SlashCommandSubGroup (🆕 v1.8.3)

Create subcommand groups (three-level commands):

```csharp
[SlashCommandGroup("config", "Configuration commands")]
[SlashCommandSubGroup("user", "User settings")]
public class UserConfigCommands
{
    [SlashCommand("set", "Set a user setting")]
    public async Task SetAsync(InteractionContext ctx, User user, string key, string value)
    {
        await ctx.RespondAsync($"Set {key} for {user.Username} to {value}");
    }

    [SlashCommand("get", "Get a user setting")]
    public async Task GetAsync(InteractionContext ctx, User user, string key)
    {
        await ctx.RespondAsync($"Getting {key} for {user.Username}");
    }
}
```

This produces commands like `/config user set` and `/config user get`. The subgroup attribute requires
`[SlashCommandGroup]` on the same class.

### RequirePermissions (🆕 v1.8.0)

Restrict commands to users with specific Discord permissions:

```csharp
using SimpleDiscordNet.Primitives;

public class ModerationCommands
{
    // Only users with BanMembers permission can see/use this command
    [RequirePermissions(PermissionFlags.BanMembers)]
    [SlashCommand("ban", "Ban a user")]
    public async Task BanAsync(InteractionContext ctx, DiscordUser user)
    {
        await ctx.RespondAsync($"Banning {user.Username}...");
    }

    // Combine multiple permissions with bitwise OR
    [RequirePermissions(PermissionFlags.KickMembers | PermissionFlags.ManageMessages)]
    [SlashCommand("kick", "Kick a user")]
    public async Task KickAsync(InteractionContext ctx, DiscordUser user)
    {
        await ctx.RespondAsync($"Kicking {user.Username}...");
    }

    // Administrator-only command
    [RequirePermissions(PermissionFlags.Administrator)]
    [SlashCommand("config", "Configure bot settings")]
    public async Task ConfigAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Opening config...");
    }
}
```

**How it works:**
- Sets `default_member_permissions` in Discord API
- Discord automatically hides the command from unauthorized users
- Server admins can override these defaults via Discord settings
- See **[Command Permissions](Permissions)** for complete guide including runtime per-guild permissions

## Command Parameters

Commands support automatic parameter binding. The `[CommandOption]` attribute is **optional** (added in v1.4.3) but recommended for customization:

```csharp
// With [CommandOption] - recommended for custom descriptions and constraints
[SlashCommand("profile", "Update your profile")]
public async Task ProfileAsync(
    InteractionContext ctx,
    [CommandOption("name", "Your display name")]
    string name,
    [CommandOption("age", "Your age")]
    int age)
{
    await ctx.RespondAsync($"Profile updated: {name}, {age} years old");
}

// Without [CommandOption] - parameters auto-detected from method signature (v1.4.3+)
[SlashCommand("ban", "Ban a user")]
public async Task BanAsync(InteractionContext ctx, ulong userId, string reason)
{
    await ctx.RespondAsync($"Banned user {userId}: {reason}");
}
```

### Supported Parameter Types

- `string` - Text input
- `int`, `long`, `ulong` - Integer numbers (ulong support added in v1.4.3)
- `double`, `float` - Decimal numbers
- `bool` - True/false
- `User` - Discord user (resolved from cache)
- `Channel` - Discord channel (resolved from cache)
- `Role` - Discord role (resolved from cache)

**Note:** When using `ulong` for Discord IDs (user IDs, role IDs, etc.), the source generator automatically maps them to Discord's integer type.

### Parameter Constraints

Add validation constraints to your parameters:

#### String Constraints

```csharp
[SlashCommand("register", "Register with a username")]
public async Task RegisterAsync(
    InteractionContext ctx,
    [CommandOption("username", "Choose a username", MinLength = 3, MaxLength = 20)]
    string username)
{
    await ctx.RespondAsync($"Registered as {username}");
}
```

#### Numeric Constraints

```csharp
[SlashCommand("setage", "Set your age")]
public async Task SetAgeAsync(
    InteractionContext ctx,
    [CommandOption("age", "Your age", MinValue = 13, MaxValue = 120)]
    int age)
{
    await ctx.RespondAsync($"Age set to {age}");
}
```

#### Channel Type Filtering

```csharp
[SlashCommand("announce", "Send announcement")]
public async Task AnnounceAsync(
    InteractionContext ctx,
    [CommandOption("channel", "Text channel for announcement", ChannelTypes = "0")]
    Channel channel,
    [CommandOption("message", "Announcement message")]
    string message)
{
    // ChannelTypes: "0" = GUILD_TEXT, "2" = GUILD_VOICE, etc.
    await ctx.RespondAsync($"Announcement sent to {channel.Name}");
}
```

### Choices (Dropdown Menus)

Provide predefined choices for users. You can use either the inline format or separate attributes:

#### Inline Format

```csharp
[SlashCommand("order", "Order a drink")]
public async Task OrderAsync(
    InteractionContext ctx,
    [CommandOption("size", "Drink size", Choices = "Small:S,Medium:M,Large:L,Extra Large:XL")]
    string size,
    [CommandOption("quantity", "Number of drinks", Choices = "One:1,Two:2,Three:3,Four:4")]
    int quantity)
{
    await ctx.RespondAsync($"Ordered {quantity} {size} drink(s)");
}
```

Format: `"Display Name:value,Display Name 2:value2"`

#### Attribute Format (Recommended for Readability)

```csharp
[SlashCommand("greet", "Greet someone")]
public async Task GreetAsync(
    InteractionContext ctx,
    [CommandOption("name", "Name to greet")]
    string name,
    [CommandOption("style", "Greeting style")]
    [CommandChoice("Formal", "formal")]
    [CommandChoice("Casual", "casual")]
    [CommandChoice("Enthusiastic", "enthusiastic")]
    string style = "casual",
    [CommandOption("ephemeral", "Make the response visible only to you")]
    bool ephemeral = false)
{
    await ctx.RespondAsync($"Hello {name}! (Style: {style})", ephemeral: ephemeral);
}
```

**Note:** Limited to 25 choices maximum per option. `[CommandChoice]` attributes take precedence over the `Choices` property if both are specified.

### Autocomplete

Enable autocomplete for dynamic options that fetch choices in real-time. Requires both the `Autocomplete = true` flag on the `[CommandOption]` and a separate `[Autocomplete]` handler method.

#### Enabling Autocomplete on a Command Option

```csharp
[SlashCommand("search", "Search the database")]
public async Task SearchAsync(
    InteractionContext ctx,
    [CommandOption("query", "Search query", Autocomplete = true)]
    string query)
{
    await ctx.RespondAsync($"Searching for: {query}");
}
```

#### Creating an Autocomplete Handler

Create a separate method with `[Autocomplete("command_name", "option_name")]`. It must return `IEnumerable<CommandChoice>`:

```csharp
[Autocomplete("search", "query")]
public IEnumerable<CommandChoice> SearchAutocomplete(InteractionContext ctx)
{
    string partial = ctx.GetOption("query") ?? "";
    var results = Database.Search(partial, maxResults: 25);

    return results.Select(r => new CommandChoice
    {
        name = r.DisplayName,
        value = r.Value
    });
}
```

For async loading (database calls, API requests), return `Task<IEnumerable<CommandChoice>>`:

```csharp
[Autocomplete("search", "query")]
public async Task<IEnumerable<CommandChoice>> SearchAutocompleteAsync(InteractionContext ctx)
{
    string partial = ctx.GetOption("query") ?? "";
    var results = await database.SearchAsync(partial, 25);

    return results.Select(r => new CommandChoice
    {
        name = r.DisplayName,
        value = r.Id.ToString()
    });
}
```

## Context Menu Commands 🆕 v1.9.0

Context menu commands appear when users right-click a user or message, with no slash-command typing needed.

### User Context Menu

Runs your handler when a user right-clicks another user. Receives `InteractionContext` with the target user's data:

```csharp
[UserContextMenu("User Info")]
public async Task UserInfoAsync(InteractionContext ctx)
{
    // ctx.Member contains the target user's member data
    var target = ctx.Member;
    if (target is null)
    {
        await ctx.RespondAsync("Could not find that user.", ephemeral: true);
        return;
    }

    var embed = new EmbedBuilder()
        .WithTitle($"{target.User.Username}'s Info")
        .WithDescription($"**Nick:** {target.Nick ?? "None"}\n**Joined:** {target.Joined_At}")
        .WithColor(DiscordColor.Blurple);

    await ctx.RespondAsync(embed: embed, ephemeral: true);
}
```

### Message Context Menu

Runs your handler when a user right-clicks a message:

```csharp
[MessageContextMenu("Report Message")]
public async Task ReportAsync(InteractionContext ctx)
{
    // Access the message through ctx.Event
    await ctx.RespondAsync("Thank you for reporting this message. A moderator will review it.", ephemeral: true);
}
```

### Using with Other Attributes

Context menus support `[Ephemeral]`, `[NoDefer]`, and `[RequirePermissions]` like regular slash commands:

```csharp
[RequirePermissions(PermissionFlags.ManageMessages)]
[MessageContextMenu("Delete Message")]
[Ephemeral]
public async Task DeleteMsgAsync(InteractionContext ctx)
{
    await ctx.RespondAsync("Message deleted.", ephemeral: true);
}
```

## Context Object

**By default, all commands automatically defer to prevent "The application did not respond" errors.**

Commands are automatically deferred within 3 seconds, giving your handler up to 15 minutes to respond. This happens automatically for:
- Slash commands
- Component interactions (buttons, select menus)
- Modal submissions

### Disabling Auto-Defer

Use `[NoDefer]` when you need immediate control (e.g., opening modals or instant responses):

```csharp
[SlashCommand("ping", "Quick response")]
[NoDefer]  // Disable auto-defer for immediate response
public async Task PingAsync(InteractionContext ctx)
{
    await ctx.RespondAsync("Pong! This was instant.");
}

[ButtonHandler("open_form")]
[NoDefer]  // Required for modals - cannot defer before opening modal
public async Task OpenFormAsync(InteractionContext ctx)
{
    await ctx.OpenModalAsync(
        "feedback_modal",
        "Feedback Form",
        new ActionRow(new TextInput("feedback", "Your feedback", style: 2))
    );
}
```

### Manual Deferring

When using `[NoDefer]`, you can still manually defer:

```csharp
[SlashCommand("process", "Process data")]
[NoDefer]
public async Task ProcessAsync(InteractionContext ctx)
{
    // Manually defer if needed
    await ctx.DeferAsync(ephemeral: false);

    // Long-running operation
    await Task.Delay(5000);

    // Respond after deferring
    await ctx.FollowupAsync("Processing complete!");
}
```

### Class-Level NoDefer

Apply `[NoDefer]` to an entire class:

```csharp
[SlashCommandGroup("instant", "Instant commands")]
[NoDefer]  // All commands in this group won't auto-defer
public class InstantCommands
{
    [SlashCommand("ping", "Quick ping")]
    public async Task PingAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Pong!");
    }

    [SlashCommand("status", "Quick status")]
    public async Task StatusAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Online!");
    }
}
```

## Ephemeral Attribute (v1.6.5+)

Mark a command or component handler to use ephemeral (private) responses by default. When applied, all responses from that handler will be visible only to the user who triggered the interaction.

### Usage

Apply `[Ephemeral]` to a method or class:

```csharp
[SlashCommand("secret", "Send a secret message")]
[Ephemeral]
public async Task SecretAsync(InteractionContext ctx)
{
    await ctx.RespondAsync("This message is only visible to you!");
}
```

### How It Works

- If auto-defer is enabled, the defer will use `ephemeral: true`.
- All subsequent `RespondAsync`, `EditResponseAsync`, and `FollowUpAsync` calls inherit the ephemeral setting.
- The attribute works for slash commands, component handlers, and modal handlers.
- Can be applied at the class level to make all handlers in that class ephemeral.

### Class-Level Ephemeral

```csharp
[Ephemeral]
[SlashCommandGroup("admin", "Admin commands")]
public class AdminCommands
{
    [SlashCommand("ban", "Ban a user")]
    public async Task BanAsync(InteractionContext ctx, DiscordUser user)
    {
        // This response will be ephemeral
        await ctx.RespondAsync($"Banned {user.Username}");
    }

    [SlashCommand("kick", "Kick a user")]
    public async Task KickAsync(InteractionContext ctx, DiscordUser user)
    {
        // This response will also be ephemeral
        await ctx.RespondAsync($"Kicked {user.Username}");
    }
}
```

### Combining with Other Attributes

You can combine `[Ephemeral]` with other attributes like `[NoDefer]`:

```csharp
[Ephemeral]
[NoDefer]
[ButtonHandler("secret_button")]
public async Task HandleSecretButtonAsync(InteractionContext ctx)
{
    // Since we have NoDefer, we must manually defer with ephemeral: true
    await ctx.DeferAsync(ephemeral: true);
    await Task.Delay(1000);
    await ctx.FollowupAsync("Done!");
}
```

### Overriding Ephemeral

You can still explicitly pass `ephemeral: false` to `RespondAsync` to override the attribute for a specific response:

```csharp
[Ephemeral]
[SlashCommand("toggle", "Toggle visibility")]
public async Task ToggleAsync(InteractionContext ctx)
{
    // Override attribute to make response public
    await ctx.RespondAsync("This is public!", ephemeral: false);
}
```

### When to Use

- **Private commands**: Commands that should only be visible to the user (e.g., `/profile`, `/settings`).
- **Moderation actions**: Keep moderation responses private to avoid clutter.
- **Sensitive information**: Any command that returns sensitive data.

## Context Object

The `InteractionContext` provides access to all interaction-related data:

### Core Properties

- `InteractionId` - Unique interaction identifier
- `InteractionToken` - Token for followup messages
- `ApplicationId` - Bot's application ID
- `GuildId` - Guild ID (if in guild, otherwise null)
- `ChannelId` - Channel ID where interaction occurred

### 🆕 v1.4.0: Direct Entity Access

**Member and Guild objects are now provided directly without cache lookups:**

```csharp
[SlashCommand("whoami", "Get your info")]
public async Task WhoAmIAsync(InteractionContext ctx)
{
    // Direct access to Member - no cache lookup needed!
    DiscordMember? member = ctx.Member;
    if (member is not null)
    {
        string username = member.User.Username;
        ulong[] roles = member.Roles;
        string? nickname = member.Nick;

        await ctx.RespondAsync($"You are {username} (Nick: {nickname ?? "None"}), {roles.Length} roles");
    }

    // Direct access to Guild - no cache lookup needed!
    DiscordGuild? guild = ctx.Guild;
    if (guild is not null)
    {
        await ctx.RespondAsync($"In guild: {guild.Name}");
    }
}
```

### Cache-Based Properties

- `Channel` - Current channel (from cache)

**Note:** Member and Guild are null for DM interactions.

## Response Methods

### Basic Responses

```csharp
// Simple text response
await context.RespondAsync("Hello!");

// Ephemeral response (only user can see)
await context.RespondAsync("Secret message", ephemeral: true);

// Response with embed
await context.RespondAsync(embed: myEmbed);
```

### Editing Responses

```csharp
// Edit deferred response
await context.EditResponseAsync("Updated message");

// Edit with embed
await context.EditResponseAsync(embed: newEmbed);
```

### Follow-up Messages

```csharp
// Send follow-up
await context.FollowUpAsync("Additional message");
```

## Source Generation

SimpleDiscordNet uses source generators to create optimal command registration code:

```csharp
// Generated code handles:
// - Command metadata
// - Parameter parsing
// - Type conversion
// - Error handling
```

The generator runs at compile time, ensuring:
- Zero reflection overhead
- Type-safe parameter handling
- Compile-time validation

## Guild vs Global Commands

### Global Commands

```csharp
// Sync to all guilds (can take up to 1 hour)
await commandService.SyncCommandsAsync();
```

### Guild Commands

```csharp
// Sync to specific guild (instant)
await commandService.SyncCommandsAsync(guildId: 123456789);
```

**Recommendation:** Use guild commands during development for instant updates.

## Command Permissions

Check permissions in your command:

```csharp
[SlashCommand("ban", "Ban a user")]
public class BanCommand
{
    public async Task ExecuteAsync(InteractionContext context, User user)
    {
        if (!context.Member.Permissions.HasFlag(PermissionFlags.BanMembers))
        {
            await context.RespondAsync("You don't have permission!", ephemeral: true);
            return;
        }

        // Ban logic
    }
}
```

## Error Handling

Handle errors gracefully:

```csharp
public async Task ExecuteAsync(InteractionContext context)
{
    try
    {
        // Command logic
    }
    catch (Exception ex)
    {
        await context.RespondAsync($"Error: {ex.Message}", ephemeral: true);
    }
}
```

## Component Handlers

Handle button clicks, select menus, and modal submissions with attribute-based handlers.

### Basic Component Handler

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Primitives;

public class MyHandlers
{
    [ComponentHandler("my_button")]
    public async Task HandleButtonAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Button clicked!");
    }

    [ComponentHandler("my_select")]
    public async Task HandleSelectAsync(InteractionContext ctx)
    {
        string? value = ctx.GetSelectedValue();
        await ctx.RespondAsync($"Selected: {value}");
    }
}
```

### 🆕 Specialized Handler Attributes

Use type-specific attributes for better code organization and automatic component type filtering:

```csharp
[ButtonHandler("approve_button")]
public async Task ApproveAsync(InteractionContext ctx)
{
    await ctx.RespondAsync("✅ Approved!");
}

[ButtonHandler("deny_button")]
public async Task DenyAsync(InteractionContext ctx)
{
    await ctx.RespondAsync("❌ Denied!");
}

[UserSelectHandler("pick_users")]
public async Task HandleUserSelectionAsync(InteractionContext ctx)
{
    var users = ctx.GetResolvedUsers();
    foreach (var user in users)
    {
        await ctx.FollowupAsync($"Selected user: {user.Username}");
    }
}

[RoleSelectHandler("pick_roles")]
public async Task HandleRoleSelectionAsync(InteractionContext ctx)
{
    var roles = ctx.GetResolvedRoles();
    foreach (var role in roles)
    {
        await ctx.FollowupAsync($"Selected role: {role.Name}");
    }
}

[ChannelSelectHandler("pick_channel")]
public async Task HandleChannelSelectionAsync(InteractionContext ctx)
{
    var channels = ctx.GetResolvedChannels();
    foreach (var channel in channels)
    {
        await ctx.FollowupAsync($"Selected channel: {channel.Name}");
    }
}
```

**Available Handler Attributes:**
- `[ButtonHandler]` - Button interactions
- `[SelectMenuHandler]` - String select menus
- `[UserSelectHandler]` - User select menus
- `[RoleSelectHandler]` - Role select menus
- `[ChannelSelectHandler]` - Channel select menus
- `[MentionableSelectHandler]` - Mentionable select menus

### Prefix Matching

Match any custom_id that starts with a prefix:

```csharp
[ComponentHandler("page_", prefix: true)]
public async Task HandlePaginationAsync(InteractionContext ctx)
{
    string? customId = ctx.CustomId; // e.g., "page_1", "page_2", "page_3"
    // Parse page number from custom_id
    await ctx.UpdateMessageAsync($"Showing page {customId}");
}
```

### Creating Components

#### Buttons

```csharp
using SimpleDiscordNet.Primitives;

var message = new MessageBuilder()
    .WithContent("Choose an option:")
    .WithButton("Approve", "approve_button", style: 3) // Green
    .WithButton("Deny", "deny_button", style: 4);      // Red

await ctx.RespondAsync(message);
```

**Button Styles:**
- `1` - Primary (Blurple)
- `2` - Secondary (Grey)
- `3` - Success (Green)
- `4` - Danger (Red)
- `5` - Link (requires URL)

#### Select Menus

**String Select Menu:**

```csharp
var options = new[]
{
    new SelectOption("Option 1", "value1", description: "First option"),
    new SelectOption("Option 2", "value2", description: "Second option"),
    new SelectOption("Option 3", "value3", description: "Third option")
};

var select = new StringSelect("my_select", options, placeholder: "Choose one...");

var message = new MessageBuilder()
    .WithContent("Make your choice:")
    .WithComponents(select);

await ctx.RespondAsync(message);
```

**User Select Menu:**

```csharp
var userSelect = new UserSelect(
    "pick_users",
    placeholder: "Select users...",
    min: 1,
    max: 5
);

await ctx.RespondAsync(new MessageBuilder()
    .WithContent("Select team members:")
    .WithComponents(userSelect));
```

**Role Select Menu:**

```csharp
var roleSelect = new RoleSelect(
    "pick_roles",
    placeholder: "Select roles...",
    min: 1,
    max: 3
);

await ctx.RespondAsync(new MessageBuilder()
    .WithContent("Select roles to assign:")
    .WithComponents(roleSelect));
```

**Channel Select Menu:**

```csharp
using SimpleDiscordNet.Entities;

var channelSelect = new ChannelSelect(
    "pick_channel",
    channelTypes: new[] { ChannelType.GuildText, ChannelType.GuildAnnouncement },
    placeholder: "Select a channel..."
);

await ctx.RespondAsync(new MessageBuilder()
    .WithContent("Choose announcement channel:")
    .WithComponents(channelSelect));
```

### 🆕 Default Values for Select Menus

Pre-populate select menus with default selections:

```csharp
using SimpleDiscordNet.Primitives;

var userSelect = new UserSelect(
    "edit_team",
    placeholder: "Edit team members...",
    defaultValues: new[]
    {
        SelectDefaultValue.User(userId1),
        SelectDefaultValue.User(userId2)
    }
);

var roleSelect = new RoleSelect(
    "edit_roles",
    placeholder: "Edit roles...",
    defaultValues: new[]
    {
        SelectDefaultValue.Role(moderatorRoleId),
        SelectDefaultValue.Role(helperRoleId)
    }
);
```

### 🆕 Accessing Resolved Entities

When users select from entity select menus (user, role, channel), Discord provides resolved entity data:

```csharp
[UserSelectHandler("pick_moderators")]
public async Task HandleModeratorSelectionAsync(InteractionContext ctx)
{
    // Get all selected users with full user data
    var users = ctx.GetResolvedUsers();

    // Get members (includes roles and guild-specific data)
    var members = ctx.GetResolvedMembers();

    foreach (var member in members)
    {
        string username = member.User.Username;
        string nickname = member.Nick ?? "No nickname";
        ulong[] roles = member.Roles;

        await ctx.FollowupAsync($"Selected: {username} ({nickname}) with {roles.Length} roles");
    }
}

[RoleSelectHandler("assign_roles")]
public async Task HandleRoleAssignmentAsync(InteractionContext ctx)
{
    var roles = ctx.GetResolvedRoles();

    foreach (var role in roles)
    {
        await ctx.FollowupAsync($"Role: {role.Name} (Color: {role.Color})");
    }
}

[ChannelSelectHandler("setup_channels")]
public async Task HandleChannelSetupAsync(InteractionContext ctx)
{
    var channels = ctx.GetResolvedChannels();

    foreach (var channel in channels)
    {
        string type = channel.ChannelType switch
        {
            ChannelType.GuildText => "Text",
            ChannelType.GuildVoice => "Voice",
            ChannelType.GuildAnnouncement => "Announcement",
            _ => "Other"
        };

        await ctx.FollowupAsync($"Channel: {channel.Name} (Type: {type})");
    }
}
```

**Helper Methods:**
- `GetResolvedUsers()` - All selected users
- `GetResolvedMembers()` - All selected members (guild context)
- `GetResolvedRoles()` - All selected roles
- `GetResolvedChannels()` - All selected channels
- `GetResolvedUser(id)` - Specific user by ID
- `GetResolvedMember(id)` - Specific member by ID
- `GetResolvedRole(id)` - Specific role by ID
- `GetResolvedChannel(id)` - Specific channel by ID
- `IsSelectMenu()` - Check if interaction is a select menu
- `IsButton()` - Check if interaction is a button

### Updating Messages

Update the original message in response to a button/select interaction:

```csharp
[ButtonHandler("toggle")]
public async Task HandleToggleAsync(InteractionContext ctx)
{
    var newButton = new Button("Toggled!", "toggle", style: 3);

    await ctx.UpdateMessageAsync(
        "Status: Enabled ✅",
        components: new[] { newButton }
    );
}
```

### Modals

Open a modal dialog:

```csharp
[ButtonHandler("open_form")]
public async Task OpenFormAsync(InteractionContext ctx)
{
    await ctx.OpenModalAsync(
        "feedback_modal",
        "Feedback Form",
        new ActionRow(new TextInput("feedback", "Your feedback", style: 2))
    );
}

[ComponentHandler("feedback_modal")]
public async Task HandleFeedbackAsync(InteractionContext ctx)
{
    string? feedback = ctx.GetModalValue("feedback");
    await ctx.RespondAsync($"Thanks for your feedback: {feedback}");
}
```

### Registering Component Handlers

Register handlers the same way as slash commands:

```csharp
var componentService = new ComponentService(bot);
componentService.RegisterHandlers(Assembly.GetExecutingAssembly());
```

Component handlers work automatically once registered - no additional configuration needed!

## Best Practices

1. **Use descriptive names and descriptions** - Help users understand commands
2. **Defer long operations** - Prevent interaction timeouts
3. **Use ephemeral responses for errors** - Don't clutter channels
4. **Validate permissions** - Check user permissions before executing
5. **Handle errors** - Always catch and report errors gracefully
6. **Use guild commands for testing** - Get instant updates
7. **Use specialized handler attributes** - Better organization and type safety
8. **Leverage resolved entity data** - Access full entity information from select menus
9. **Use default values** - Improve UX by pre-selecting relevant items

## Next Steps

- [Events](Events.md) - Handle Discord events
- [Embeds](Embeds.md) - Create rich embed messages
- [API Reference](API-Reference.md) - Full API documentation
