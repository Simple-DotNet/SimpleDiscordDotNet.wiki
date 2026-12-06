# Command attributes

The attributes that turn a method into a slash command or a context menu command and describe it: options, choices, autocomplete, checks, cooldowns and where the command is available.

Part of the [API Reference](API-Reference). Guides: [Commands](Commands), [Generator Errors](Generator-Errors).

### SlashCommandAttribute

`sealed class` : `Attribute`. Goes on: method.

Marks a method as a slash command handler. Use together with `SlashCommandGroupAttribute` on the containing class to create grouped subcommands, optionally with `SlashCommandSubGroupAttribute` for subgrouped subcommands, or apply to a method in any class for a standalone command. Guide: [Slash Commands](Slash-Commands).

**Constructors**

- `SlashCommandAttribute(string name, string? description = default)`

**Properties**

- `string? Description { get; }` - Human-readable description (1-100 chars). Optional.
- `string Name { get; }` - Command name (ungrouped) or subcommand name (when class has SlashCommandGroupAttribute).

---

### SlashCommandGroupAttribute

`sealed class` : `Attribute`. Goes on: class.

Marks a class as a top-level slash command group. All methods in the class annotated with `SlashCommandAttribute` become subcommands under this group, or under a `SlashCommandSubGroupAttribute` when applied. Guide: [Slash Commands](Slash-Commands).

**Constructors**

- `SlashCommandGroupAttribute(string name, string? description = default)`

**Properties**

- `string? Description { get; }` - Human-readable group description (1-100 chars). Optional.
- `string Name { get; }` - Top-level group name.

---

### SlashCommandSubGroupAttribute

`sealed class` : `Attribute`. Goes on: class.

Marks a class as a slash command subcommand group under a top-level command. Requires `SlashCommandGroupAttribute` on the same class. Guide: [Slash Commands](Slash-Commands).

**Constructors**

- `SlashCommandSubGroupAttribute(string name, string? description = default)`

**Properties**

- `string? Description { get; }` - Human-readable subgroup description (1-100 chars). Optional.
- `string Name { get; }` - Subcommand group name.

---

### CommandOptionAttribute

`sealed class` : `Attribute`. Goes on: parameter.

Marks a slash command parameter as a Discord command option. The source generator will automatically extract these values from the interaction and pass them to your method, with full AOT compatibility. Guide: [Command Options](Command-Options).

**Constructors**

- `CommandOptionAttribute(string name, string description)`

**Properties**

- `bool Autocomplete { get; set; }` - Enable autocomplete for this option. Your bot must handle autocomplete interactions.
- `string? ChannelTypes { get; set; }` - Restrict channel selection to specific types (comma-separated).
- `string? Choices { get; set; }` - Predefined choices for this option (dropdown).
- `string Description { get; }` - Human-readable description (1-100 chars).
- `int MaxLength { get; set; }` - Maximum length for string options (1-6000).
- `double MaxValue { get; set; }` - Maximum value for integer/number options.
- `int MinLength { get; set; }` - Minimum length for string options (1-6000).
- `double MinValue { get; set; }` - Minimum value for integer/number options.
- `string Name { get; }` - Option name as it appears in Discord (lowercase, 1-32 chars).
- `bool Required { get; set; }` - Whether this option is required. Automatically inferred from nullable types if not set.

---

### CommandChoiceAttribute

`sealed class` : `Attribute`. Goes on: parameter (may repeat).

Defines a predefined choice for a command option parameter. Use multiple [CommandChoice] attributes on a parameter to define dropdown options. Guide: [Autocomplete](Autocomplete).

**Constructors**

- `CommandChoiceAttribute(string name, object value)` - Define a choice for a command option.

**Properties**

- `string Name { get; }` - Display name shown to the user (1-100 chars).
- `object Value { get; }` - The actual value sent to your command (string, int, or double).

---

### AutocompleteAttribute

`sealed class` : `Attribute`. Goes on: method.

Suggests values for a command's option while the user types. Names are matched the way Discord sends them: lowercase, as the generator registers them. Guide: [Autocomplete](Autocomplete).

**Constructors**

- `AutocompleteAttribute(string commandName, string optionName)`

**Properties**

- `string CommandName { get; }`
- `string OptionName { get; }`

---

### UserContextMenuAttribute

`sealed class` : `Attribute`. Goes on: method.

Adds a command to the right-click menu of a user (Apps). Guide: [Context Menus](Context-Menus).

**Constructors**

- `UserContextMenuAttribute(string name)`

**Properties**

- `string Name { get; }`

---

### MessageContextMenuAttribute

`sealed class` : `Attribute`. Goes on: method.

Adds a command to the right-click menu of a message (Apps). Guide: [Context Menus](Context-Menus).

**Constructors**

- `MessageContextMenuAttribute(string name)`

**Properties**

- `string Name { get; }`

---

### MenuCommandType

`enum`

The two kinds of right-click menu command. Discord keeps command names per kind, so a user menu, a message menu and a slash command can share a name; each is its own command with its own handler. Guide: [Command Permissions](Permissions).

- `User = 2` - A command in a user's right-click menu (Apps). Discord's command type 2.
- `Message = 3` - A command in a message's right-click menu (Apps). Discord's command type 3.

---

### EphemeralAttribute

`sealed class` : `Attribute`. Goes on: class, method.

Marks a command handler to use ephemeral (private) responses. When auto-defer is enabled, the defer will use ephemeral: true (for commands, buttons, select menus and submitted modals alike). Guide: [Auto-Defer and Responses](Auto-Defer-and-Responses).

---

### NoDeferAttribute

`sealed class` : `Attribute`. Goes on: class, method.

Disables automatic deferral for the interaction handler. Apply to slash command, menu command, component and [ModalHandler] methods, or classes to take manual control of the interaction response. Guide: [Auto-Defer and Responses](Auto-Defer-and-Responses).

---

### LocalizedAttribute

`sealed class` : `Attribute`. Goes on: class, method, parameter (may repeat).

Translates a command, command group or option for one language. Repeat it for each language. Guide: [Command Translations](Command-Translations).

**Constructors**

- `LocalizedAttribute(string locale, string name, string? description = default)`

**Properties**

- `string? Description { get; }` - The translated description. Context menu commands don't have one.
- `string Locale { get; }` - A Discord locale code, such as "de", "fr" or "es-ES".
- `string Name { get; }` - The translated name. Slash command and option names must be lowercase with no spaces.

---

### UserInstallableAttribute

`sealed class` : `Attribute`. Goes on: class, method.

Lets people install the command to their own account and use it anywhere, including servers the bot isn't in and private DMs. Guide: [Command Registration](Command-Registration).

---

### GlobalAttribute

`sealed class` : `Attribute`. Goes on: class, method.

Registers a command (or every command in a class) as a Discord global command, whatever the bot's startup setting (builder.WithCommandRegistration). Guide: [Command Registration](Command-Registration).

**Properties**

- `bool AllowDMs { get; set; }` - Lets the command be used in DMs with the bot as well as in servers. Off by default.

---

### ServerListAttribute

`sealed class` : `CheckAttribute`

Limits a command, right-click menu, button, select menu or modal (or a whole class of them) to the servers in one or more named lists that the app fills while running, for example the servers that paid for a feature. Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

**Constructors**

- `ServerListAttribute(params string[] lists)`

**Properties**

- `string[] Lists { get; }`

---

### GenerateHelpAttribute

`sealed class` : `Attribute`. Goes on: assembly.

Adds a command that lists the [SlashCommand] commands of the assembly this attribute is on, shown only to the user who runs it. Guide: [Help Command](Help-Command).

**Properties**

- `string Description { get; set; }` - The command's description.
- `string Name { get; set; }` - The command's name. Defaults to help.
- `string Title { get; set; }` - The title of the list.

---

### CheckAttribute

`abstract class` : `Attribute`. Goes on: class, method.

Base class for checks that run before a handler. If a check fails, the handler doesn't run and the user gets a private message saying why. Guide: [Getting Started](Getting-Started).

**Properties**

- `string? Message { get; set; }` - The message to show when this check fails. Leave unset for the default.

---

### CooldownAttribute

`sealed class` : `CheckAttribute`

Limits how often a command, button or other handler can be used. A cooldown lasts from 0 up to `MaxCooldownSeconds` (100 years); a negative number, infinity, NaN or more is a compile error (SDN034). Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

**Constructors**

- `CooldownAttribute(double seconds)`

**Properties**

- `CooldownScope Scope { get; set; }` - Who shares the cooldown. Defaults to each user having their own.
- `double Seconds { get; }`

---

### CooldownScope

`enum`

Who shares a `CooldownAttribute`. Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

- `User = 0` - Each user has their own cooldown.
- `Channel = 1` - Everyone in a channel shares one cooldown.
- `Guild = 2` - Everyone in a server shares one cooldown.
- `Global = 3` - Everyone shares one cooldown.

---

### RequireBotPermissionsAttribute

`sealed class` : `CheckAttribute`

Requires the bot to have these permissions where the handler is used. Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

**Constructors**

- `RequireBotPermissionsAttribute(PermissionFlags permissions)`

**Properties**

- `PermissionFlags Permissions { get; }` - Manage custom per-guild command permissions at runtime.

---

### RequireOwnerAttribute

`sealed class` : `CheckAttribute`

Limits a handler to the bot's owner. For an app owned by a team, this means the team's owner, admins and developers. Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

---

### RequirePermissionsAttribute

`sealed class` : `Attribute`. Goes on: method.

Specifies the Discord permissions a member needs to use a slash command, menu command, button, select menu, modal or autocomplete handler. Guide: [Command Permissions](Permissions).

**Constructors**

- `RequirePermissionsAttribute(PermissionFlags permissions)` - Creates a new RequirePermissionsAttribute with the specified permission flags.

**Properties**

- `PermissionFlags Permissions { get; }` - The Discord permissions required to use this command (bitwise OR combination).

---

### RequireRoleAttribute

`sealed class` : `CheckAttribute`

Requires the user to have at least one of these roles, given by name or ID. A name is looked up in the server's cached roles only, never in roles the interaction carries (a role picked in a role option is the caller's choice). Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

**Constructors**

- `RequireRoleAttribute(params string[] roles)`

**Properties**

- `string[] Roles { get; }`

---

### RequireUserIdAttribute

`sealed class` : `CheckAttribute`

Limits a handler to these Discord users, with no roles to set up. Others still see a command in the list (Discord doesn't let a bot hide commands per user) but are refused with a private message. Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

**Constructors**

- `RequireUserIdAttribute(params ulong[] users)`

**Properties**

- `ulong[] Users { get; }`

---

### RequireUserListAttribute

`sealed class` : `CheckAttribute`

Limits a handler to the users in one or more named lists that the app fills while running, so who is allowed can change without a rebuild. Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

**Constructors**

- `RequireUserListAttribute(params string[] lists)`

**Properties**

- `string[] Lists { get; }`

---
