# Components Guide

This guide covers Discord message components in SimpleDiscordDotNet, including buttons, select menus, and advanced features like resolved entity data and file attachments.

## Table of Contents

- [Overview](#overview)
- [Buttons](#buttons)
- [Select Menus](#select-menus)
  - [String Select](#string-select)
  - [User Select](#user-select)
  - [Role Select](#role-select)
  - [Channel Select](#channel-select)
  - [Mentionable Select](#mentionable-select)
- [Component Handlers](#component-handlers)
  - [Basic Handler](#basic-handler)
  - [Specialized Handlers](#specialized-handlers)
- [Advanced Features](#advanced-features)
  - [Default Values](#default-values)
  - [Resolved Entity Data](#resolved-entity-data)
  - [Emoji Support](#emoji-support)
- [File Attachments](#file-attachments)
- [Best Practices](#best-practices)

## Overview

Components are interactive elements you can add to Discord messages. SimpleDiscordDotNet provides full support for:

- **Buttons** - Clickable buttons with different styles
- **String Select Menus** - Dropdown menus with custom options
- **Entity Select Menus** - User, role, channel, and mentionable selectors
- **Resolved Data** - Automatic entity resolution for select menus
- **File Attachments** - Send files with messages

All components are handled through an attribute-based system with zero reflection for maximum performance.

## Buttons

Buttons are clickable components that come in different styles:

```csharp
using SimpleDiscordNet.Primitives;

// Primary button (blue)
var primaryBtn = new Button("Click Me", "button_primary", style: 1);

// Secondary button (gray)
var secondaryBtn = new Button("Cancel", "button_cancel", style: 2);

// Success button (green)
var successBtn = new Button("Confirm", "button_confirm", style: 3);

// Danger button (red)
var dangerBtn = new Button("Delete", "button_delete", style: 4);

// Link button (opens URL)
var linkBtn = new Button("Documentation", "https://github.com/yourrepo");

// Disabled button
var disabledBtn = new Button("Unavailable", "button_disabled", style: 1, disabled: true);

// Send message with buttons
await ctx.RespondAsync("Choose an action:", components: new[]
{
    new ActionRow(primaryBtn, secondaryBtn, dangerBtn)
});
```

**Button Styles:**
- `1` - Primary (Blurple)
- `2` - Secondary (Gray)
- `3` - Success (Green)
- `4` - Danger (Red)
- `5` - Link (Gray with URL)

## Select Menus

### String Select

String select menus allow users to choose from custom options:

```csharp
var options = new[]
{
    new SelectOption("Option 1", "value1", description: "First option"),
    new SelectOption("Option 2", "value2", description: "Second option"),
    new SelectOption("Option 3", "value3", description: "Third option", emojiName: "🎉")
};

var select = new StringSelect(
    customId: "my_select",
    options: options,
    placeholder: "Choose an option...",
    min: 1,
    max: 1
);

await ctx.RespondAsync("Pick one:", components: new[] { new ActionRow(select) });
```

### User Select

User select menus let users choose Discord members:

```csharp
var userSelect = new UserSelect(
    customId: "user_select",
    placeholder: "Select a user...",
    min: 1,
    max: 5
);

await ctx.RespondAsync("Select users:", components: new[] { new ActionRow(userSelect) });
```

**With Default Values:**

```csharp
var defaultUsers = new[]
{
    SelectDefaultValue.User(123456789012345678),
    SelectDefaultValue.User(987654321098765432)
};

var userSelect = new UserSelect(
    customId: "user_select",
    placeholder: "Select users...",
    defaultValues: defaultUsers
);
```

### Role Select

Role select menus let users choose server roles:

```csharp
var roleSelect = new RoleSelect(
    customId: "role_select",
    placeholder: "Select roles...",
    min: 1,
    max: 3
);

await ctx.RespondAsync("Pick roles:", components: new[] { new ActionRow(roleSelect) });
```

**With Default Values:**

```csharp
var defaultRoles = new[]
{
    SelectDefaultValue.Role(roleId1),
    SelectDefaultValue.Role(roleId2)
};

var roleSelect = new RoleSelect(
    customId: "role_select",
    defaultValues: defaultRoles
);
```

### Channel Select

Channel select menus let users choose channels, with optional filtering by channel type:

```csharp
using SimpleDiscordNet.Entities;

var channelSelect = new ChannelSelect(
    customId: "channel_select",
    channelTypes: new[] { ChannelType.GuildText, ChannelType.GuildVoice },
    placeholder: "Select a channel...",
    min: 1,
    max: 1
);

await ctx.RespondAsync("Pick a channel:", components: new[] { new ActionRow(channelSelect) });
```

**With Default Values:**

```csharp
var defaultChannels = new[]
{
    SelectDefaultValue.Channel(channelId)
};

var channelSelect = new ChannelSelect(
    customId: "channel_select",
    defaultValues: defaultChannels
);
```

### Mentionable Select

Mentionable select menus allow users to choose any mentionable entity (users and roles):

```csharp
var mentionableSelect = new MentionableSelect(
    customId: "mention_select",
    placeholder: "Select users or roles...",
    min: 1,
    max: 10
);

await ctx.RespondAsync("Pick mentionables:", components: new[] { new ActionRow(mentionableSelect) });
```

## Component Handlers

### Basic Handler

Use `[ComponentHandler]` for any component type:

```csharp
[ComponentHandler("button_primary")]
public async Task HandlePrimaryButton(InteractionContext ctx)
{
    await ctx.RespondAsync("You clicked the primary button!");
}

[ComponentHandler("my_select")]
public async Task HandleStringSelect(InteractionContext ctx)
{
    var selected = ctx.Component?.Values ?? Array.Empty<string>();
    await ctx.RespondAsync($"You selected: {string.Join(", ", selected)}");
}
```

**Prefix Matching:**

```csharp
[ComponentHandler("page_", prefix: true)]
public async Task HandlePagination(InteractionContext ctx)
{
    // Matches: page_1, page_next, page_prev, etc.
    var customId = ctx.Component?.CustomId ?? "";
    await ctx.RespondAsync($"Handling: {customId}");
}
```

### Specialized Handlers

Type-safe handlers for specific component types:

```csharp
[ButtonHandler("confirm_btn")]
public async Task HandleConfirmButton(InteractionContext ctx)
{
    await ctx.RespondAsync("Confirmed!");
}

[SelectMenuHandler("string_select")]
public async Task HandleStringSelect(InteractionContext ctx)
{
    var values = ctx.Component?.Values ?? Array.Empty<string>();
    await ctx.RespondAsync($"Selected: {string.Join(", ", values)}");
}

[UserSelectHandler("user_select")]
public async Task HandleUserSelect(InteractionContext ctx)
{
    var users = ctx.GetResolvedUsers();
    var usernames = string.Join(", ", users.Select(u => u.Username));
    await ctx.RespondAsync($"Selected users: {usernames}");
}

[RoleSelectHandler("role_select")]
public async Task HandleRoleSelect(InteractionContext ctx)
{
    var roles = ctx.GetResolvedRoles();
    var roleNames = string.Join(", ", roles.Select(r => r.Name));
    await ctx.RespondAsync($"Selected roles: {roleNames}");
}

[ChannelSelectHandler("channel_select")]
public async Task HandleChannelSelect(InteractionContext ctx)
{
    var channels = ctx.GetResolvedChannels();
    var channelNames = string.Join(", ", channels.Select(c => c.Name));
    await ctx.RespondAsync($"Selected channels: {channelNames}");
}

[MentionableSelectHandler("mention_select")]
public async Task HandleMentionableSelect(InteractionContext ctx)
{
    var users = ctx.GetResolvedUsers();
    var roles = ctx.GetResolvedRoles();
    await ctx.RespondAsync($"Users: {users.Count()}, Roles: {roles.Count()}");
}
```

**Available Handler Attributes:**
- `[ComponentHandler]` - Generic handler for any component
- `[ButtonHandler]` - Button-specific handler
- `[SelectMenuHandler]` - String select menu handler
- `[UserSelectHandler]` - User select menu handler
- `[RoleSelectHandler]` - Role select menu handler
- `[ChannelSelectHandler]` - Channel select menu handler
- `[MentionableSelectHandler]` - Mentionable select menu handler

## Advanced Features

### Default Values

Pre-populate select menus with default selections:

```csharp
// Single default value
var userSelect = new UserSelect(
    "user_select",
    defaultValues: new[] { SelectDefaultValue.User(userId) }
);

// Multiple default values
var roleSelect = new RoleSelect(
    "role_select",
    defaultValues: new[]
    {
        SelectDefaultValue.Role(roleId1),
        SelectDefaultValue.Role(roleId2),
        SelectDefaultValue.Role(roleId3)
    }
);

// Mixed mentionable defaults
var mentionSelect = new MentionableSelect(
    "mention_select",
    defaultValues: new[]
    {
        SelectDefaultValue.User(userId),
        SelectDefaultValue.Role(roleId)
    }
);
```

**Factory Methods:**
- `SelectDefaultValue.User(ulong userId)` or `SelectDefaultValue.User(string userId)`
- `SelectDefaultValue.Role(ulong roleId)` or `SelectDefaultValue.Role(string roleId)`
- `SelectDefaultValue.Channel(ulong channelId)` or `SelectDefaultValue.Channel(string channelId)`

### Resolved Entity Data

When users interact with entity select menus (user, role, channel, mentionable), Discord automatically provides full entity objects:

```csharp
[UserSelectHandler("team_select")]
public async Task HandleTeamSelect(InteractionContext ctx)
{
    // Get all selected users with full data
    var users = ctx.GetResolvedUsers();

    foreach (var user in users)
    {
        Console.WriteLine($"User: {user.Username}#{user.Discriminator}");
        Console.WriteLine($"  ID: {user.Id}");
        Console.WriteLine($"  Avatar: {user.Avatar}");
    }

    // Or get a single user if you expect only one
    var singleUser = ctx.GetResolvedUser();
    if (singleUser != null)
    {
        await ctx.RespondAsync($"Selected: {singleUser.Username}");
    }
}

[RoleSelectHandler("permission_roles")]
public async Task HandleRoleSelect(InteractionContext ctx)
{
    var roles = ctx.GetResolvedRoles();

    foreach (var role in roles)
    {
        Console.WriteLine($"Role: {role.Name}");
        Console.WriteLine($"  Color: #{role.Color:X6}");
        Console.WriteLine($"  Permissions: {role.Permissions}");
    }
}

[ChannelSelectHandler("notification_channels")]
public async Task HandleChannelSelect(InteractionContext ctx)
{
    var channels = ctx.GetResolvedChannels();

    foreach (var channel in channels)
    {
        Console.WriteLine($"Channel: {channel.Name}");
        Console.WriteLine($"  Type: {channel.Type}");

        // You can immediately use the channel
        await channel.SendMessageAsync("This channel was selected!");
    }
}

[MentionableSelectHandler("mention_select")]
public async Task HandleMentionableSelect(InteractionContext ctx)
{
    // Mentionable selects can contain both users and roles
    var users = ctx.GetResolvedUsers();
    var members = ctx.GetResolvedMembers();
    var roles = ctx.GetResolvedRoles();

    await ctx.RespondAsync(
        $"Selected {users.Count()} users and {roles.Count()} roles"
    );
}
```

**Resolved Entity Methods:**

| Method | Returns | Description |
|--------|---------|-------------|
| `GetResolvedUsers()` | `IEnumerable<DiscordUser>` | All selected users |
| `GetResolvedUser()` | `DiscordUser?` | First selected user (or null) |
| `GetResolvedMembers()` | `IEnumerable<DiscordMember>` | All selected members |
| `GetResolvedMember()` | `DiscordMember?` | First selected member (or null) |
| `GetResolvedRoles()` | `IEnumerable<DiscordRole>` | All selected roles |
| `GetResolvedRole()` | `DiscordRole?` | First selected role (or null) |
| `GetResolvedChannels()` | `IEnumerable<DiscordChannel>` | All selected channels |
| `GetResolvedChannel()` | `DiscordChannel?` | First selected channel (or null) |

### Emoji Support

Add emojis to select menu options:

```csharp
var options = new[]
{
    new SelectOption("Red", "red", emojiName: "🔴"),
    new SelectOption("Blue", "blue", emojiName: "🔵"),
    new SelectOption("Green", "green", emojiName: "🟢"),

    // Custom emoji (requires emoji ID)
    new SelectOption("Custom", "custom", emojiName: "custom_emoji", emojiId: "123456789012345678")
};

var select = new StringSelect("color_select", options);
```

## File Attachments

Send files with messages using `MessageBuilder`:

```csharp
using SimpleDiscordNet.Primitives;

// From byte array
var builder = new MessageBuilder()
    .WithContent("Here's your file!")
    .AddFile("document.pdf", pdfBytes);

await ctx.RespondAsync(builder);

// From MemoryStream
var memStream = new MemoryStream(data);
builder.AddFile("data.json", memStream);

// From Stream
using var fileStream = File.OpenRead("image.png");
builder.AddFile("image.png", fileStream);

// From Stream (async)
using var stream = await httpClient.GetStreamAsync(url);
await builder.AddFileAsync("download.zip", stream);

// Multiple files
var builder = new MessageBuilder()
    .WithContent("Multiple files:")
    .AddFile("file1.txt", bytes1)
    .AddFile("file2.txt", bytes2)
    .AddFile("file3.txt", bytes3);

await channel.SendMessageAsync(builder);
```

**🆕 v1.10.9: Files on Interaction Responses**

The SDK now auto-defers and sends files on initial interaction responses:

```csharp
// Simple single-file response — auto-defers for you
[SlashCommand("chart", "Send a chart")]
public async Task ChartAsync(InteractionContext ctx)
{
    byte[] chartBytes = GenerateChart();

    await ctx.RespondAsync("Here's the chart:",
        fileName: "chart.png",
        fileData: chartBytes);
}

// Followup with files
[SlashCommand("export", "Export data")]
public async Task ExportAsync(InteractionContext ctx)
{
    await ctx.DeferAsync();

    byte[] jsonBytes = Encoding.UTF8.GetBytes(GetJsonData());

    await ctx.FollowupAsync(new MessageBuilder()
        .WithContent("Here's the export:")
        .AddFile("data.json", jsonBytes));
}

// Edit with files
await ctx.EditOriginalResponseAsync(new MessageBuilder()
    .WithContent("Updated report:")
    .AddFile("updated.json", newData));
```

**MessageBuilder File Methods:**

```csharp
// Synchronous
MessageBuilder AddFile(string fileName, byte[] data)
MessageBuilder AddFile(string fileName, ReadOnlyMemory<byte> data)
MessageBuilder AddFile(string fileName, MemoryStream stream)
MessageBuilder AddFile(string fileName, Stream stream)

// Asynchronous
Task<MessageBuilder> AddFileAsync(string fileName, Stream stream, CancellationToken ct = default)
```

## Best Practices

### Component Organization

```csharp
// Group related components in a single class
public sealed class PaginationComponents
{
    [ButtonHandler("page_first")]
    public async Task FirstPage(InteractionContext ctx)
    {
        await UpdatePage(ctx, 0);
    }

    [ButtonHandler("page_prev")]
    public async Task PreviousPage(InteractionContext ctx)
    {
        var page = GetCurrentPage(ctx);
        await UpdatePage(ctx, Math.Max(0, page - 1));
    }

    [ButtonHandler("page_next")]
    public async Task NextPage(InteractionContext ctx)
    {
        var page = GetCurrentPage(ctx);
        await UpdatePage(ctx, page + 1);
    }

    private async Task UpdatePage(InteractionContext ctx, int page)
    {
        var content = GetPageContent(page);
        await ctx.UpdateAsync(content);
    }
}
```

### State Management

```csharp
// Encode state in custom_id for stateless handlers
[ButtonHandler("vote_", prefix: true)]
public async Task HandleVote(InteractionContext ctx)
{
    var customId = ctx.Component?.CustomId ?? "";
    var parts = customId.Split('_'); // ["vote", "pollId", "optionId"]

    if (parts.Length >= 3)
    {
        var pollId = parts[1];
        var optionId = parts[2];

        await RecordVote(pollId, optionId, ctx.User?.Id ?? 0);
        await ctx.RespondAsync("Vote recorded!", ephemeral: true);
    }
}

// Create buttons with encoded state
var button = new Button("Vote Yes", $"vote_{pollId}_yes");
```

### Update vs Respond

```csharp
[ButtonHandler("refresh")]
public async Task RefreshData(InteractionContext ctx)
{
    // Update the original message (no new message)
    await ctx.UpdateAsync("Refreshed data!");

    // Or create a new response
    await ctx.RespondAsync("Data refreshed!", ephemeral: true);
}

// UpdateAsync with MessageBuilder
[ButtonHandler("edit")]
public async Task EditMessage(InteractionContext ctx)
{
    var builder = new MessageBuilder()
        .WithContent("Updated content")
        .WithEmbed(new EmbedBuilder().WithTitle("Updated"));

    await ctx.UpdateAsync(builder);
}
```

### Performance Tips

1. **Use specialized handler attributes** - Type checking happens at compile time
2. **Leverage resolved data** - No need for additional API calls
3. **Set default values** - Better UX for pre-filled selections
4. **Use prefix matching** - Reduce the number of handler methods
5. **Defer when needed** - Long operations should use `ctx.DeferAsync()`

### Component Limits

- **ActionRows per message**: 5
- **Buttons per ActionRow**: 5
- **Select menus per ActionRow**: 1
- **Select options**: 25 maximum
- **Select min/max values**: min ≥ 0, max ≤ 25
- **custom_id length**: 100 characters maximum

### Example: Complete Interactive Menu

```csharp
public sealed class ConfigMenuCommands
{
    [SlashCommand("config", "Configure bot settings")]
    public async Task ShowConfig(InteractionContext ctx)
    {
        var userSelect = new UserSelect("config_admin", placeholder: "Select admins...", max: 5);
        var roleSelect = new RoleSelect("config_modrole", placeholder: "Select mod role...", max: 1);
        var channelSelect = new ChannelSelect("config_log",
            channelTypes: new[] { ChannelType.GuildText },
            placeholder: "Select log channel...");

        var saveBtn = new Button("Save", "config_save", style: 3);
        var cancelBtn = new Button("Cancel", "config_cancel", style: 4);

        await ctx.RespondAsync("Configure settings:", components: new[]
        {
            new ActionRow(userSelect),
            new ActionRow(roleSelect),
            new ActionRow(channelSelect),
            new ActionRow(saveBtn, cancelBtn)
        });
    }

    [ButtonHandler("config_save")]
    public async Task SaveConfig(InteractionContext ctx)
    {
        await ctx.UpdateAsync("✅ Configuration saved!");
    }

    [ButtonHandler("config_cancel")]
    public async Task CancelConfig(InteractionContext ctx)
    {
        await ctx.UpdateAsync("❌ Configuration cancelled.");
    }

    [UserSelectHandler("config_admin")]
    public async Task SelectAdmins(InteractionContext ctx)
    {
        var users = ctx.GetResolvedUsers();
        var count = users.Count();
        await ctx.RespondAsync($"Selected {count} admin(s)", ephemeral: true);
    }

    [RoleSelectHandler("config_modrole")]
    public async Task SelectModRole(InteractionContext ctx)
    {
        var role = ctx.GetResolvedRole();
        await ctx.RespondAsync($"Mod role: {role?.Name}", ephemeral: true);
    }

    [ChannelSelectHandler("config_log")]
    public async Task SelectLogChannel(InteractionContext ctx)
    {
        var channel = ctx.GetResolvedChannel();
        await ctx.RespondAsync($"Log channel: {channel?.Name}", ephemeral: true);
    }
}
```

---

For more examples and advanced use cases, see:
- [Commands Guide](Commands.md)
- [API Reference](API-Reference.md)
- [Getting Started](Getting-Started.md)
