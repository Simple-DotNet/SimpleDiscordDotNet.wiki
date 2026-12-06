# Component and modal handler attributes

The attributes that mark a method as the handler for a button, a menu or a modal, and the attributes that describe a modal form class.

Part of the [API Reference](API-Reference). Guides: [Components](Components), [Generator Errors](Generator-Errors).

### ButtonHandlerAttribute

`sealed class` : `ComponentHandlerAttribute`. Goes on: method (may repeat).

Marks a method as a handler specifically for button interactions. Guide: [Component IDs and Templates](Component-IDs-and-Templates).

**Constructors**

- `ButtonHandlerAttribute(string customId, bool prefix = false)`

---

### SelectMenuHandlerAttribute

`sealed class` : `ComponentHandlerAttribute`. Goes on: method (may repeat).

Marks a method as a handler specifically for string select menu interactions. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `SelectMenuHandlerAttribute(string customId, bool prefix = false)`

---

### UserSelectHandlerAttribute

`sealed class` : `ComponentHandlerAttribute`. Goes on: method (may repeat).

Marks a method as a handler specifically for user select menu interactions. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `UserSelectHandlerAttribute(string customId, bool prefix = false)`

---

### RoleSelectHandlerAttribute

`sealed class` : `ComponentHandlerAttribute`. Goes on: method (may repeat).

Marks a method as a handler specifically for role select menu interactions. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `RoleSelectHandlerAttribute(string customId, bool prefix = false)`

---

### MentionableSelectHandlerAttribute

`sealed class` : `ComponentHandlerAttribute`. Goes on: method (may repeat).

Marks a method as a handler specifically for mentionable select menu interactions. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `MentionableSelectHandlerAttribute(string customId, bool prefix = false)`

---

### ChannelSelectHandlerAttribute

`sealed class` : `ComponentHandlerAttribute`. Goes on: method (may repeat).

Marks a method as a handler specifically for channel select menu interactions. Guide: [Buttons and Selects](Buttons-and-Selects).

**Constructors**

- `ChannelSelectHandlerAttribute(string customId, bool prefix = false)`

---

### ComponentHandlerAttribute

`class` : `Attribute`. Goes on: method (may repeat).

Marks a method as a handler for component or modal interactions. Matches on `custom_id` exactly or by prefix depending on `Prefix`. Guide: [Modals](Modals).

**Constructors**

- `ComponentHandlerAttribute(string customId, bool prefix = false)`

**Properties**

- `ComponentType? ComponentType { get; set; }` - The one component type this handler matches, set by the typed attributes such as [ButtonHandler].
- `string CustomId { get; }` - The custom_id to match (exact or as a prefix), 1 to 100 characters as Discord allows.
- `bool Prefix { get; }` - When true, matches any interaction whose custom_id starts with `CustomId`.

---

### ModalHandlerAttribute

`sealed class` : `Attribute`. Goes on: method.

Handles a submitted modal. The method takes the form class as a parameter, after any InteractionContext. Guide: [Modals](Modals).

---

### ModalAttribute

`sealed class` : `Attribute`. Goes on: class.

Turns a class into a modal form. Mark its properties with field attributes, open it with ctx.OpenModalAsync\<TForm>() from a [NoDefer] handler, and receive it in a [ModalHandler] method. Guide: [Modals](Modals).

**Constructors**

- `ModalAttribute(string title)`

**Properties**

- `string? Id { get; set; }` - The modal's custom_id. Defaults to the class name.
- `string Title { get; }` - The title shown at the top of the modal.

---

### ModalFieldAttribute

`abstract class` : `Attribute`. Goes on: property.

Base class for modal field attributes. A field is required unless its property is nullable or you set Required = false, where offered. Guide: [Components](Components).

**Properties**

- `string? Description { get; set; }` - Optional help text under the label, up to 100 characters.
- `string Label { get; }` - The field's label, up to 45 characters.

---

### ModalTextAttribute

`sealed class` : `ModalFieldAttribute`

A text box. Use on a string property. Guide: [Modals](Modals).

**Constructors**

- `ModalTextAttribute(string label)`

**Properties**

- `int MaxLength { get; set; }`
- `int MinLength { get; set; }`
- `bool Paragraph { get; set; }` - True for a multi-line box.
- `string? Placeholder { get; set; }`
- `bool Required { get; set; }`

---

### ModalSelectAttribute

`sealed class` : `ModalFieldAttribute`

A dropdown. Use on a string for one choice, or a string[] for several. An option can be "Label" or "Label:value". Guide: [Modals](Modals).

**Constructors**

- `ModalSelectAttribute(string label, params string[] options)`

**Properties**

- `string[] Options { get; }`
- `string? Placeholder { get; set; }`

---

### ModalUserSelectAttribute

`sealed class` : `ModalFieldAttribute`

A user picker. Use on a ulong for one user, or a ulong[] for several. Guide: [Modals](Modals).

**Constructors**

- `ModalUserSelectAttribute(string label)`

**Properties**

- `int MaxValues { get; set; }`
- `string? Placeholder { get; set; }`

---

### ModalRoleSelectAttribute

`sealed class` : `ModalFieldAttribute`

A role picker. Use on a ulong for one role, or a ulong[] for several. Guide: [Modals](Modals).

**Constructors**

- `ModalRoleSelectAttribute(string label)`

**Properties**

- `int MaxValues { get; set; }`
- `string? Placeholder { get; set; }`

---

### ModalChannelSelectAttribute

`sealed class` : `ModalFieldAttribute`

A channel picker. Use on a ulong for one channel, or a ulong[] for several. Guide: [Modals](Modals).

**Constructors**

- `ModalChannelSelectAttribute(string label)`

**Properties**

- `int MaxValues { get; set; }`
- `string? Placeholder { get; set; }`

---

### ModalCheckboxAttribute

`sealed class` : `ModalFieldAttribute`

A single yes/no checkbox. Use on a bool property. Guide: [Modals](Modals).

**Constructors**

- `ModalCheckboxAttribute(string label)`

---

### ModalCheckboxesAttribute

`sealed class` : `ModalFieldAttribute`

A list of checkboxes. Use on a string[] property. An option can be "Label" or "Label:value". Guide: [Modals](Modals).

**Constructors**

- `ModalCheckboxesAttribute(string label, params string[] options)`

**Properties**

- `string[] Options { get; }`

---

### ModalRadioAttribute

`sealed class` : `ModalFieldAttribute`

A list where one option can be picked. Use on a string property. An option can be "Label" or "Label:value". Guide: [Modals](Modals).

**Constructors**

- `ModalRadioAttribute(string label, params string[] options)`

**Properties**

- `string[] Options { get; }`

---

### ModalFileAttribute

`sealed class` : `ModalFieldAttribute`

A file upload. Use on an Attachment for one file, or an Attachment[] for several. Guide: [Modals](Modals).

**Constructors**

- `ModalFileAttribute(string label)`

**Properties**

- `string[]? FileTypes { get; set; }` - Allowed types: image, video, audio or an extension such as .pdf.
- `int MaxFiles { get; set; }` - Most files allowed, up to 10. Defaults to 10 on an array property.

---

### ModalFormDefinition

`sealed class` : `IEquatable<ModalFormDefinition>`

Describes a [Modal] class. Generated code registers one of these for each form. Guide: [Components](Components).

**Constructors**

- `ModalFormDefinition(Type FormType, string Id, string Title, Func<object?, IComponent[]> BuildComponents)`

**Properties**

- `Func<object?, IComponent[]> BuildComponents { get; init; }`
- `Type FormType { get; init; }`
- `string Id { get; init; }`
- `string Title { get; init; }`

---

### ModalFormRegistry

`static class`

Forms registered by generated code. Guide: [Components](Components).

**Methods**

- `static void Register(ModalFormDefinition form)`

---

### ComponentIdTemplate

`sealed class`

A component ID pattern with named parts, such as "vote:{pollId}:{choice}". Generated code creates these from handler attributes. Guide: [Components](Components).

**Constructors**

- `ComponentIdTemplate(string template)`

---
