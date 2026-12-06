# Entities: messages, emojis, invites and polls

Messages and the objects that go with them: attachments, reactions, emojis, stickers, polls, invites, webhooks and bans.

Part of the [API Reference](API-Reference). Guides: [Entities](Entities), [Embeds](Embeds).

### DiscordMessage

`sealed class` : `IEquatable<DiscordMessage>`

Represents a Discord message. Guide: [Messages](Entity-Messages).

**Properties**

- `Attachment[]? Attachments { get; init; }`
- `DiscordUser Author { get; init; }`
- `ulong ChannelId { get; init; }`
- `string Content { get; init; }`
- `DateTimeOffset? Edited_Timestamp { get; init; }`
- `Embed[]? Embeds { get; init; }`
- `ulong? GuildId { get; init; }`
- `ulong Id { get; init; }`
- `bool Mention_Everyone { get; init; }`
- `ulong[]? Mention_Roles { get; init; }`
- `DiscordUser[]? Mentions { get; init; }`
- `bool Pinned { get; init; }`
- `DiscordPoll? Poll { get; init; }` - The poll on this message, if any. Messages fetched through REST include this.
- `Reaction[]? Reactions { get; init; }`
- `DateTimeOffset? Timestamp { get; init; }`
- `bool Tts { get; init; }`
- `int Type { get; init; }`

**Methods**

- `Task<DiscordChannel?> CreateThreadAsync(string name, int? autoArchiveMinutes = default, CancellationToken ct = default)` - Starts a thread from this message.
- `Task DeleteAsync(CancellationToken ct = default)` - Deletes this message.
- `Task<DiscordMessage?> EndPollAsync(CancellationToken ct = default)` - Ends this message's poll early and returns the updated message.
- `Task<DiscordMessage?> ForwardAsync(ulong toChannelId, CancellationToken ct = default)` - Forwards this message to another channel. The bot must be able to read the message.
- `Task<IEnumerable<DiscordUser>> GetPollVotersAsync(int answerId, CancellationToken ct = default)` - Gets everyone who voted for a poll answer.
- `Task PinAsync(CancellationToken ct = default)` - Pins this message in its channel.
- `Task UnpinAsync(CancellationToken ct = default)` - Unpins this message from its channel.

---

### DiscordMessage.MessageType

`static class`

Message type constants. Guide: [Messages](Entity-Messages).

**Fields and constants**

- `const int AutoModerationAction = 24`
- `const int Call = 3`
- `const int ChannelFollowAdd = 12`
- `const int ChannelIconChange = 5`
- `const int ChannelNameChange = 4`
- `const int ChannelPinnedMessage = 6`
- `const int ChatInputCommand = 20`
- `const int ContextMenuCommand = 23`
- `const int Default = 0`
- `const int GuildBoost = 8`
- `const int GuildBoostTier1 = 9`
- `const int GuildBoostTier2 = 10`
- `const int GuildBoostTier3 = 11`
- `const int GuildDiscoveryDisqualified = 14`
- `const int GuildDiscoveryRequalified = 15`
- `const int RecipientAdd = 1`
- `const int RecipientRemove = 2`
- `const int Reply = 19`
- `const int ThreadStarterMessage = 21`
- `const int UserJoin = 7`

---

### Attachment

`sealed class` : `IEquatable<Attachment>`

Represents a message attachment (file, image, etc.). Guide: [Modals](Modals).

**Properties**

- `string? Content_Type { get; init; }`
- `string? Description { get; init; }`
- `bool? Ephemeral { get; init; }`
- `string Filename { get; init; }`
- `int? Height { get; init; }`
- `string Id { get; init; }`
- `string? Proxy_Url { get; init; }`
- `int Size { get; init; }`
- `string Url { get; init; }`
- `int? Width { get; init; }`

---

### Reaction

`sealed class` : `IEquatable<Reaction>`

Represents a reaction on a message. Guide: [Entities](Entities).

**Properties**

- `int Count { get; init; }`
- `DiscordEmoji Emoji { get; init; }`
- `bool Me { get; init; }`

---

### DiscordEmoji

`sealed class` : `IEquatable<DiscordEmoji>`

Represents a Discord emoji (custom or standard Unicode emoji). Guide: [Entities](Entities).

**Properties**

- `bool? Animated { get; init; }` - Whether this emoji is animated
- `bool? Available { get; init; }` - Whether this emoji can be used (may be false due to loss of Server Boosts)
- `string? Id { get; init; }` - Emoji ID (null for standard Unicode emoji)
- `bool IsCustom { get; }` - Returns true if this is a custom emoji (has an ID)
- `bool IsUnicode { get; }` - Returns true if this is a standard Unicode emoji (no ID)
- `bool? Managed { get; init; }` - Whether this emoji is managed by an integration
- `string? Name { get; init; }` - Emoji name (or Unicode character for standard emoji)
- `bool? Require_Colons { get; init; }` - Whether this emoji must be wrapped in colons
- `string[]? Roles { get; init; }` - Roles allowed to use this emoji (for custom emoji)
- `DiscordUser? User { get; init; }` - User that created this emoji

**Methods**

- `static DiscordEmoji Custom(string name, string id, bool animated = false)` - Creates an Emoji from a custom emoji ID and name.
- `string GetReactionFormat()` - Gets the reaction format for API calls. For Unicode: "👍" For custom: "emoji_name:emoji_id"
- `static DiscordEmoji Unicode(string unicodeCharacter)` - Creates an Emoji from a Unicode character.

---

### DiscordSticker

`sealed class` : `IEquatable<DiscordSticker>`

A sticker, from Discord or from a server. Guide: [Entities](Entities).

**Properties**

- `string? Asset { get; init; }`
- `bool? Available { get; init; }`
- `string? Description { get; init; }`
- `int? Format_Type { get; init; }`
- `string? Guild_Id { get; init; }`
- `string Id { get; init; }`
- `string Name { get; init; }`
- `string? Pack_Id { get; init; }`
- `int? Sort_Value { get; init; }`
- `string? Tags { get; init; }`
- `int? Type { get; init; }`
- `DiscordUser? User { get; init; }`

---

### DiscordPoll

`sealed class` : `IEquatable<DiscordPoll>`

A poll attached to a message. Guide: [Entities](Entities).

**Properties**

- `bool Allow_Multiselect { get; init; }`
- `PollAnswer[] Answers { get; init; }`
- `DateTimeOffset? Expiry { get; init; }` - When the poll ends.
- `PollMedia Question { get; init; }`
- `PollResults? Results { get; init; }` - Vote counts. Null when Discord didn't include them, which means unknown rather than no votes.

---

### PollAnswer

`sealed class` : `IEquatable<PollAnswer>`

One answer in a poll. Guide: [Entities](Entities).

**Properties**

- `int Answer_Id { get; init; }`
- `PollMedia Poll_Media { get; init; }`

---

### PollAnswerCount

`sealed class` : `IEquatable<PollAnswerCount>`

The vote count for one poll answer. Guide: [Entities](Entities).

**Properties**

- `int Count { get; init; }`
- `int Id { get; init; }` - The answer's `Answer_Id`.
- `bool Me_Voted { get; init; }`

---

### PollMedia

`sealed class` : `IEquatable<PollMedia>`

The text and optional emoji of a poll question or answer. Guide: [Entities](Entities).

**Properties**

- `DiscordEmoji? Emoji { get; init; }`
- `string? Text { get; init; }`

---

### PollResults

`sealed class` : `IEquatable<PollResults>`

Vote counts for a poll. Guide: [Entities](Entities).

**Properties**

- `PollAnswerCount[] Answer_Counts { get; init; }` - Counts per answer. An answer with no entry has no votes.
- `bool Is_Finalized { get; init; }` - True once Discord has finished the final count, after the poll ends.

---

### DiscordInvite

`sealed class` : `IEquatable<DiscordInvite>`

An invite to a server channel. Guide: [Entities](Entities).

**Properties**

- `int? Approximate_Member_Count { get; init; }`
- `int? Approximate_Presence_Count { get; init; }`
- `DiscordChannel? Channel { get; init; }`
- `string Code { get; init; }`
- `DateTimeOffset? Expires_At { get; init; }`
- `DiscordGuild? Guild { get; init; }`
- `DiscordUser? Inviter { get; init; }`
- `int? Target_Type { get; init; }`
- `DiscordUser? Target_User { get; init; }`

---

### DiscordBan

`sealed class` : `IEquatable<DiscordBan>`

Represents a Discord guild ban. Contains information about a banned user and the reason for the ban. Guide: [Moderation](Moderation).

**Properties**

- `string? reason { get; init; }` - The reason for the ban (0-512 characters, or null if no reason provided).
- `DiscordUser user { get; init; }` - The banned user.

---

### DiscordWebhook

`sealed class` : `IEquatable<DiscordWebhook>`

A webhook. `Token` and `Url` let anyone who holds them post to the webhook, so `ToString` (and so a log line or a debugger view built from it) leaves both out. Guide: [Entities](Entities).

**Properties**

- `string? Application_Id { get; init; }`
- `string? Avatar { get; init; }`
- `string Channel_Id { get; init; }`
- `string? Guild_Id { get; init; }`
- `string Id { get; init; }`
- `string? Name { get; init; }`
- `string? Token { get; init; }`
- `int? Type { get; init; }`
- `string? Url { get; init; }`
- `DiscordUser? User { get; init; }`

---

### RawRestResponse

`sealed class` : `IEquatable<RawRestResponse>`

The reply to a raw REST call: the status code and the body as Discord sent it. Error statuses are returned, not thrown, so a proxy can pass them on. 429s are waited out and retried before this is returned. Guide: [Raw REST Calls](Raw-REST-Calls).

**Properties**

- `byte[] Body { get; init; }` - The body bytes, usually UTF-8 JSON. Empty for 204 No Content.
- `string? ContentType { get; init; }` - The body's media type, for example application/json, or null when there is none.
- `int StatusCode { get; init; }`

---

### ServerProfileUpdate

`sealed class`

Changes to how the bot looks in one server: its nickname, avatar, banner and bio there. Guide: [Entities](Entities).

**Methods**

- `ServerProfileUpdate ClearAvatar()` - Removes the avatar set for this server, so the global one shows.
- `ServerProfileUpdate ClearBanner()` - Removes the banner set for this server.
- `ServerProfileUpdate WithAvatar(byte[] image, string mimeType)` - Sets the avatar in this server from image bytes, such as a PNG, with its type, such as "image/png".
- `ServerProfileUpdate WithBanner(byte[] image, string mimeType)` - Sets the banner in this server from image bytes, with its type, such as "image/png".
- `ServerProfileUpdate WithBio(string? bio)` - Sets the bio shown in this server; null removes it.
- `ServerProfileUpdate WithNickname(string? nickname)` - Sets the nickname in this server; null removes it, so the username shows.

---
