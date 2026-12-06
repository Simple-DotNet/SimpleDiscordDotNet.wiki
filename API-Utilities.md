# Context, formatting, logging, presence and collections

Small helper types: ambient access to cached data, Discord text formatting, logging, bot presence and observable collections.

Part of the [API Reference](API-Reference). Guides: [Getting Started](Getting-Started), [Entities](Entities).

### DiscordContext

`static class`

Ambient access to cached Discord data for the currently running bot instance. Consumers can read Guilds/Channels/Members/Users anywhere in their application. Guide: [Entity Cache and Preload](Entity-Cache-and-Preload).

**Properties**

- `static DiscordUser? BotUser { get; }` - The bot's own user object. Use this to check if a user/member is the bot itself.
- `static IReadOnlyList<DiscordChannel> Categories { get; }` - All category channels
- `static IReadOnlyList<DiscordChannel> Channels { get; }` - All channels known to the bot (each channel has guild context via the Guild property)
- `static DiscordGuild? Guild { get; }` - If the bot is in exactly one guild, returns that guild. Otherwise returns null. Useful for single-guild bots to avoid passing guild IDs everywhere.
- `static IReadOnlyList<DiscordGuild> Guilds { get; }` - All guilds known to the bot
- `static IEnumerable<DiscordChannel> LiveChannels { get; }` - Gets all live channels flattened into a single enumerable. For UI binding to a specific guild's channels, use GetLiveChannelsForGuild(guildId) instead for better performance and automatic updates.
- `static ObservableConcurrentDictionary<ulong, DiscordGuild>? LiveGuilds { get; }` - Gets the live observable dictionary of guilds. Changes to this collection automatically raise INotifyCollectionChanged events, making it suitable for UI binding.
- `static IEnumerable<DiscordMember> LiveMembers { get; }` - Gets all live members flattened into a single enumerable. For UI binding to a specific guild's members, use GetLiveMembersForGuild(guildId) instead for better performance and automatic updates.
- `static IReadOnlyList<DiscordMember> Members { get; }` - All members known to the bot (each member has guild context via the Guild property)
- `static IDiscordContextOperations Operations { get; }` - The registered bot's operations: messaging, reading, and the moderation and channel changes the entity helpers make (ban, kick, bulk ban, delete, bulk delete, roles, permissions).
- `static IReadOnlyList<DiscordRole> Roles { get; }` - All roles known to the bot (each role has guild context via the Guild property)
- `static IReadOnlyList<DiscordChannel> TextChannels { get; }` - All text channels (excludes categories, threads, and voice)
- `static IReadOnlyList<DiscordChannel> Threads { get; }` - All thread channels
- `static IReadOnlyList<DiscordUser> Users { get; }` - All distinct users known to the bot (each user has Guilds[] property with all mutual guilds)
- `static IReadOnlyList<DiscordChannel> VoiceChannels { get; }` - All voice channels

**Methods**

- `static IReadOnlyList<DiscordChannel> GetCategoriesInGuild(ulong guildId)` - Get all category channels in a specific guild
- `static DiscordChannel? GetChannel(ulong channelId)` - Find a specific channel by ID (ulong), including DM channels.
- `static IReadOnlyList<DiscordChannel> GetChannelsInCategory(ulong categoryId)` - Get all channels within a specific category
- `static IReadOnlyList<DiscordChannel> GetChannelsInGuild(ulong guildId)` - Get all channels in a specific guild.
- `static DiscordGuild? GetGuild(ReadOnlySpan<char> guildId)` - Find a specific guild by ID (ReadOnlySpan\<char> - parses to ulong)
- `static DiscordGuild? GetGuild(string guildId)` - Find a specific guild by ID (string - parses to ulong).
- `static DiscordGuild? GetGuild(ulong guildId)` - Find a specific guild by ID (ulong).
- `static ObservableConcurrentList<DiscordChannel>? GetLiveChannelsForGuild(ulong guildId)` - Gets the live observable list of channels for a specific guild. This list automatically updates when channels are added, removed, or modified, raising INotifyCollectionChanged events.
- `static ObservableConcurrentList<DiscordMember>? GetLiveMembersForGuild(ulong guildId)` - Gets the live observable list of members for a specific guild. This list automatically updates when members join, leave, or are modified, raising INotifyCollectionChanged events.
- `static DiscordMember? GetMember(ulong guildId, ulong userId)` - Find a specific member by guild ID and user ID.
- `static IReadOnlyList<DiscordMember> GetMembersInGuild(ulong guildId)` - Get all members in a specific guild.
- `static DiscordRole? GetRole(ulong roleId)` - Find a specific role by ID.
- `static IReadOnlyList<DiscordRole> GetRolesInGuild(ulong guildId)` - Get all roles in a specific guild.

---

### IDiscordContextOperations

`interface`

The bot operations available through DiscordContext and the entity helpers. Guide: [Getting Started](Getting-Started).

**Methods**

- `Task AddRoleToMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)` - Adds a role to a guild member.
- `Task AddRoleToMemberAsync(ulong guildId, ulong userId, ulong roleId, CancellationToken ct = default)` - Adds a role to a guild member.
- `Task BanMemberAsync(string guildId, string userId, int? deleteMessageDays = default, CancellationToken ct = default, string? reason = default)` - Bans a user from the guild.
- `Task<BulkBanResult?> BulkBanAsync(ulong guildId, IEnumerable<ulong> userIds, int? deleteMessageSeconds = default, CancellationToken ct = default, string? reason = default)` - Bans many users, removing duplicates and sending batches of 200, Discord's limit per request.
- `Task<BulkDeleteResult> BulkDeleteMessagesAsync(string channelId, string[] messageIds, CancellationToken ct = default)` - Deletes many messages in batches of 100, removing duplicates. Messages older than 2 weeks can't be bulk deleted: they are left alone and listed in the result.
- `Task<DiscordChannel?> CreateChannelAsync(ulong guildId, string name, ChannelType type, string? parentId = default, ChannelPermissionOverwrite[]? permissionOverwrites = default, CancellationToken ct = default)` - Creates a new channel in a guild.
- `Task<DiscordMessage?> CreateForumPostAsync(ulong channelId, string title, MessageBuilder message, int? autoArchiveMinutes = default, CancellationToken ct = default)` - Creates a post in a forum or media channel.
- `Task<DiscordChannel?> CreateThreadAsync(ulong channelId, string name, bool isPrivate = false, int? autoArchiveMinutes = default, CancellationToken ct = default)` - Creates a thread without a starting message.
- `Task<DiscordChannel?> CreateThreadFromMessageAsync(ulong channelId, ulong messageId, string name, int? autoArchiveMinutes = default, CancellationToken ct = default)` - Starts a thread from a message.
- `Task DeleteChannelAsync(ulong channelId, CancellationToken ct = default)` - Deletes a channel.
- `Task DeleteChannelPermissionAsync(string channelId, string overwriteId, CancellationToken ct = default)` - Deletes a channel permission overwrite.
- `Task DeleteMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Deletes a message from a channel.
- `Task<DiscordMessage?> EndPollAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Ends a poll early.
- `Task<DiscordMessage?> ForwardMessageAsync(ulong toChannelId, ulong fromChannelId, ulong messageId, CancellationToken ct = default)` - Forwards a message to another channel.
- `Task<IEnumerable<DiscordChannel>> GetActiveThreadsAsync(ulong guildId, CancellationToken ct = default)` - Gets a guild's active threads.
- `Task<IEnumerable<DiscordChannel>> GetArchivedThreadsAsync(ulong channelId, bool isPrivate = false, CancellationToken ct = default)` - Gets a channel's archived threads.
- `ValueTask<DiscordGuild?> GetGuildAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves a guild by its id.
- `ValueTask<DiscordGuild?> GetGuildAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves a guild by its id. A server this process doesn't run is always read from Discord and never kept in the cache (see the string overload).
- `ValueTask<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(DiscordGuild guild, CancellationToken ct = default, bool useCache = true)` - Retrieves all channels for a guild. Kept in the cache only for a server this process runs (see the string overload).
- `ValueTask<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all channels for a guild.
- `ValueTask<IEnumerable<DiscordChannel>> GetGuildChannelsAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all channels for a guild. Kept in the cache only for a server this process runs (see the string overload).
- `ValueTask<IEnumerable<DiscordRole>> GetGuildRolesAsync(DiscordGuild guild, CancellationToken ct = default, bool useCache = true)` - Retrieves all roles for a guild. Kept in the cache only for a server this process runs (see the string overload).
- `ValueTask<IEnumerable<DiscordRole>> GetGuildRolesAsync(string guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all roles for a guild.
- `ValueTask<IEnumerable<DiscordRole>> GetGuildRolesAsync(ulong guildId, CancellationToken ct = default, bool useCache = true)` - Retrieves all roles for a guild. Kept in the cache only for a server this process runs (see the string overload).
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(string channelId, int limit = 50, string? before = default, string? after = default, CancellationToken ct = default)` - Gets recent messages from a channel (up to 100).
- `Task<IEnumerable<DiscordMessage>> GetMessagesAsync(ulong channelId, int limit = 50, ulong? before = default, ulong? after = default, CancellationToken ct = default)` - Gets recent messages from a channel (up to 100).
- `Task<IEnumerable<DiscordUser>> GetPollVotersAsync(ulong channelId, ulong messageId, int answerId, CancellationToken ct = default)` - Gets everyone who voted for a poll answer.
- `Task KickMemberAsync(string guildId, string userId, CancellationToken ct = default, string? reason = default)` - Kicks a member from the guild.
- `Task KickMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default, string? reason = default)`
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(DiscordGuild guild, int limit = 1000, string? after = default, CancellationToken ct = default)` - Lists members of a guild with pagination support.
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(string guildId, int limit = 1000, string? after = default, CancellationToken ct = default)` - Lists members of a guild with pagination support.
- `Task<IEnumerable<DiscordMember>> ListGuildMembersAsync(ulong guildId, int limit = 1000, string? after = default, CancellationToken ct = default)` - Lists members of a guild with pagination support.
- `Task<DiscordChannel?> ModifyChannelAsync(ulong channelId, string? name = default, string? parentId = default, int? position = default, string? topic = default, bool? nsfw = default, int? bitrate = default, int? userLimit = default, int? rateLimitPerUser = default, CancellationToken ct = default)` - Modifies a channel (name, parent category, position, topic, nsfw, etc.).
- `Task<DiscordUser?> ModifyCurrentUserAsync(string? username = default, string? avatarBase64 = default, CancellationToken ct = default)` - Modifies the bot's own username and/or avatar. The avatar is base64 (PNG, JPEG or GIF) or a data URI; a URL is refused.
- `Task MuteMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Mutes a guild member in voice channels.
- `Task MuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Mutes a guild member in voice channels.
- `Task PinMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Pins a message in a channel.
- `Task RemoveRoleFromMemberAsync(string guildId, string userId, string roleId, CancellationToken ct = default)` - Removes a role from a guild member.
- `Task RemoveRoleFromMemberAsync(ulong guildId, ulong userId, ulong roleId, CancellationToken ct = default)` - Removes a role from a guild member.
- `Task RemoveTimeoutMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Removes a timeout from a guild member.
- `Task RemoveTimeoutMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)`
- `Task<IEnumerable<DiscordMember>> SearchMembersAsync(ulong guildId, string query, int limit = 100, CancellationToken ct = default)` - Finds members whose username or nickname starts with the query.
- `Task<IEnumerable<DiscordMessage>> SearchMessagesAsync(ulong guildId, string content, int limit = 25, CancellationToken ct = default)` - Searches a guild's messages.
- `Task<DiscordMessage?> SendAttachmentAsync(DiscordChannel channel, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a message with a single file attachment to the specified channel.
- `Task<DiscordMessage?> SendAttachmentAsync(string channelId, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a message with a single file attachment to the specified channel.
- `Task<DiscordMessage?> SendAttachmentAsync(ulong channelId, string content, string fileName, ReadOnlyMemory<byte> data, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a message with a single file attachment to the specified channel.
- `Task<DiscordMessage?> SendDMAsync(string userId, string content, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a direct message to a user by creating a DM channel and sending a message.
- `Task<DiscordMessage?> SendDMAsync(ulong userId, string content, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a direct message to a user by creating a DM channel and sending a message.
- `Task<DiscordMessage?> SendMessageAsync(DiscordChannel channel, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(DiscordChannel channel, string content, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a simple text message to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(string channelId, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(string channelId, string content, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a simple text message to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(ulong channelId, MessageBuilder builder, CancellationToken ct = default)` - Sends a message using a MessageBuilder to the specified channel.
- `Task<DiscordMessage?> SendMessageAsync(ulong channelId, string content, EmbedBuilder? embed = default, CancellationToken ct = default)` - Sends a simple text message to the specified channel.
- `Task SetChannelPermissionAsync(string channelId, string targetId, int type, ulong allow, ulong deny, CancellationToken ct = default)` - Sets or updates a channel permission overwrite for a role or member.
- `Task TimeoutMemberAsync(string guildId, string userId, TimeSpan duration, CancellationToken ct = default)` - Timeouts a guild member for a specified duration.
- `Task TimeoutMemberAsync(ulong guildId, ulong userId, TimeSpan duration, CancellationToken ct = default)`
- `Task UnmuteMemberAsync(string guildId, string userId, CancellationToken ct = default)` - Unmutes a guild member in voice channels.
- `Task UnmuteMemberAsync(ulong guildId, ulong userId, CancellationToken ct = default)` - Unmutes a guild member in voice channels.
- `Task UnpinMessageAsync(ulong channelId, ulong messageId, CancellationToken ct = default)` - Unpins a message.

---

### DiscordFormatting

`static class`

Helper methods for Discord markdown formatting. Makes it easy for beginners to format text properly. Guide: [Getting Started](Getting-Started).

**Methods**

- `static string Bold(ReadOnlySpan<char> text)` - Makes text bold in Discord (span overload for zero-allocation formatting).
- `static string Bold(string text)` - Makes text bold in Discord.
- `static string BulletList(params string[] items)` - Creates a bulleted list.
- `static string Code(ReadOnlySpan<char> text)` - Makes text appear as inline code in Discord (span overload for zero-allocation formatting).
- `static string Code(string text)` - Makes text appear as inline code in Discord.
- `static string CodeBlock(string text, string? language = default)` - Makes text appear as a code block in Discord with optional language syntax highlighting.
- `static string Italic(ReadOnlySpan<char> text)` - Makes text italic in Discord (span overload for zero-allocation formatting).
- `static string Italic(string text)` - Makes text italic in Discord.
- `static string Link(string text, string url)` - Creates a clickable link.
- `static string MentionChannel(ReadOnlySpan<char> channelId)` - Mentions a channel by ID (span overload for zero-allocation formatting).
- `static string MentionChannel(string channelId)` - Mentions a channel by ID.
- `static string MentionRole(ReadOnlySpan<char> roleId)` - Mentions a role by ID (span overload for zero-allocation formatting).
- `static string MentionRole(string roleId)` - Mentions a role by ID.
- `static string MentionUser(ReadOnlySpan<char> userId)` - Mentions a user by ID (span overload for zero-allocation formatting).
- `static string MentionUser(string userId)` - Mentions a user by ID.
- `static string NumberedList(params string[] items)` - Creates a numbered list.
- `static string Quote(ReadOnlySpan<char> text)` - Creates a Discord quote/blockquote (span overload for zero-allocation formatting).
- `static string Quote(string text)` - Creates a Discord quote/blockquote.
- `static string Spoiler(ReadOnlySpan<char> text)` - Creates a spoiler (hidden until clicked) (span overload for zero-allocation formatting).
- `static string Spoiler(string text)` - Creates a spoiler (hidden until clicked).
- `static string Strikethrough(ReadOnlySpan<char> text)` - Makes text strikethrough in Discord (span overload for zero-allocation formatting).
- `static string Strikethrough(string text)` - Makes text strikethrough in Discord.
- `static string Timestamp(DateTimeOffset time, TimestampStyle style = ShortDateTime)` - Formats a Discord timestamp that shows in user's local time.
- `static string Timestamp(long unixSeconds, TimestampStyle style = ShortDateTime)` - Formats a Discord timestamp that shows in user's local time (span-optimized overload).
- `static string Underline(ReadOnlySpan<char> text)` - Makes text underlined in Discord (span overload for zero-allocation formatting).
- `static string Underline(string text)` - Makes text underlined in Discord.

---

### TimestampStyle

`enum`

Discord timestamp formatting styles. Guide: [Getting Started](Getting-Started).

- `ShortTime = 116` - 16:20
- `LongTime = 84` - 16:20:30
- `ShortDate = 100` - 20/04/2021
- `LongDate = 68` - 20 April 2021
- `ShortDateTime = 102` - 20 April 2021 16:20
- `LongDateTime = 70` - Tuesday, 20 April 2021 16:20
- `Relative = 82` - 2 months ago

---

### MessagingExtensions

`static class`

Extension methods for easy messaging via Channels. Guide: [Getting Started](Getting-Started).

**Methods**

- `static Task SendMessageAsync(this DiscordChannel channel, IDiscordBot bot, string content, CancellationToken ct = default)` - Sends a message to this channel. Requires access to the bot instance.

---

### LogLevel

`enum`

How serious a log message is, from `Trace` to `Critical`. Guide: [Bot Options Reference](Bot-Options-Reference).

Values: `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical`.

---

### LogMessage

`sealed class` : `IEquatable<LogMessage>`

One log entry: time, level, text and the exception, if any. Guide: [Getting Started](Getting-Started).

**Constructors**

- `LogMessage(DateTimeOffset Timestamp, LogLevel Level, string Message, Exception? Exception = default)`

**Properties**

- `Exception? Exception { get; init; }`
- `LogLevel Level { get; init; }`
- `string Message { get; init; }`
- `DateTimeOffset Timestamp { get; init; }`

---

### NativeLogger

`sealed class`

The library's logger. Messages at or above the minimum level go to the method you give it, and to its `Logged` event. Guide: [Bot Options Reference](Bot-Options-Reference).

**Constructors**

- `NativeLogger()` - Creates a logger with the most verbose minimum level and no external sink.
- `NativeLogger(LogLevel minimumLevel, Action<LogMessage>? sink = default)` - Creates a logger with the given minimum level and optional sink callback.

**Events**

- `EventHandler<LogMessage>? Logged`

**Methods**

- `void Log(LogLevel level, string message, Exception? exception = default)` - Writes a log message if the level meets the configured minimum. Never throws: a Logged handler or the sink that throws is skipped, and the others still get the message.

---

### BotActivity

`sealed class`

The activity shown in the bot's status. Create one with `BotActivity.Game(...)`, `Watching(...)` and the other helpers. Guide: [Presence](Presence).

**Constructors**

- `BotActivity(string name, ActivityType type, string? url = default)`

**Properties**

- `string name { get; set; }`
- `int type { get; set; }`
- `string? url { get; set; }`

**Methods**

- `static BotActivity Competing(string name)`
- `static BotActivity Game(string name)`
- `static BotActivity Listening(string name)`
- `static BotActivity Streaming(string name, string url)`
- `static BotActivity Watching(string name)`

---

### ActivityType

`enum`

The kind of activity the bot's status shows (playing, streaming, listening, watching, competing). Guide: [Getting Started](Getting-Started).

- `Game = 0`
- `Streaming = 1`
- `Listening = 2`
- `Watching = 3`
- `Competing = 5` - Activity type 4 (Custom) is not settable by bots; Discord assigns this internally.

---

### PresenceStatus

`enum`

Whether the bot shows as online, idle, do not disturb or invisible. Guide: [Presence](Presence).

Values: `Online`, `Idle`, `DoNotDisturb`, `Invisible`.

---

### ObservableConcurrentDictionary\<TKey, TValue>

`sealed class` : `INotifyCollectionChanged`, `INotifyPropertyChanged`, `IReadOnlyDictionary<TKey`, `TValue>`

Thread-safe observable wrapper around ConcurrentDictionary that supports UI binding and batch operations to prevent UI thrashing on large updates. Guide: [Getting Started](Getting-Started).

**Constructors**

- `ObservableConcurrentDictionary(SynchronizationContext? synchronizationContext)`
- `ObservableConcurrentDictionary(IEqualityComparer<TKey> comparer)`
- `ObservableConcurrentDictionary(IEqualityComparer<TKey> comparer, SynchronizationContext? synchronizationContext)`

**Properties**

- `int Count { get; }` - Gets the number of key/value pairs in the dictionary.
- `TValue? this[TKey key] { get; set; }` - Gets or sets the value associated with the specified key. Setting a value will raise change notifications.
- `IEnumerable<TKey> Keys { get; }` - Gets all keys in the dictionary.
- `IEnumerable<TValue?> Values { get; }` - Gets all values in the dictionary.

**Events**

- `NotifyCollectionChangedEventHandler? CollectionChanged`
- `PropertyChangedEventHandler? PropertyChanged`

**Methods**

- `TValue? AddOrUpdate(TKey key, Func<TKey, TValue?> addValueFactory, Func<TKey, TValue?, TValue?> updateValueFactory)` - Adds a key/value pair if the key does not exist, or updates it if it does. Returns the new value.
- `TValue? AddOrUpdate(TKey key, TValue? addValue, Func<TKey, TValue?, TValue?> updateValueFactory)` - Adds a key/value pair if the key does not exist, or updates it if it does. Returns the new value.
- `void AddOrUpdateRange(IEnumerable<KeyValuePair<TKey, TValue?>> items)` - Adds or updates multiple key/value pairs in a single batch operation. Only one collection change notification is raised after all items are processed.
- `void BeginBatchUpdate()` - Begins a batch update operation. Collection change notifications are suppressed until EndBatchUpdate() is called.
- `void Clear()` - Clears all items from the dictionary.
- `bool ContainsKey(TKey key)` - Determines whether the dictionary contains the specified key.
- `void EndBatchUpdate()` - Ends a batch update operation. If this was the outermost batch operation, a single Reset notification is raised if any changes occurred.
- `IEnumerator<KeyValuePair<TKey, TValue?>> GetEnumerator()`
- `TValue? GetOrAdd(TKey key, Func<TKey, TValue?> valueFactory)` - Gets the value associated with the specified key, or adds it using the factory if not found.
- `TValue? GetOrAdd(TKey key, TValue? value)` - Gets the value associated with the specified key, or adds it if not found.
- `void RemoveRange(IEnumerable<TKey> keys)` - Removes multiple keys in a single batch operation. Only one collection change notification is raised after all items are processed.
- `void ReplaceAll(IEnumerable<KeyValuePair<TKey, TValue?>> items)` - Clears the dictionary and replaces it with new items in a single batch operation.
- `bool TryAdd(TKey key, TValue? value)` - Attempts to add the specified key and value.
- `bool TryGetValue(TKey key, out TValue value)` - Attempts to get the value associated with the specified key.
- `bool TryRemove(TKey key, out TValue value)` - Attempts to remove the value with the specified key.

---

### ObservableConcurrentList\<T>

`sealed class` : `INotifyCollectionChanged`, `INotifyPropertyChanged`, `IReadOnlyList<T>`, `IDisposable`

Thread-safe observable list that supports UI binding and batch operations. Uses ReaderWriterLockSlim for efficient concurrent reads. Guide: [Getting Started](Getting-Started).

**Constructors**

- `ObservableConcurrentList(SynchronizationContext? synchronizationContext)`
- `ObservableConcurrentList(int capacity)`
- `ObservableConcurrentList(int capacity, SynchronizationContext? synchronizationContext)`

**Properties**

- `int Count { get; }` - Gets the number of items in the list.
- `T? this[int index] { get; }` - Gets the item at the specified index.

**Events**

- `NotifyCollectionChangedEventHandler? CollectionChanged`
- `PropertyChangedEventHandler? PropertyChanged`

**Methods**

- `void Add(T? item)` - Adds an item to the end of the list.
- `bool AddOrUpdate(Predicate<T?> match, T? newItem)` - Atomically checks for existence using the predicate and either updates the existing item or adds the new item.
- `void AddRange(IEnumerable<T?> items)` - Adds multiple items to the list in a single batch operation. Only one collection change notification is raised after all items are added.
- `void BeginBatchUpdate()` - Begins a batch update operation. Collection change notifications are suppressed until EndBatchUpdate() is called.
- `void Clear()` - Clears all items from the list.
- `bool Contains(T? item)` - Determines whether the list contains the specified item.
- `void Dispose()`
- `void EndBatchUpdate()` - Ends a batch update operation. If this was the outermost batch operation, a single Reset notification is raised if any changes occurred.
- `int FindIndex(Func<T?, bool> predicate)` - Finds the index of the first item that matches the predicate. Returns -1 if no match is found.
- `T? FirstOrDefault(Func<T?, bool> predicate)` - Returns the first item that matches the predicate, or default if not found.
- `IEnumerator<T?> GetEnumerator()`
- `bool Remove(Predicate<T?> match)` - Removes the first item matching the predicate atomically under a write lock. Returns true if an item was removed, false if no match was found.
- `bool Remove(T? item)` - Removes the first occurrence of the specified item. Returns true if the item was found and removed.
- `void RemoveAt(int index)` - Removes the item at the specified index.
- `void RemoveRange(IEnumerable<T?> items)` - Removes multiple items in a single batch operation. Only one collection change notification is raised after all items are removed.
- `void ReplaceAll(IEnumerable<T?> items)` - Clears the list and replaces it with new items in a single batch operation. Only one collection change notification is raised after completion.
- `T?[] ToArray()` - Copies the list to a new array.
- `bool Update(Func<T?, bool> predicate, T? newValue)` - Updates an item at the specified index found by a predicate. Returns true if an item was found and updated.

---
