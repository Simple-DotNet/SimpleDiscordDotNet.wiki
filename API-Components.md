# Buttons, menus and text inputs

The interactive parts of a message or a modal: rows, buttons, select menus and text boxes.

Part of the [API Reference](API-Reference). Guides: [Components](Components).

### IComponent

`interface`

The interface every message and modal component implements. Guide: [Components](Components).

**Properties**

- `int type { get; }`

---

### ComponentType

`enum`

Discord component types. Guide: [Components](Components).

Values: `ActionRow`, `Button`, `StringSelect`, `TextInput`, `UserSelect`, `RoleSelect`, `MentionableSelect`, `ChannelSelect`, `Section`, `TextDisplay`, `Thumbnail`, `MediaGallery`, `File`, `Separator`, `Container`, `Label`, `FileUpload`, `RadioGroup`, `CheckboxGroup`, `Checkbox`.

---

### ActionRow

`sealed class` : `IComponent`

A row that holds buttons or one select menu. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `ActionRow(params IComponent[] components)`

**Properties**

- `IComponent[] components { get; }`
- `int type { get; }`

---

### Button

`sealed class` : `IComponent`

A clickable button. `ButtonBuilder` creates the common styles. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `Button(string label, string customId, int style = 1, bool disabled = false)`
- `Button(string label, string url)`

**Properties**

- `string? custom_id { get; }`
- `bool? disabled { get; }`
- `string? label { get; }`
- `int style { get; }`
- `int type { get; }`
- `string? url { get; }`

---

### ButtonBuilder

`static class`

Fluent builder for creating Discord buttons with named styles. Guide: [Buttons and Selects](Buttons-and-Selects).

**Methods**

- `static Button Danger(string label, string customId, bool disabled = false)` - Creates a danger (red) button.
- `static Button Link(string label, string url)` - Creates a link button that opens a URL.
- `static Button Primary(string label, string customId, bool disabled = false)` - Creates a primary (blurple) button.
- `static Button Secondary(string label, string customId, bool disabled = false)` - Creates a secondary (grey) button.
- `static Button Success(string label, string customId, bool disabled = false)` - Creates a success (green) button.

---

### StringSelect

`sealed class` : `IComponent`

A dropdown menu of text options. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `StringSelect(string customId, IEnumerable<SelectOption> options, string? placeholder = default, int? min = default, int? max = default, bool disabled = false)`

**Properties**

- `string custom_id { get; }`
- `bool? disabled { get; }`
- `int? max_values { get; }`
- `int? min_values { get; }`
- `SelectOption[] options { get; }`
- `string? placeholder { get; }`
- `bool? required { get; init; }` - In a modal, whether the user must choose. Discord defaults to true.
- `int type { get; }`

---

### SelectOption

`sealed class`

One entry of a `StringSelect` menu. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `SelectOption(string label, string value, string? description = default, bool? default = default, string? emojiName = default, string? emojiId = default)`

**Properties**

- `bool? default { get; }`
- `string? description { get; }`
- `object? emoji { get; }`
- `string label { get; }`
- `string value { get; }`

---

### SelectDefaultValue

`sealed class`

Represents a default value for entity select menus (user, role, channel). Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `SelectDefaultValue(string id, string type)`

**Properties**

- `string id { get; }`
- `string type { get; }`

**Methods**

- `static SelectDefaultValue Channel(string channelId)`
- `static SelectDefaultValue Channel(ulong channelId)`
- `static SelectDefaultValue Role(string roleId)`
- `static SelectDefaultValue Role(ulong roleId)`
- `static SelectDefaultValue User(string userId)`
- `static SelectDefaultValue User(ulong userId)`

---

### UserSelect

`sealed class` : `IComponent`

A menu to pick users. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `UserSelect(string customId, string? placeholder = default, int? min = default, int? max = default, bool disabled = false, IEnumerable<SelectDefaultValue>? defaultValues = default)`

**Properties**

- `string custom_id { get; }`
- `SelectDefaultValue[]? default_values { get; }`
- `bool? disabled { get; }`
- `int? max_values { get; }`
- `int? min_values { get; }`
- `string? placeholder { get; }`
- `bool? required { get; init; }` - In a modal, whether the user must choose. Discord defaults to true.
- `int type { get; }`

---

### RoleSelect

`sealed class` : `IComponent`

A menu to pick roles. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `RoleSelect(string customId, string? placeholder = default, int? min = default, int? max = default, bool disabled = false, IEnumerable<SelectDefaultValue>? defaultValues = default)`

**Properties**

- `string custom_id { get; }`
- `SelectDefaultValue[]? default_values { get; }`
- `bool? disabled { get; }`
- `int? max_values { get; }`
- `int? min_values { get; }`
- `string? placeholder { get; }`
- `bool? required { get; init; }` - In a modal, whether the user must choose. Discord defaults to true.
- `int type { get; }`

---

### MentionableSelect

`sealed class` : `IComponent`

A menu to pick users and roles. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `MentionableSelect(string customId, string? placeholder = default, int? min = default, int? max = default, bool disabled = false, IEnumerable<SelectDefaultValue>? defaultValues = default)`

**Properties**

- `string custom_id { get; }`
- `SelectDefaultValue[]? default_values { get; }`
- `bool? disabled { get; }`
- `int? max_values { get; }`
- `int? min_values { get; }`
- `string? placeholder { get; }`
- `int type { get; }`

---

### ChannelSelect

`sealed class` : `IComponent`

A menu to pick channels. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `ChannelSelect(string customId, IEnumerable<ChannelType>? channelTypes = default, string? placeholder = default, int? min = default, int? max = default, bool disabled = false, IEnumerable<SelectDefaultValue>? defaultValues = default)`

**Properties**

- `int[]? channel_types { get; }`
- `string custom_id { get; }`
- `SelectDefaultValue[]? default_values { get; }`
- `bool? disabled { get; }`
- `int? max_values { get; }`
- `int? min_values { get; }`
- `string? placeholder { get; }`
- `bool? required { get; init; }` - In a modal, whether the user must choose. Discord defaults to true.
- `int type { get; }`

---

### TextInput

`sealed class` : `IComponent`

A text box in a modal, one line or several. Guide: [Modals](Modals).

**Constructors**

- `TextInput(string customId, string? label = default, int style = 1, int? minLength = default, int? maxLength = default, bool? required = default, string? value = default, string? placeholder = default)`

**Properties**

- `string custom_id { get; }`
- `string? label { get; }`
- `int? max_length { get; }`
- `int? min_length { get; }`
- `string? placeholder { get; }`
- `bool? required { get; }`
- `int style { get; }`
- `int type { get; }`
- `string? value { get; }`

---

### EmojiReference

`sealed class`

An emoji for a button or an option: a Unicode name or a custom emoji ID. Guide: [Components](Components).

**Constructors**

- `EmojiReference(string? name, string? id)`

**Properties**

- `string? id { get; }`
- `string? name { get; }`

---
