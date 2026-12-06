# Messages, embeds and colors

The builders and models for what the bot sends: messages, embeds and colors.

Part of the [API Reference](API-Reference). Guides: [Embeds](Embeds), [Examples](Examples).

### MessageBuilder

`sealed class`

Simple builder for creating Discord messages with content, embeds, and components. Guide: [Layout Messages](Layout-Messages).

**Properties**

- `string? Content { get; }` - Gets the message content text.

**Methods**

- `MessageBuilder AddFile(string fileName, MemoryStream stream)` - Adds a file attachment from a MemoryStream.
- `MessageBuilder AddFile(string fileName, ReadOnlyMemory<byte> data)` - Adds a file attachment from ReadOnlyMemory.
- `MessageBuilder AddFile(string fileName, Stream stream)` - Adds a file attachment from a Stream (reads entire stream into memory).
- `MessageBuilder AddFile(string fileName, byte[] data)` - Adds a file attachment from a byte array.
- `Task<MessageBuilder> AddFileAsync(string fileName, Stream stream, CancellationToken ct = default)` - Adds a file attachment from a Stream asynchronously (reads entire stream into memory).
- `MessageBuilder Clear()` - Clears all message content.
- `MessageBuilder WithAppliedTags(params string[] tags)` - Adds applied tags for a forum post.
- `MessageBuilder WithButton(string label, string customId, int style = 1)` - Adds a button to the message.
- `MessageBuilder WithButtons(params Button[] buttons)` - Adds multiple buttons to the message.
- `MessageBuilder WithComponents(params IComponent[] components)` - Adds components to the message.
- `MessageBuilder WithContainer(params IComponent[] components)` - Adds a box that groups components, with an optional accent color.
- `MessageBuilder WithContent(string content)` - Sets the message text content.
- `MessageBuilder WithEmbed(EmbedBuilder embed)` - Adds an embed to the message.
- `MessageBuilder WithEmbeds(params EmbedBuilder[] embeds)` - Adds multiple embeds to the message (up to 10).
- `MessageBuilder WithEveryoneMention()` - Enables @everyone mentions.
- `MessageBuilder WithForumPost(string threadName, params string[] appliedTags)` - Creates this message as a forum post with a thread name. Send it to a forum or media channel.
- `MessageBuilder WithGallery(params string[] urls)` - Adds a gallery of 1 to 10 images or videos.
- `MessageBuilder WithLinkButton(string label, string url)` - Adds a link button to the message.
- `MessageBuilder WithMention(MentionBuilder mentionBuilder)` - Sets mention behavior using a MentionBuilder.
- `MessageBuilder WithNoMentions()` - Disables all mentions.
- `MessageBuilder WithPoll(PollBuilder poll)` - Adds a poll with custom settings.
- `MessageBuilder WithPoll(string question, params string[] answers)` - Adds a poll that runs for Discord's default of 24 hours.
- `MessageBuilder WithReply(string messageId, bool failIfNotExists = true)` - Sets this message as a reply to another message.
- `MessageBuilder WithSection(string text, IComponent accessory)` - Adds text with a button or thumbnail beside it.
- `MessageBuilder WithSelect(string customId, params SelectOption[] options)` - Adds a string select menu to the message.
- `MessageBuilder WithSeparator(bool divider = true, bool largeSpacing = false)` - Adds space between components, with an optional divider line.
- `MessageBuilder WithText(string markdown)` - Adds a block of markdown text to a layout message.

---

### EmbedBuilder

`sealed class`

Fluent helper for building Discord embeds. Guide: [Embeds](Embeds).

**Properties**

- `ValueTuple<string, string, string>? Author { get; }` - Author section (name, url, icon).
- `DiscordColor? Color { get; }` - Color of the embed sidebar.
- `string? Description { get; }` - The embed description (4096 chars max).
- `List<ValueTuple<string, string, bool>> Fields { get; }` - Embed fields.
- `ValueTuple<string, string>? Footer { get; }` - Footer text and optional icon.
- `int? ImageHeight { get; }` - Main image height.
- `string? ImageUrl { get; }` - Main image URL.
- `int? ImageWidth { get; }` - Main image width.
- `int? ThumbnailHeight { get; }` - Thumbnail height.
- `string? ThumbnailUrl { get; }` - Thumbnail image URL.
- `int? ThumbnailWidth { get; }` - Thumbnail width.
- `DateTimeOffset? Timestamp { get; }` - Optional timestamp shown under the embed.
- `string? Title { get; }` - The embed title (256 chars max).
- `string? Url { get; }` - Optional URL that the title links to.

**Methods**

- `EmbedBuilder AddField(string name, string value, bool inline = false)` - Adds a field.
- `EmbedBuilder AddFields(IEnumerable<ValueTuple<string, string, bool>> fields)` - Adds multiple fields.
- `EmbedBuilder ClearAuthor()` - Clears the author.
- `EmbedBuilder ClearFields()` - Clears all fields.
- `EmbedBuilder ClearFooter()` - Clears the footer.
- `EmbedBuilder ClearImage()` - Clears the image.
- `EmbedBuilder ClearThumbnail()` - Clears the thumbnail.
- `EmbedBuilder ClearTimestamp()` - Clears the timestamp.
- `EmbedBuilder WithAuthor(string name, string? url = default, string? iconUrl = default)` - Sets author with optional URL and icon.
- `EmbedBuilder WithColor(DiscordColor color)` - Sets the embed color.
- `EmbedBuilder WithDescription(string description)` - Sets the description.
- `EmbedBuilder WithFooter(string text, string? iconUrl = default)` - Sets footer text and optional icon.
- `EmbedBuilder WithImage(string url, int? width = default, int? height = default)` - Sets a main image URL with optional width and height.
- `EmbedBuilder WithThumbnail(string url, int? width = default, int? height = default)` - Sets a thumbnail image URL with optional width and height.
- `EmbedBuilder WithTimestamp(DateTimeOffset timestamp)` - Sets the timestamp displayed by Discord.
- `EmbedBuilder WithTitle(string title)` - Sets the title.
- `EmbedBuilder WithUrl(string url)` - Sets the URL (title becomes a link).

---

### EmbedPresets

`static class`

Provides pre-configured embed templates for common use cases. Makes it easy for beginners to create good-looking embeds quickly. Guide: [Embeds](Embeds).

**Methods**

- `static EmbedBuilder Announcement(string title, string description)` - Creates an announcement embed with fuchsia color.
- `static EmbedBuilder Error(string message, string? title = default)` - Creates an error embed with red color.
- `static EmbedBuilder Help(string title, string description)` - Creates a help embed with purple color and formatted fields.
- `static EmbedBuilder Info(string message, string? title = default)` - Creates an info embed with blue color.
- `static EmbedBuilder List(string title, string items)` - Creates a simple list embed for displaying items.
- `static EmbedBuilder Loading(string message = "Loading...")` - Creates a loading/pending embed with Discord's blurple color.
- `static EmbedBuilder Quote(string text, string author)` - Creates a quote/message embed with grey color.
- `static EmbedBuilder ServerInfo(string serverName, string? iconUrl = default)` - Creates a server/guild info embed with Discord green.
- `static EmbedBuilder Success(string message, string? title = default)` - Creates a success embed with green color.
- `static EmbedBuilder UserProfile(string username, string? avatarUrl = default)` - Creates a user profile embed with teal color.
- `static EmbedBuilder Warning(string message, string? title = default)` - Creates a warning embed with yellow/orange color.

---

### DiscordColor

`readonly struct`

Represents a Discord embed color. Guide: [Embeds](Embeds).

**Constructors**

- `DiscordColor(int value)`

**Fields and constants**

- `int Value`

**Methods**

- `static DiscordColor FromHex(ReadOnlySpan<char> hex)` - Creates a color from a hex string span (zero-allocation). Supports formats: "#RRGGBB", "0xRRGGBB", "RRGGBB", and shorthand "#RGB".
- `static DiscordColor FromHex(string hex)` - Creates a color from a hex string. Supports formats: "#RRGGBB", "0xRRGGBB", "RRGGBB", and shorthand "#RGB".
- `static DiscordColor FromRgb(byte r, byte g, byte b)`
- `static DiscordColor FromRgb(int r, int g, int b)` - Creates a color from RGB component values (0-255).
- `implicit operator DiscordColor(int value)`
- `implicit operator int(DiscordColor color)`
- `static bool TryFromHex(string? hex, out DiscordColor color)` - Attempts to parse a hex color string into a DiscordColor.

**Named values** (static properties): `Default`, `Blue`, `Green`, `Red`, `Yellow`, `Orange`, `Purple`, `Teal`, `Grey`, `Blurple`, `OldBlurple`, `DiscordGreen`, `DiscordYellow`, `Fuchsia`, `DiscordRed`, `NotQuiteBlack`, `DarkButNotBlack`, `White`, `Black`, `DiscordBlue`, `MicrosoftBlue`, `MicrosoftNavy`, `MicrosoftTeal`, `MicrosoftGreen`, `MicrosoftLightGreen`, `MicrosoftLime`, `MicrosoftYellow`, `MicrosoftOrange`, `MicrosoftRed`, `MicrosoftMagenta`, `MicrosoftPink`, `MicrosoftPurple`, `MicrosoftCyan`, `MicrosoftSteel`, `MicrosoftGold`, `MicrosoftBlack`, `MicrosoftWhite`, `MicrosoftDarkGray`, `MicrosoftGray`, `MicrosoftLightGray`, `AliceBlue`, `AntiqueWhite`, `Aqua`, `Aquamarine`, `Azure`, `Beige`, `Bisque`, `BlanchedAlmond`, `BlueViolet`, `Brown`, `BurlyWood`, `CadetBlue`, `Chartreuse`, `Chocolate`, `Coral`, `CornflowerBlue`, `Cornsilk`, `Crimson`, `Cyan`, `DarkBlue`, `DarkCyan`, `DarkGoldenrod`, `DarkGray`, `DarkGreen`, `DarkKhaki`, `DarkMagenta`, `DarkOliveGreen`, `DarkOrange`, `DarkOrchid`, `DarkRed`, `DarkSalmon`, `DarkSeaGreen`, `DarkSlateBlue`, `DarkSlateGray`, `DarkTurquoise`, `DarkViolet`, `DeepPink`, `DeepSkyBlue`, `DimGray`, `DodgerBlue`, `Firebrick`, `FloralWhite`, `ForestGreen`, `Gainsboro`, `GhostWhite`, `Gold`, `Goldenrod`, `GreenYellow`, `Honeydew`, `HotPink`, `IndianRed`, `Indigo`, `Ivory`, `Khaki`, `Lavender`, `LavenderBlush`, `LawnGreen`, `LemonChiffon`, `LightBlue`, `LightCoral`, `LightCyan`, `LightGoldenrodYellow`, `LightGray`, `LightGreen`, `LightPink`, `LightSalmon`, `LightSeaGreen`, `LightSkyBlue`, `LightSlateGray`, `LightSteelBlue`, `LightYellow`, `Lime`, `LimeGreen`, `Linen`, `Magenta`, `Maroon`, `MediumAquamarine`, `MediumBlue`, `MediumOrchid`, `MediumPurple`, `MediumSeaGreen`, `MediumSlateBlue`, `MediumSpringGreen`, `MediumTurquoise`, `MediumVioletRed`, `MidnightBlue`, `MintCream`, `MistyRose`, `Moccasin`, `NavajoWhite`, `Navy`, `OldLace`, `Olive`, `OliveDrab`, `OrangeRed`, `Orchid`, `PaleGoldenrod`, `PaleGreen`, `PaleTurquoise`, `PaleVioletRed`, `PapayaWhip`, `PeachPuff`, `Peru`, `Pink`, `Plum`, `PowderBlue`, `RosyBrown`, `RoyalBlue`, `SaddleBrown`, `Salmon`, `SandyBrown`, `SeaGreen`, `SeaShell`, `Sienna`, `Silver`, `SkyBlue`, `SlateBlue`, `SlateGray`, `Snow`, `SpringGreen`, `SteelBlue`, `Tan`, `Thistle`, `Tomato`, `Turquoise`, `Violet`, `Wheat`, `WhiteSmoke`, `YellowGreen`.

---

### Embed

`sealed class`

Public Embed model that can be passed to any API. You can also use `EmbedBuilder`. Guide: [Embeds](Embeds).

**Properties**

- `EmbedAuthor? author { get; set; }`
- `int? color { get; set; }`
- `string? description { get; set; }`
- `EmbedField[]? fields { get; set; }`
- `EmbedFooter? footer { get; set; }`
- `EmbedImage? image { get; set; }`
- `EmbedThumbnail? thumbnail { get; set; }`
- `DateTimeOffset? timestamp { get; set; }`
- `string? title { get; set; }`
- `string? url { get; set; }`

---

### EmbedAuthor

`sealed class`

The author line at the top of an embed. Guide: [Embeds](Embeds).

**Properties**

- `string? icon_url { get; set; }`
- `string? name { get; set; }`
- `string? url { get; set; }`

---

### EmbedField

`sealed class`

One name and value field of an embed. Guide: [Embeds](Embeds).

**Properties**

- `bool? inline { get; set; }`
- `string? name { get; set; }`
- `string? value { get; set; }`

---

### EmbedFooter

`sealed class`

The footer text of an embed. Guide: [Embeds](Embeds).

**Properties**

- `string? icon_url { get; set; }`
- `string? text { get; set; }`

---

### EmbedImage

`sealed class`

The large image of an embed. Guide: [Embeds](Embeds).

**Properties**

- `int? height { get; set; }`
- `string? url { get; set; }`
- `int? width { get; set; }`

---

### EmbedThumbnail

`sealed class`

The small image in the corner of an embed. Guide: [Embeds](Embeds).

**Properties**

- `int? height { get; set; }`
- `string? url { get; set; }`
- `int? width { get; set; }`

---

### MessageReference

`sealed class`

Marks a message as a reply to, or a forward of, another message. Guide: [Embeds](Embeds).

**Properties**

- `string? channel_id { get; set; }`
- `bool? fail_if_not_exists { get; set; }`
- `string? guild_id { get; set; }`
- `string? message_id { get; set; }`
- `int? type { get; set; }` - 0 for a reply, 1 for a forward.

---

### MessagePayload

`sealed class`

Strongly-typed message payload for Discord API requests. Used by MessageBuilder to create AoT-compatible message objects without reflection. Guide: [Embeds](Embeds).

**Properties**

- `AllowedMentionsPayload? allowed_mentions { get; set; }`
- `string[]? applied_tags { get; set; }`
- `AttachmentReference[]? attachments { get; set; }`
- `IComponent[]? components { get; set; }`
- `string? content { get; set; }`
- `Embed[]? embeds { get; set; }`
- `int? flags { get; set; }` - Message flags the builder needs, such as the Components V2 flag.
- `MessageReference? message_reference { get; set; }`
- `PollRequest? poll { get; set; }`
- `string? thread_name { get; set; }`

---

### AllowedMentionsPayload

`sealed class`

Which kinds of mentions in a message are allowed to ping. Guide: [Embeds](Embeds).

**Constructors**

- `AllowedMentionsPayload(string[] parse)`

**Properties**

- `string[] parse { get; }`

---

### AttachmentReference

`sealed class`

Points to a file uploaded with the message, by its number and file name. Guide: [Embeds](Embeds).

**Constructors**

- `AttachmentReference(int id, string filename)`

**Properties**

- `string filename { get; }`
- `int id { get; }`

---

### MentionBuilder

`sealed class`

Builder for creating Discord mention strings with proper formatting. Guide: [Embeds](Embeds).

**Methods**

- `MentionBuilder AddChannel(string channelId)` - Adds a channel mention.
- `MentionBuilder AddChannel(ulong channelId)` - Adds a channel mention.
- `MentionBuilder AddEveryone()` - Adds @everyone mention.
- `MentionBuilder AddHere()` - Adds @here mention.
- `MentionBuilder AddRole(string roleId)` - Adds a role mention.
- `MentionBuilder AddRole(ulong roleId)` - Adds a role mention.
- `MentionBuilder AddUser(string userId)` - Adds a user mention.
- `MentionBuilder AddUser(ulong userId)` - Adds a user mention.
- `string BuildMentionString()` - Builds the mention string.
- `MentionBuilder DisableAll()` - Disables all mentions.
- `MentionBuilder DisableEveryone()` - Disables @everyone and @here mentions.
- `MentionBuilder DisableRoles()` - Disables role mentions.
- `MentionBuilder DisableUsers()` - Disables user mentions.
- `static MentionBuilder Everyone()` - Creates a builder that mentions everyone.
- `static MentionBuilder Here()` - Creates a builder that mentions here.
- `static MentionBuilder None()` - Creates a builder with all mentions disabled.
- `static MentionBuilder Role(string roleId)` - Creates a builder that mentions a role.
- `static MentionBuilder Role(ulong roleId)` - Creates a builder that mentions a role.
- `static MentionBuilder User(string userId)` - Creates a builder that mentions a user.
- `static MentionBuilder User(ulong userId)` - Creates a builder that mentions a user.

---
