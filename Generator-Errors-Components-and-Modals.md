# Generator Errors: Components and Modals

Build errors about button and select handlers, component IDs and pop-up forms. Part of [Generator Errors](Generator-Errors), which lists every SDN number.

## Before you start

- Every SDN error is a real error: the build fails until you fix it.
- In each example, the first block is the mistake and the second the fix. They assume `using SimpleDiscordNet.Commands;`.

### SDN005

**Modal handler needs a form parameter.** `[ModalHandler]` finds its form by the type of one of its parameters, which must be a class marked `[Modal]`.

<!-- check: wrong SDN005 -->
```csharp
public class Forms
{
    [ModalHandler]
    public string Submitted(InteractionContext ctx) => "Thanks";
}
```

Fix: add the form as a parameter.

```csharp
[Modal("Contact")]
public sealed class ContactForm
{
    [ModalText("Message")]
    public string Message { get; set; } = "";
}

public class Forms
{
    [ModalHandler]
    public string Submitted(InteractionContext ctx, ContactForm form) => $"Thanks: {form.Message}";
}
```

### SDN006

**Unsupported modal field.** A field property must be an instance property the generated code can set (public, internal or `init`, not private or static), and its type must suit its attribute: `string` for `[ModalText]`, `bool` for `[ModalCheckbox]`, `ulong` for the pickers, `Attachment` for `[ModalFile]` and so on. Text boxes and checkboxes need a reachable getter too.

<!-- check: wrong SDN006 -->
```csharp
[Modal("Profile")]
public sealed class Profile
{
    [ModalText("Age")]
    public int Age { get; set; }      // a text box gives text
}
```

Fix: use the type the attribute gives, and convert yourself.

```csharp
[Modal("Profile")]
public sealed class Profile
{
    [ModalText("Age", MaxLength = 3)]
    public string Age { get; set; } = "";
}
```

### SDN007

**Wrong number of modal fields.** A modal holds 1 to 5 fields. The count is the properties that have a field attribute.

<!-- check: wrong SDN007 -->
```csharp
[Modal("Empty")]
public sealed class Empty
{
    public string Nothing { get; set; } = "";    // no field attribute: not a field
}
```

Fix: mark at least one property (and no more than five).

```csharp
[Modal("Not empty")]
public sealed class NotEmpty
{
    [ModalText("Something")]
    public string Something { get; set; } = "";
}
```

### SDN008

**Modal form needs a parameterless constructor.** The generated code creates the form with `new Form { ... }`, so it needs a public or internal constructor with no parameters.

<!-- check: wrong SDN008 -->
```csharp
[Modal("Named")]
public sealed class Named
{
    public Named(string name) => Name = name;

    [ModalText("Name")]
    public string Name { get; set; } = "";
}
```

Fix: add a parameterless constructor (or remove yours).

```csharp
[Modal("Named")]
public sealed class Named
{
    public Named() { }

    [ModalText("Name")]
    public string Name { get; set; } = "";
}
```

### SDN010

**Component ID parameter problems.** Two things are reported under this number, both about [templates in IDs](Component-IDs-and-Templates):

- A parameter that doesn't match any `{part}` of the ID, or isn't a `string`, `int`, `long`, `ulong`, `bool` or enum.
- Two `{parts}` next to each other with nothing between, such as `{a}{b}`, which can't be split.

<!-- check: wrong SDN010 -->
```csharp
public class Votes
{
    [ButtonHandler("vote:{pollId}")]
    public string Vote(InteractionContext ctx, DateTime pollId) => "ok";   // a DateTime can't be read from an ID
}
```

Fix: use a supported type.

```csharp
public class Votes
{
    [ButtonHandler("vote:{pollId}")]
    public string Vote(InteractionContext ctx, ulong pollId) => $"Poll {pollId}";
}
```

### SDN030

**Invalid component handler.** The ID of a button, select or modal handler has to work: 1 to 100 characters, not empty, and not starting with `sdn~`, which the library's own buttons use. A `[ModalHandler]` can't also have a button or select attribute. See [Component IDs and Templates](Component-IDs-and-Templates).

<!-- check: wrong SDN030 -->
```csharp
public class Ids
{
    [ButtonHandler("sdn~mine")]
    public string Mine(InteractionContext ctx) => "x";
}
```

Fix:

```csharp
public class Ids
{
    [ButtonHandler("mine")]
    public string Mine(InteractionContext ctx) => "x";
}
```

### SDN031

**Duplicate component handler.** Two handlers match the same interactions, so one would never run. The same ID twice is the usual case. A prefix or template that matches the same IDs the same way counts, but a handler for one exact ID plus another for a template is fine: the exact one wins.

<!-- check: wrong SDN031 -->
```csharp
public class Twins
{
    [ButtonHandler("ok")]
    public string One(InteractionContext ctx) => "1";

    [ButtonHandler("ok")]
    public string Two(InteractionContext ctx) => "2";
}
```

Fix: give them different IDs, or use `[ComponentHandler]` when you want one method for both.

```csharp
public class Twins
{
    [ButtonHandler("ok-one")]
    public string One(InteractionContext ctx) => "1";

    [ButtonHandler("ok-two")]
    public string Two(InteractionContext ctx) => "2";
}
```

### SDN036

**Modal form can't be used from generated code.** The generated code creates your form with `new Form { ... }`, so the class must be reachable (public or internal, not private, file-local, generic or abstract) and have a parameterless constructor that doesn't need required members set.

<!-- check: wrong SDN036 -->
```csharp
[Modal("Hidden form")]
file sealed class HiddenForm
{
    [ModalText("Name")]
    public string Name { get; set; } = "";
}
```

Fix: make the form a normal public or internal class.

```csharp
[Modal("Visible form")]
public sealed class VisibleForm
{
    [ModalText("Name")]
    public string Name { get; set; } = "";
}
```

### SDN037

**Modal handler's form can't be used.** The form of a `[ModalHandler]` must be a `[Modal]` class **in the same project as the handler**, and one the generator accepted. If the form has its own error (SDN006 to SDN008 or SDN036), the handler gets this error too, because there is no generated code to fill the form in. The same happens for a form from another assembly, so a form can't be shared between projects: put the handler in the project that owns the form.

<!-- check: wrong SDN037 -->
```csharp
[Modal("Empty form")]
public sealed class EmptyForm
{
    public string Name { get; set; } = "";   // no field attribute, so the form has no fields (SDN007)
}

public class Forms
{
    [ModalHandler]
    public string Submitted(InteractionContext ctx, EmptyForm form) => "x";
}
```

Fix: fix the form, and the handler's error goes away with it.

```csharp
[Modal("A form")]
public sealed class AForm
{
    [ModalText("Name")]
    public string Name { get; set; } = "";
}

public class Forms
{
    [ModalHandler]
    public string Submitted(InteractionContext ctx, AForm form) => $"Hello {form.Name}";
}
```

## Next

- [Generator Errors](Generator-Errors): the list of every number
- [Component IDs and Templates](Component-IDs-and-Templates)
