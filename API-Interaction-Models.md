# Interaction and application models

The data Discord sends with an interaction (a command, button, menu or modal), and the models for the bot's application and its registered commands.

Part of the [API Reference](API-Reference). Guides: [Commands](Commands), [Components](Components).

### InteractionCreateEvent

`sealed class` : `IEquatable<InteractionCreateEvent>`

What Discord sent for one interaction: a command, button, menu, modal or autocomplete request. Guide: [Commands](Commands).

**Properties**

- `string ApplicationId { get; init; }`
- `ulong? AppPermissions { get; init; }` - The permissions the bot has where this interaction happened.
- `Author? Author { get; init; }`
- `string? ChannelId { get; init; }`
- `MessageComponentData? Component { get; init; }`
- `ApplicationCommandData? Data { get; init; }`
- `DiscordGuild? Guild { get; init; }`
- `string? GuildId { get; init; }`
- `string Id { get; init; }`
- `DiscordMember? Member { get; init; }`
- `ModalSubmitData? Modal { get; init; }`
- `string Token { get; init; }`
- `InteractionType Type { get; init; }`

---

### InteractionType

`enum`

The kind of interaction (command, component, autocomplete or modal submit). Guide: [Commands](Commands).

Values: `Ping`, `ApplicationCommand`, `MessageComponent`, `ApplicationCommandAutocomplete`, `ModalSubmit`.

---

### InteractionOption

`sealed class` : `IEquatable<InteractionOption>`

One option the user filled in for a command, with its value. Guide: [Commands](Commands).

**Properties**

- `bool? Boolean { get; init; }`
- `bool? Focused { get; init; }`
- `long? Integer { get; init; }`
- `string Name { get; init; }`
- `double? Number { get; init; }`
- `IReadOnlyList<InteractionOption> Options { get; init; }`
- `string? String { get; init; }`

---

### ApplicationCommandData

`sealed class` : `IEquatable<ApplicationCommandData>`

The command part of a slash or context menu interaction: its ID, name, subcommand and options. Guide: [Commands](Commands).

**Properties**

- `ulong CommandId { get; init; }` - The command's ID on Discord, or 0 if it wasn't sent.
- `int CommandType { get; }` - The command's type: `Type` when Discord sent it, otherwise worked out from the target: no target is a slash command (1), a target in the resolved messages a message command (3), any other target a user command (2).
- `string Name { get; init; }`
- `IReadOnlyList<InteractionOption> Options { get; init; }`
- `ResolvedData? Resolved { get; init; }`
- `string? Subcommand { get; init; }`
- `string? SubcommandGroup { get; init; }`
- `string? TargetId { get; init; }`
- `int Type { get; init; }` - The command's type as Discord sent it: 1 a slash command, 2 a user command, 3 a message command; 0 when it wasn't read.

---

### ApplicationCommandDefinition

`sealed class`

A Discord application command as it is registered, globally or in a server, and each of its options, which use the same shape (subcommands and groups nest their options). Guide: [Runtime Commands](Runtime-Commands).

**Properties**

- `bool? autocomplete { get; set; }`
- `int[]? channel_types { get; set; }`
- `CommandChoice[]? choices { get; set; }`
- `int[]? contexts { get; set; }`
- `string? default_member_permissions { get; set; }`
- `string description { get; set; }`
- `Dictionary<string, string>? description_localizations { get; set; }`
- `bool Global { get; set; }` - True if the command is registered globally whatever the bot's startup setting ([Global] or [UserInstallable]).
- `int[]? integration_types { get; set; }`
- `int? max_length { get; set; }`
- `double? max_value { get; set; }`
- `int? min_length { get; set; }`
- `double? min_value { get; set; }`
- `string name { get; set; }`
- `Dictionary<string, string>? name_localizations { get; set; }`
- `ApplicationCommandDefinition[]? options { get; set; }`
- `bool? required { get; set; }`
- `string[]? ServerLists { get; set; }` - Named server lists (bot.AddToServerList) the command is limited to: it is registered only in the servers in them.
- `int type { get; set; }`

---

### CommandChoice

`sealed class`

One fixed choice for a command option (a name and a value). Autocomplete handlers return these too. Guide: [Autocomplete](Autocomplete).

**Properties**

- `string name { get; set; }`
- `JsonElement? value { get; set; }`

**Methods**

- `static CommandChoice Create(string name, double value)` - Creates a choice with a number value.
- `static CommandChoice Create(string name, string value)` - Creates a choice with a text value.

---

### MessageComponentData

`sealed class` : `IEquatable<MessageComponentData>`

The data of a button or menu use: its custom ID and the selected values. Guide: [Commands](Commands).

**Properties**

- `int ComponentType { get; init; }`
- `string CustomId { get; init; }`
- `string? MessageId { get; init; }`
- `ResolvedData? Resolved { get; init; }`
- `string[]? Values { get; init; }`

---

### ModalSubmitData

`sealed class` : `IEquatable<ModalSubmitData>`

The data of a submitted modal: its custom ID and the answers. Guide: [Commands](Commands).

**Properties**

- `string CustomId { get; init; }`
- `IReadOnlyList<TextInputValue> Inputs { get; init; }`
- `string? MessageId { get; init; }` - The ID of the message whose button or select menu opened the form, or null when a slash or menu command opened it.
- `ResolvedData? Resolved { get; init; }` - Discord's data for uploaded files and chosen entities.

---

### TextInputValue

`sealed class` : `IEquatable<TextInputValue>`

One answer in a submitted modal. Guide: [Commands](Commands).

**Properties**

- `string CustomId { get; init; }`
- `string? Value { get; init; }`
- `IReadOnlyList<string> Values { get; init; }` - The chosen values or uploaded file IDs, for fields that send a list.

---

### ResolvedData

`sealed class` : `IEquatable<ResolvedData>`

Contains entities Discord resolved for an interaction: entity select menus, command options, and context menu targets. Guide: [Commands](Commands).

**Properties**

- `Dictionary<string, Attachment>? Attachments { get; init; }`
- `Dictionary<string, DiscordChannel>? Channels { get; init; }`
- `Dictionary<string, DiscordMember>? Members { get; init; }`
- `Dictionary<string, DiscordMessage>? Messages { get; init; }`
- `Dictionary<string, DiscordRole>? Roles { get; init; }`
- `Dictionary<string, DiscordUser>? Users { get; init; }`

---

### MessageCreateEvent

`sealed class` : `IEquatable<MessageCreateEvent>`

Event raised when a message is created in any channel (guild or DM). Contains point-in-time data captured when the event occurred. Guide: [Events](Events).

**Properties**

- `DiscordUser Author { get; init; }`
- `DiscordChannel Channel { get; init; }`
- `string Content { get; init; }`
- `DiscordGuild? Guild { get; init; }`
- `ulong Id { get; init; }`

---

### MessageCreateEventRaw

`sealed class` : `IEquatable<MessageCreateEventRaw>`

Raw gateway event model - used internally but exposed in DM contexts. Guide: [Commands](Commands).

**Properties**

- `Author Author { get; init; }`
- `DiscordUser? AuthorUser { get; init; }` - The full author object from the event, including avatar and display name.
- `string ChannelId { get; init; }`
- `string Content { get; init; }`
- `string? GuildId { get; init; }`
- `string Id { get; init; }`

---

### Author

`sealed class` : `IEquatable<Author>`

Minimal author information from gateway events. Guide: [Events](Events).

**Properties**

- `bool? Bot { get; init; }`
- `ulong Id { get; init; }`
- `string Username { get; init; }`

---

### ApplicationInfo

`sealed class` : `IEquatable<ApplicationInfo>`

Information about the bot's application: ID, owner, team and flags. Guide: [Application Info](Application-Info).

**Properties**

- `ApplicationFlags Flags { get; init; }` - The app's public flags, such as which privileged intents the Developer Portal enables.
- `string Id { get; init; }`
- `ApplicationUser? Owner { get; init; }` - The app's owner. Check `Team` first, because a team-owned app reports a placeholder here.
- `ApplicationTeam? Team { get; init; }` - The team that owns the app, if any.

---

### ApplicationFlags

`enum`

Public application flags. Only the gateway intent flags are listed. Guide: [Application Info](Application-Info).

- `None = 0`
- `GatewayPresence = 4096` - Presence intent, approved for a verified bot.
- `GatewayPresenceLimited = 8192` - Presence intent, turned on for a bot in fewer than 100 servers.
- `GatewayGuildMembers = 16384` - Server Members intent, approved for a verified bot.
- `GatewayGuildMembersLimited = 32768` - Server Members intent, turned on for a bot in fewer than 100 servers.
- `GatewayMessageContent = 262144` - Message Content intent, approved for a verified bot.
- `GatewayMessageContentLimited = 524288` - Message Content intent, turned on for a bot in fewer than 100 servers.

---

### ApplicationUser

`sealed class` : `IEquatable<ApplicationUser>`

A user of the bot's application (its owner or a team member), with only the ID. Guide: [Application Info](Application-Info).

**Properties**

- `ulong Id { get; init; }`

---

### ApplicationTeam

`sealed class` : `IEquatable<ApplicationTeam>`

The team that owns the bot's application. Guide: [Commands](Commands).

**Properties**

- `ApplicationTeamMember[] Members { get; init; }`
- `ulong Owner_User_Id { get; init; }`

---

### ApplicationTeamMember

`sealed class` : `IEquatable<ApplicationTeamMember>`

One member of the application's team. Guide: [Commands](Commands).

**Properties**

- `int Membership_State { get; init; }` - The member's membership state: 1 (INVITED) or 2 (ACCEPTED), as Discord's Team Member Object lists it. 0 means Discord didn't send it.
- `string? Role { get; init; }` - admin, developer or read_only. Discord doesn't list the team's owner here as a role.
- `ApplicationUser User { get; init; }`

---

### ModifyGuildMemberRequest

`sealed class`

Request payload for modifying a guild member. Guide: [Commands](Commands).

**Properties**

- `ulong? channel_id { get; set; }` - ID of channel to move member to (if they are connected to voice).
- `string? communication_disabled_until { get; set; }` - When the member's timeout will expire (ISO8601 timestamp). Set to null to remove timeout.
- `bool? deaf { get; set; }` - Whether the member is deafened in voice channels.
- `int? flags { get; set; }` - Member flags (bit set).
- `bool? mute { get; set; }` - Whether the member is muted in voice channels.
- `string? nick { get; set; }` - The member's nickname.
- `ulong[]? roles { get; set; }` - Array of role IDs the member is assigned.

---
