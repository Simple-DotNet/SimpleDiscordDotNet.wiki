# Layout and modal components

Components for layout messages (Components V2) and for the fields of a modal: containers, text, images, labels, checkboxes, radio buttons and file uploads.

Part of the [API Reference](API-Reference). Guides: [Components](Components).

### Container

`sealed class` : `IComponent`

Groups components in a box with an optional accent color. Buttons and selects are placed in rows for you. Guide: [Layout Messages](Layout-Messages).

**Constructors**

- `Container(params IComponent[] components)`

**Properties**

- `int? accent_color { get; }`
- `IComponent[] components { get; }`
- `bool? spoiler { get; }`
- `int type { get; }`

**Methods**

- `Container AsSpoiler()` - Hides the container's contents until clicked.
- `Container WithColor(DiscordColor color)` - Sets the accent color.
- `Container WithColor(int rgb)` - Sets the accent color from an RGB value such as 0x00FF00.

---

### Section

`sealed class` : `IComponent`

Text with a button or thumbnail beside it. Guide: [Layout Messages](Layout-Messages).

**Constructors**

- `Section(string text, IComponent accessory)`
- `Section(IEnumerable<string> lines, IComponent accessory)`

**Properties**

- `IComponent accessory { get; }`
- `IComponent[] components { get; }`
- `int type { get; }`

---

### TextDisplay

`sealed class` : `IComponent`

Markdown text. Guide: [Layout Messages](Layout-Messages).

**Constructors**

- `TextDisplay(string content)`

**Properties**

- `string content { get; }`
- `int type { get; }`

---

### Thumbnail

`sealed class` : `IComponent`

A small image, used as the accessory of a `Section`. Guide: [Layout Messages](Layout-Messages).

**Constructors**

- `Thumbnail(string url, string? description = default, bool spoiler = false)`

**Properties**

- `string? description { get; }`
- `MediaItem media { get; }`
- `bool? spoiler { get; }`
- `int type { get; }`

---

### MediaGallery

`sealed class` : `IComponent`

Shows 1 to 10 images or videos. Guide: [Layout Messages](Layout-Messages).

**Constructors**

- `MediaGallery(params string[] urls)`
- `MediaGallery(IEnumerable<MediaGalleryItem> items)`

**Properties**

- `MediaGalleryItem[] items { get; }`
- `int type { get; }`

---

### MediaGalleryItem

`sealed class`

One entry in a `MediaGallery`. Guide: [Components](Components).

**Constructors**

- `MediaGalleryItem(string url, string? description = default, bool spoiler = false)`

**Properties**

- `string? description { get; }`
- `MediaItem media { get; }`
- `bool? spoiler { get; }`

---

### MediaItem

`sealed class`

A link to an image, video or file. Use attachment://filename for a file on the same message. Guide: [Components](Components).

**Constructors**

- `MediaItem(string url)`

**Properties**

- `string url { get; }`

---

### Separator

`sealed class` : `IComponent`

Adds space between components, with an optional divider line. Guide: [Message Queues](Message-Queues).

**Constructors**

- `Separator(bool divider = true, bool largeSpacing = false)`

**Properties**

- `bool? divider { get; }`
- `int? spacing { get; }`
- `int type { get; }`

---

### FileComponent

`sealed class` : `IComponent`

Shows a file attached to the same message with MessageBuilder.AddFile. Guide: [Layout Messages](Layout-Messages).

**Constructors**

- `FileComponent(string fileName, bool spoiler = false)`

**Properties**

- `MediaItem file { get; }`
- `bool? spoiler { get; }`
- `int type { get; }`

---

### Label

`sealed class` : `IComponent`

Gives a modal component a label and optional description. Guide: [Modals](Modals).

**Constructors**

- `Label(string label, IComponent component, string? description = default)`

**Properties**

- `IComponent component { get; }`
- `string? description { get; }`
- `string label { get; }`
- `int type { get; }`

---

### Checkbox

`sealed class` : `IComponent`

A single yes/no checkbox for a modal. Wrap it in a `Label`. Guide: [Components](Components).

**Constructors**

- `Checkbox(string customId, bool? default = default)`

**Properties**

- `string custom_id { get; }`
- `bool? default { get; }`
- `int type { get; }`

---

### CheckboxGroup

`sealed class` : `IComponent`

A multiple-choice list of checkboxes for a modal. Wrap it in a `Label`. Guide: [Components](Components).

**Constructors**

- `CheckboxGroup(string customId, IEnumerable<ChoiceOption> options, bool? required = default, int? min = default, int? max = default)`

**Properties**

- `string custom_id { get; }`
- `int? max_values { get; }`
- `int? min_values { get; }`
- `ChoiceOption[] options { get; }`
- `bool? required { get; }`
- `int type { get; }`

---

### RadioGroup

`sealed class` : `IComponent`

A single-choice list for a modal. Wrap it in a `Label`. Guide: [Components](Components).

**Constructors**

- `RadioGroup(string customId, IEnumerable<ChoiceOption> options, bool? required = default)`

**Properties**

- `string custom_id { get; }`
- `ChoiceOption[] options { get; }`
- `bool? required { get; }`
- `int type { get; }`

---

### ChoiceOption

`sealed class`

A choice in a `RadioGroup` or `CheckboxGroup`. Guide: [Components](Components).

**Constructors**

- `ChoiceOption(string label, string value, string? description = default, bool? default = default)`

**Properties**

- `bool? default { get; }`
- `string? description { get; }`
- `string label { get; }`
- `string value { get; }`

---

### FileUpload

`sealed class` : `IComponent`

Lets the user upload files in a modal. Wrap it in a `Label`. Guide: [Components](Components).

**Constructors**

- `FileUpload(string customId, bool? required = default, int? min = default, int? max = default, IEnumerable<string>? fileTypes = default)`

**Properties**

- `string custom_id { get; }`
- `string[]? file_types { get; }`
- `int? max_values { get; }`
- `int? min_values { get; }`
- `bool? required { get; }`
- `int type { get; }`

---
