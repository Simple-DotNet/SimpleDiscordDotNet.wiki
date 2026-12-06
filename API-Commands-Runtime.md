# Command runtime types

What a handler receives when it runs (the interaction context), and the helpers for building commands, help text and permissions.

Part of the [API Reference](API-Reference). Guides: [Commands](Commands), [Permissions](Permissions).

### InteractionContext

`sealed class`

What every slash command, context menu, button, menu, modal and autocomplete handler receives: who used it, where, the data sent, and the methods to reply. Guide: [Command Options](Command-Options).

**Properties**

- `string ApplicationId { get; }`
- `ulong? BotPermissions { get; }` - The permissions the bot has where this interaction happened.
- `DiscordChannel? Channel { get; }` - The channel entity if it is in the cache of the bot that received the interaction (with several bots in one process, each one's own; outside a bot, the DiscordContext's).
- `string? ChannelId { get; }`
- `ApplicationCommandData? Command { get; }`
- `MessageComponentData? Component { get; }`
- `string? CustomId { get; }`
- `InteractionCreateEvent Event { get; }`
- `DiscordGuild? Guild { get; }` - The guild entity if this is a guild interaction. Null for DM interactions.
- `string? GuildId { get; }`
- `string InteractionId { get; }`
- `string InteractionToken { get; }`
- `bool IsInGuild { get; }` - Returns true if this interaction is from a guild (server), false if from DMs.
- `DiscordMember? Member { get; }` - The member entity if this interaction occurred in a guild. Null for DM interactions.
- `string? MessageId { get; }`
- `ModalSubmitData? Modal { get; }`
- `IReadOnlyList<string> SelectedValues { get; }`
- `string? TargetId { get; }` - The ID of the user or message a context menu command was used on. Null for other interactions.
- `DiscordMember? TargetMember { get; }` - The guild member a user context menu command was used on. Null outside guilds or if the target isn't a member.
- `DiscordMessage? TargetMessage { get; }` - The message a message context menu command was used on.
- `DiscordUser? TargetUser { get; }` - The user a user context menu command was used on. This is not the person who ran the command, which is `User`.
- `InteractionType Type { get; }`
- `DiscordUser? User { get; }` - The user who triggered this interaction. For guild interactions, this is Member.User.
- `ulong UserId { get; }` - Gets the user's ID who triggered this interaction.
- `string Username { get; }` - Gets the username who triggered this interaction.

**Methods**

- `Task<string?> ChooseAsync(string question, IReadOnlyList<string> options, TimeSpan? timeout = default, CancellationToken ct = default)` - Shows a button for each option and waits for a choice. Returns the chosen option, or null if the user doesn't answer in time.
- `Task<bool> ConfirmAsync(string question, TimeSpan? timeout = default, string yes = "Yes", string no = "No", CancellationToken ct = default)` - Asks a yes/no question with buttons and waits for the answer. Returns false if the user says no or doesn't answer in time.
- `Task DeferAsync(bool ephemeral = false, CancellationToken ct = default)` - Defers the interaction response to allow more processing time (type 5). Use this for slash commands when you need longer than 3 seconds before sending a message.
- `Task DeferResponseAsync(bool ephemeral = false, CancellationToken ct = default)` - Alias for `DeferAsync`. Provided for readability when working with slash commands.
- `Task DeferUpdateAsync(CancellationToken ct = default)` - Defers a component interaction update (responds with a loading state on the message).
- `Task DeleteFollowupAsync(string messageId, CancellationToken ct = default)` - Deletes a followup message.
- `Task DeleteOriginalResponseAsync(CancellationToken ct = default)` - Deletes the original interaction response.
- `Task<DiscordMessage?> EditFollowupAsync(string messageId, MessageBuilder builder, CancellationToken ct = default)` - Edits a followup message using a MessageBuilder. Supports file attachments.
- `Task<DiscordMessage?> EditFollowupAsync(string messageId, string content = "", EmbedBuilder? embed = default, CancellationToken ct = default)` - Edits a followup message.
- `Task<DiscordMessage?> EditOriginalResponseAsync(MessageBuilder builder, CancellationToken ct = default)` - Edits the original interaction response using a MessageBuilder. Supports file attachments.
- `Task<DiscordMessage?> EditOriginalResponseAsync(string content = "", EmbedBuilder? embed = default, CancellationToken ct = default)` - Edits the original interaction response.
- `Task FollowupAsync(MessageBuilder builder, bool? ephemeral = default, CancellationToken ct = default)` - Sends a follow-up message using a MessageBuilder. Supports file attachments. The first answer after a deferral (type 5) replaces the "thinking" message, as `RespondAsync` does.
- `Task FollowupAsync(string content = "", EmbedBuilder? embed = default, bool? ephemeral = default, CancellationToken ct = default)` - Sends a follow-up message for an interaction that was already answered or deferred.
- `int? GetComponentType()` - Gets the component type of the current interaction. Returns null if not a component interaction.
- `string? GetIdValue(string name)` - Gets a named part of a component ID, for handlers using a pattern such as "vote:{pollId}".
- `bool GetModalBool(string customId)` - Returns true if a modal checkbox was ticked.
- `Attachment[] GetModalFiles(string customId)` - Gets the files uploaded to a modal file field.
- `ulong? GetModalId(string customId)` - Gets the ID chosen in a modal user, role or channel picker, or null if none was chosen.
- `ulong[] GetModalIds(string customId)` - Gets every ID chosen in a modal user, role or channel picker.
- `string? GetModalValue(string customId)` - Gets the value from a modal text input by custom_id. Returns null if not found.
- `string[] GetModalValues(string customId)` - Gets every value chosen in a modal field, such as a multi-select or checkbox group.
- `string? GetOption(string optionName)` - Gets an option value as a string from a slash command. Returns null if the option doesn't exist.
- `bool? GetOptionBool(string optionName)` - Gets an option value as a boolean from a slash command. Returns null if the option doesn't exist.
- `long? GetOptionInt(string optionName)` - Gets an option value as an integer from a slash command. Returns null if the option doesn't exist.
- `double? GetOptionNumber(string optionName)` - Gets an option value as a number from a slash command, including fractional values.
- `string GetOptionOrDefault(string optionName, string defaultValue)` - Gets an option value as a string, or returns a default value if not found.
- `Task<DiscordMessage?> GetOriginalResponseAsync(CancellationToken ct = default)` - Gets the original interaction response message.
- `Attachment? GetResolvedAttachment(string attachmentId)` - Gets a resolved attachment by ID from a file option. Returns null if the attachment isn't in resolved data.
- `DiscordChannel? GetResolvedChannel(string channelId)` - Gets a resolved channel by ID from the interaction. Returns null if channel not found in resolved data.
- `IEnumerable<DiscordChannel> GetResolvedChannels()` - Gets all resolved channels from a command option or a channel select menu interaction.
- `DiscordMember? GetResolvedMember(string userId)` - Gets a resolved member by ID from the interaction. Returns null if member not found in resolved data.
- `IEnumerable<DiscordMember> GetResolvedMembers()` - Gets all resolved members from a command option or a user/mentionable select menu interaction.
- `DiscordRole? GetResolvedRole(string roleId)` - Gets a resolved role by ID from the interaction. Returns null if role not found in resolved data.
- `IEnumerable<DiscordRole> GetResolvedRoles()` - Gets all resolved roles from a command option or a role/mentionable select menu interaction.
- `DiscordUser? GetResolvedUser(string userId)` - Gets a resolved user by ID from the interaction. Returns null if user not found in resolved data.
- `IEnumerable<DiscordUser> GetResolvedUsers()` - Gets all resolved users from a command option or a user/mentionable select menu interaction.
- `string? GetSelectedValue()` - Gets the first selected value from a select menu interaction. Returns null if no values selected.
- `bool IsButton()` - Returns true if this is a button interaction.
- `bool IsSelectMenu()` - Returns true if this is a select menu interaction.
- `Task OpenModalAsync(string customId, string title, CancellationToken ct = default, params IComponent[] actionRows)` - Opens a modal in response to an interaction. This must be the initial response. Do not defer before opening a modal.
- `Task OpenModalAsync<TForm>(TForm? initial = default, CancellationToken ct = default)` - Opens a modal from a class marked [Modal]. Put [NoDefer] on the handler that calls this, because Discord only allows a modal as the first response.
- `Task PaginateAsync(IEnumerable<EmbedBuilder> pages, TimeSpan? timeout = default, CancellationToken ct = default)` - Shows pages of embeds with next and previous buttons. Returns once the buttons time out, so call this last in your handler.
- `Task PaginateAsync(IEnumerable<string> pages, TimeSpan? timeout = default, CancellationToken ct = default)` - Shows pages of text with next and previous buttons. Returns once the buttons time out, so call this last in your handler.
- `Task ReplyAsync(string content, bool ephemeral = false, CancellationToken ct = default)` - Sends a simple text-only response.
- `Task ReplyEphemeralAsync(string content = "", EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends an ephemeral (only visible to user) response.
- `Task ReplyWithButtonsAsync(string content, params Button[] buttons)` - Sends a response with buttons.
- `Task ReplyWithEmbedAsync(string content = "", EmbedBuilder? embed = default, bool ephemeral = false, CancellationToken ct = default)` - Sends a response with an embed.
- `Task RespondAsync(MessageBuilder builder, bool ephemeral = false, CancellationToken ct = default)` - Sends the answer using a MessageBuilder. Before anything else answered the interaction, this is the response itself; a message with files is sent as a deferral and then the message.
- `Task RespondAsync(string content = "", EmbedBuilder? embed = default, bool ephemeral = false, string? fileName = default, ReadOnlyMemory<byte>? fileData = default, CancellationToken ct = default)` - Sends the answer with text and/or embed. Before anything else answered the interaction, this is the response itself; a message with a file is sent as a deferral and then the message.
- `Task UpdateAsync(MessageBuilder builder, CancellationToken ct = default)` - Alias for `UpdateMessageAsync`. Updates the original message in response to a component interaction using a MessageBuilder.
- `Task UpdateAsync(string content, IEnumerable<IComponent>? components = default, CancellationToken ct = default)` - Alias for `!:UpdateMessageAsync(string, IEnumerable<IComponent>?, CancellationToken)`.
- `Task UpdateMessageAsync(MessageBuilder builder, CancellationToken ct = default)` - Updates the original message in response to a component interaction using a MessageBuilder.
- `Task UpdateMessageAsync(string content, IEnumerable<IComponent>? components = default, string? fileName = default, ReadOnlyMemory<byte>? fileData = default, CancellationToken ct = default)` - Updates the original message in response to a component interaction. A file attachment is sent as a deferred update (type 6) and then an edit of the message.

---

### CommandContext

`sealed class`

What a direct-message handler gets: the channel ID and the message, with helpers to reply. Guide: [Commands](Commands).

**Properties**

- `string ChannelId { get; init; }`
- `MessageCreateEventRaw Message { get; init; }`

**Methods**

- `Task<DiscordMessage?> RespondAsync(MessageBuilder builder, CancellationToken ct = default)` - Sends a message to the channel associated with this context using a MessageBuilder.
- `Task<DiscordMessage?> SendMessageAsync(string content, EmbedBuilder? embed, CancellationToken ct)` - Sends a message to the channel associated with this context.

---

### CommandBuilder

`sealed class`

Builds a command definition in code, for commands added while the bot runs. Commands written with attributes don't need this; the source generator builds those. Guide: [Runtime Commands](Runtime-Commands).

**Methods**

- `CommandBuilder AddAttachment(string name, string description, bool required = false)` - Adds an option where the user uploads a file.
- `CommandBuilder AddBoolean(string name, string description, bool required = false)` - Adds a true/false option.
- `CommandBuilder AddChannel(string name, string description, bool required = false, params int[] channelTypes)` - Adds an option where the user picks a channel, optionally only of the given channel types.
- `CommandBuilder AddGroup(string name, string description, Action<CommandBuilder> subcommands)` - Adds a group of subcommands, such as "user" in "/mod user ban". Map a handler with the path "mod user ban".
- `CommandBuilder AddInteger(string name, string description, bool required = false, long? min = default, long? max = default, bool autocomplete = false, params ValueTuple<string, long>[] choices)` - Adds a whole-number option.
- `CommandBuilder AddMentionable(string name, string description, bool required = false)` - Adds an option where the user picks a user or a role.
- `CommandBuilder AddNumber(string name, string description, bool required = false, double? min = default, double? max = default, bool autocomplete = false)` - Adds a number option that allows decimals.
- `CommandBuilder AddOption(ApplicationCommandDefinition option)` - Adds an option built by hand.
- `CommandBuilder AddRole(string name, string description, bool required = false)` - Adds an option where the user picks a role.
- `CommandBuilder AddString(string name, string description, bool required = false, int? minLength = default, int? maxLength = default, bool autocomplete = false, params ValueTuple<string, string>[] choices)` - Adds a text option. Give choices to offer a fixed list, or set autocomplete to suggest values as the user types.
- `CommandBuilder AddSubcommand(string name, string description, Action<CommandBuilder>? options = default)` - Adds a subcommand, such as "ban" in "/mod ban". Map its handler with the path "mod ban".
- `CommandBuilder AddUser(string name, string description, bool required = false)` - Adds an option where the user picks a user.
- `ApplicationCommandDefinition Build()` - Returns the finished definition. Each call returns a new copy.
- `static CommandBuilder MessageMenu(string name)` - A command in the menu shown when right-clicking a message. The name may have spaces and capitals.
- `static CommandBuilder Slash(string name, string description)` - A slash command. Names are lowercase, 1 to 32 characters, with no spaces.
- `static CommandBuilder UserMenu(string name)` - A command in the menu shown when right-clicking a user. The name may have spaces and capitals.
- `CommandBuilder WithDefaultPermissions(ulong permissions)` - Only members with these permissions see the command, until a server admin changes it.
- `CommandBuilder WithTranslation(string locale, string name, string? description = default)` - Adds a translation of the name and, for slash commands, the description, for one Discord locale such as "de".

---

### CommandRegistration

`enum`

Where the bot registers its attribute commands (builder.WithCommandRegistration). Guide: [Bot Options Reference](Bot-Options-Reference).

- `Global = 0` - One list for every server the bot is in (the default), sent as one global call at start; Discord can take up to an hour to show a change.
- `PerServer = 1` - Each server gets its own list with the bot's attribute commands for that server, sent as the server arrives at every start.

---

### HandlerServices

`sealed class`

One bot's services for handler class constructors: those set with DiscordBot.Builder.WithServices (or DiscordBotOptions.Services), and the bot itself. Guide: [Commands](Commands).

**Methods**

- `T? Get<T>()` - Gets a service for a handler's constructor, from this bot's services. The bot itself is always available as DiscordBot or IDiscordBot.

---

### CommandErrorHandlers

`static class`

Holds the methods marked [OnCommandError], one per assembly. Generated code registers them. Guide: [Commands](Commands).

**Methods**

- `static void Register(Func<InteractionContext, Exception, ValueTask> handler)` - Adds a handler that every bot may use, for any handler's errors. It can't be removed by bot.RemoveCommands; generated code uses the overload with an owner type.
- `static void Register(Type owner, Func<InteractionContext, Exception, ValueTask> handler)` - Adds a handler. `owner` is a type of the assembly the handler is in.

---

### HelpEntry

`sealed class` : `IEquatable<HelpEntry>`

One command in the list of the command added by [assembly: GenerateHelp]. Generated code creates these. Guide: [Commands](Commands).

**Constructors**

- `HelpEntry(string Path, string Description, bool OwnerOnly = false, string[]? ServerLists = default)`

**Properties**

- `string Description { get; init; }` - The command's description
- `bool OwnerOnly { get; init; }` - True for a [RequireOwner] command, which the list leaves out
- `string Path { get; init; }` - The command as typed, such as "/mod ban"
- `string[]? ServerLists { get; init; }` - The named server lists the command is limited to ([ServerList]), or null for none

---

### HelpFormatter

`static class`

Builds the reply for the command added by [assembly: GenerateHelp]. Guide: [Commands](Commands).

**Methods**

- `static Task SendAsync(InteractionContext ctx, IReadOnlyDictionary<string, string> commands, string title, CancellationToken ct)`
- `static Task SendAsync(InteractionContext ctx, IReadOnlyList<HelpEntry> commands, string title, CancellationToken ct)` - Sends the list of the commands this user may see here: owner-only commands are left out, and so are commands limited to named server lists that don't hold this server (all of them in DMs).

---

### ICommandPermissions

`interface`

Interface for managing custom per-guild command permissions at runtime. Allows registering custom permission rules that are checked before command execution. Guide: [Command Permissions](Permissions).

**Methods**

- `bool CheckPermission(string? guildId, MenuCommandType type, string commandName, InteractionContext context)` - Checks if a user has permission to execute a user or message menu command based on registered rules.
- `bool CheckPermission(string? guildId, string commandName, InteractionContext context)` - Checks if a user has permission to execute a slash command based on registered rules.
- `void ClearAllGuildRules(string guildId)` - Removes all custom permission rules for all commands (slash and menu) in a specific guild.
- `void ClearGuildRule(string guildId, MenuCommandType type, string commandName)` - Removes all custom permission rules for a user or message menu command in a specific guild.
- `void ClearGuildRule(string guildId, string commandName)` - Removes all custom permission rules for a specific slash command in a specific guild.
- `void RegisterGuildRule(string guildId, MenuCommandType type, string commandName, Func<InteractionContext, bool> permissionCheck)` - Registers a custom permission check for a user or message menu command in a specific guild.
- `void RegisterGuildRule(string guildId, string commandName, Func<InteractionContext, bool> permissionCheck)` - Registers a custom permission check for a specific slash command in a specific guild.

---
