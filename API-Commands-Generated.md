# Generated-code types

Types the source generator and the library use to register and run your handlers. Generated code creates them; you rarely use them directly.

Part of the [API Reference](API-Reference). Guides: [Commands](Commands), [Generator Errors](Generator-Errors).

### CommandCheck

`delegate` : `MulticastDelegate`

A check that runs before a handler. Returns the message to show the user, or null if the check passed. Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

**Constructors**

- `CommandCheck(object object, IntPtr method)`

**Methods**

- `IAsyncResult BeginInvoke(InteractionContext ctx, CancellationToken ct, AsyncCallback callback, object object)`
- `ValueTask<string?> EndInvoke(IAsyncResult result)`
- `ValueTask<string?> Invoke(InteractionContext ctx, CancellationToken ct)`

---

### CommandChecks

`static class`

The checks behind attributes such as [Cooldown]. Generated code creates these. Guide: [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).

**Fields and constants**

- `const double MaxCooldownSeconds = 3153600000` - The most seconds a cooldown can last (100 years): more can't be added to the clock's time.

**Properties**

- `static TimeSpan OwnerListLifetime { get; }` - How long an owner list read from Discord is used before it is read again: 10 minutes, so a team member who is removed loses [RequireOwner] commands within that time without a restart.

**Methods**

- `static void ClearOwnerCache()` - Forgets every owner list read so far, so the next [RequireOwner] check reads the owners from Discord again at once, for example right after a team member is removed.
- `static CommandCheck Cooldown(string key, double seconds, CooldownScope scope, string? message = default)` - A cooldown of `seconds`, from 0 up to `MaxCooldownSeconds` (not negative, infinity or NaN).
- `static CommandCheck InServerList(string[] lists, string? message = default)` - Passes in a server that is in one of the named server lists; refuses everywhere else, DMs included.
- `static CommandCheck RequireBotPermissions(ulong permissions, string? message = default)`
- `static CommandCheck RequireOwner(string? message = default)`
- `static CommandCheck RequirePermissions(ulong permissions, string? message = default)` - The check behind [RequirePermissions]: passes for a member who has every one of these permissions where the command is used, from the permissions Discord sends with the interaction (Administrator has them all).
- `static CommandCheck RequireRole(string[] roles, string? message = default)`
- `static CommandCheck RequireUserId(ulong[] users, string? message = default)` - Passes only for these users.
- `static CommandCheck RequireUserList(string[] lists, string? message = default)` - Passes only for users in one of the named user lists.

---

### CommandHandler

`sealed class` : `IEquatable<CommandHandler>`

One registered slash command handler: whether it defers, its checks and the method to call. Generated code creates it. Guide: [Commands](Commands).

**Constructors**

- `CommandHandler(bool HasContext, bool AutoDefer, bool DeferEphemeral, Func<InteractionContext, CancellationToken, ValueTask> Invoke, IReadOnlyList<CommandCheck>? Checks = default)`

**Properties**

- `bool AutoDefer { get; init; }` - Whether to defer before running the handler
- `IReadOnlyList<CommandCheck>? Checks { get; init; }` - Checks that must pass first, from attributes such as [Cooldown]
- `bool DeferEphemeral { get; init; }` - Whether the deferred reply is private
- `bool HasContext { get; init; }` - Whether the handler takes an InteractionContext
- `Func<InteractionContext, CancellationToken, ValueTask> Invoke { get; init; }` - Runs the handler
- `Assembly? Owner { get; init; }` - The assembly the handler's code is in; generated code sets it. Its own [OnCommandError] handler may handle this handler's errors even when the bot doesn't trust the assembly.

---

### ComponentHandler

`sealed class` : `IEquatable<ComponentHandler>`

One registered handler for a button, menu or modal ID (exact or by prefix). Generated code creates it. Guide: [Modals](Modals).

**Constructors**

- `ComponentHandler(string Id, bool Prefix, bool HasContext, bool AutoDefer, bool DeferEphemeral, Func<InteractionContext, CancellationToken, ValueTask> Invoke, IReadOnlyList<CommandCheck>? Checks = default, ComponentIdTemplate? Template = default, ComponentType? ComponentType = default, bool ModalOnly = false)`

**Properties**

- `bool AutoDefer { get; init; }` - Whether to defer before running the handler
- `IReadOnlyList<CommandCheck>? Checks { get; init; }` - Checks that must pass first, from attributes such as [Cooldown]
- `ComponentType? ComponentType { get; init; }` - Only interactions from this kind of component match ([ButtonHandler] and the like); null for any
- `bool DeferEphemeral { get; init; }` - Whether the deferred reply is private
- `bool HasContext { get; init; }` - Whether the handler takes an InteractionContext
- `string Id { get; init; }` - The custom_id to match, exactly, by prefix, or as a template such as "vote:{pollId}"
- `Func<InteractionContext, CancellationToken, ValueTask> Invoke { get; init; }` - Runs the handler
- `bool ModalOnly { get; init; }` - True for a [ModalHandler]: only a submitted modal matches, never a button or menu with the same ID
- `Assembly? Owner { get; init; }` - The assembly the handler's code is in; generated code sets it. Its own [OnCommandError] handler may handle this handler's errors even when the bot doesn't trust the assembly.
- `bool Prefix { get; init; }` - Whether `Id` is a prefix
- `ComponentIdTemplate? Template { get; init; }` - The template `Id` is, if it has named parts

---

### AutocompleteHandler

`sealed class` : `IEquatable<AutocompleteHandler>`

One registered autocomplete handler with its checks. Generated code creates it; you do not normally use it. Guide: [Commands](Commands).

**Constructors**

- `AutocompleteHandler(Func<InteractionContext, CancellationToken, ValueTask<IEnumerable<CommandChoice>>> Invoke, IReadOnlyList<CommandCheck>? Checks = default)`

**Properties**

- `IReadOnlyList<CommandCheck>? Checks { get; init; }` - Checks of the autocomplete method itself that must pass first. A failed check sends no suggestions and no message.
- `Func<InteractionContext, CancellationToken, ValueTask<IEnumerable<CommandChoice>>> Invoke { get; init; }` - Returns the suggestions

---

### HandlerInstances\<T>

`sealed class`

How generated code reaches a handler class's instance: each bot has its own, created from that bot and its services the first time the bot calls one of the class's handlers, and released when the bot is disposed. Guide: [Commands](Commands).

**Constructors**

- `HandlerInstances(Func<HandlerServices, T> create)`

**Methods**

- `T For(DiscordBot bot)` - The instance for this bot.
- `T For(InteractionContext context)` - The instance for the bot that received this interaction.
- `T ForEvent(object? sender)` - The instance for the bot that raised a DiscordEvents event (its sender).

---

### IGeneratedManifest

`interface`

Manifest produced by the source generator and consumed by the runtime to register handlers and definitions. Guide: [Commands](Commands).

**Properties**

- `IReadOnlyDictionary<string, AutocompleteHandler> AutocompleteHandlers { get; }`
- `IReadOnlyList<ComponentHandler> Components { get; }`
- `ApplicationCommandDefinition[] Definitions { get; }`
- `IReadOnlyDictionary<string, IReadOnlyDictionary<string, CommandHandler>> Grouped { get; }`
- `IReadOnlyDictionary<string, string> HelpIndex { get; }`
- `IReadOnlyDictionary<ValueTuple<MenuCommandType, string>, CommandHandler> Menus { get; }` - User-menu and message-menu commands, by their kind and name: Discord keeps names per command type, so a menu can share its name with a slash command or with a menu of the other kind.
- `IReadOnlyDictionary<string, IReadOnlyDictionary<string, IReadOnlyDictionary<string, CommandHandler>>> SubGrouped { get; }`
- `IReadOnlyDictionary<string, CommandHandler> Ungrouped { get; }` - Slash commands (Discord's command type 1) without a group, by name.

---

### IGeneratedManifestProvider

`interface`

Factory for manifests. Implemented by generated code in the consumer assembly. Guide: [Commands](Commands).

**Methods**

- `IGeneratedManifest CreateManifest()`

---

### GeneratedRegistry

`static class`

Global registry where generated providers self-register via a ModuleInitializer in the consumer assemblies. Guide: [Commands](Commands).

**Properties**

- `static IReadOnlyList<IGeneratedManifestProvider> Providers { get; }`

**Methods**

- `static void Register(IGeneratedManifestProvider? provider)`

---

### GeneratedEvents

`static class`

Runs [OnMemberJoined]-style event handlers. Generated code calls this. Guide: [Commands](Commands).

**Methods**

- `static void Run(object? sender, Func<ValueTask> handler)` - Starts a handler off the gateway's receive loop, so a slow one can't stall the connection.
- `static void RunErrorHandler(Func<ValueTask> handler)` - Starts an [OnError] handler. If it fails, the failure isn't raised through DiscordEvents.Error, because that would run the same handler again and loop forever.
- `static void Subscribe(Action subscribe)` - Connects an attribute-based handler to its event. A handler connected this way can't be disconnected, so bot.RemoveCommands can't take it off; generated code uses the overload with an owner type.
- `static void Subscribe(Type owner, Action subscribe, Action unsubscribe)` - Connects an attribute-based handler to its event. `owner` is a type of the assembly the handler is in: bot.RemoveCommands for that assembly runs `unsubscribe`, so the handler stops and nothing keeps the assembly's code.

---

### RuntimeManifest

`sealed class` : `IGeneratedManifest`

Default runtime manifest implementation for convenience. Generators can populate this. Guide: [Commands](Commands).

**Properties**

- `IReadOnlyDictionary<string, AutocompleteHandler> AutocompleteHandlers { get; init; }`
- `IReadOnlyList<ComponentHandler> Components { get; init; }`
- `ApplicationCommandDefinition[] Definitions { get; init; }`
- `IReadOnlyDictionary<string, IReadOnlyDictionary<string, CommandHandler>> Grouped { get; init; }`
- `IReadOnlyDictionary<string, string> HelpIndex { get; init; }`
- `IReadOnlyDictionary<ValueTuple<MenuCommandType, string>, CommandHandler> Menus { get; init; }` - User-menu and message-menu commands by kind and name. Empty unless set.
- `IReadOnlyDictionary<string, IReadOnlyDictionary<string, IReadOnlyDictionary<string, CommandHandler>>> SubGrouped { get; init; }`
- `IReadOnlyDictionary<string, CommandHandler> Ungrouped { get; init; }` - Slash commands (Discord's command type 1) without a group, by name.

---
