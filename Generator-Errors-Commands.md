# Generator Errors: Commands and Groups

Build errors about handler classes, command and group names, and where a command group is registered. Part of [Generator Errors](Generator-Errors), which lists every SDN number.

## Before you start

- Every SDN error is a real error: the build fails until you fix it.
- In each example, the first block is the mistake and the second the fix. They assume `using SimpleDiscordNet.Commands;`.

### SDN001

**Handler type can't be created.** The bot makes one instance of your handler class for each bot. It can only do that if the class has a public constructor with no parameters, or a public constructor whose parameters are all reference types (classes or interfaces), which the bot fills from the services it has. A method in a `struct` can't use an instance either.

<!-- check: wrong SDN001 -->
```csharp
public class Counter
{
    public Counter(int start) { }    // an int isn't a service

    [SlashCommand("count", "Count")]
    public string Count() => "1";
}
```

Fix: give the class a parameterless constructor, take services in the constructor, or make the method `static`.

```csharp
public class Counter
{
    [SlashCommand("count", "Count")]
    public static string Count() => "1";
}
```

### SDN002

**Subcommand group requires a top-level command group.** `[SlashCommandSubGroup]` makes the third level (`/config user set`), so it needs the `/config` level to hang from.

<!-- check: wrong SDN002 -->
```csharp
[SlashCommandSubGroup("user", "User settings")]
public class UserSettings
{
    [SlashCommand("set", "Set a value")]
    public string Set() => "ok";
}
```

Fix: add `[SlashCommandGroup]` to the same class.

```csharp
[SlashCommandGroup("config", "Settings")]
[SlashCommandSubGroup("user", "User settings")]
public class UserSettings
{
    [SlashCommand("set", "Set a value")]
    public string Set() => "ok";
}
```

### SDN003

**Duplicate command name.** Discord allows one command per name (and one subcommand per name inside a group, and one menu command per name for each kind). With two the same, one would never run.

<!-- check: wrong SDN003 -->
```csharp
public class Twins
{
    [SlashCommand("hello", "One")]
    public string One() => "1";

    [SlashCommand("hello", "Two")]
    public string Two() => "2";
}
```

Fix: rename one. The same rule covers a name used as both a subcommand and a subgroup of one group.

```csharp
public class Twins
{
    [SlashCommand("hello", "One")]
    public string One() => "1";

    [SlashCommand("goodbye", "Two")]
    public string Two() => "2";
}
```

### SDN004

**Unsupported slash command parameter type.** Command options can only be the types Discord has: `string`, `int`, `long`, `ulong`, `bool`, `double`, `float`, an enum, or the library's `DiscordUser`, `DiscordMember`, `DiscordChannel`, `DiscordRole` and `Attachment`. See [Command Options](Command-Options). A class of your own with one of those names doesn't count.

<!-- check: wrong SDN004 -->
```csharp
public class Reminders
{
    [SlashCommand("remind", "Remind me")]
    public string Remind(DateTime when) => $"At {when}";
}
```

Fix: take a `string` and parse it.

```csharp
public class Reminders
{
    [SlashCommand("remind", "Remind me")]
    public string Remind(string when)
        => DateTime.TryParse(when, out DateTime at) ? $"At {at}" : "That isn't a date.";
}
```

### SDN009

**Enum doesn't fit Discord's choices.** An enum option becomes a list of choices, and Discord allows 1 to 25.

<!-- check: wrong SDN009 -->
```csharp
public enum Letter { A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z }

public class Letters
{
    [SlashCommand("letter", "Pick a letter")]
    public string Pick(Letter letter) => letter.ToString();
}
```

Fix: use fewer values, or take a `string` with [autocomplete](Autocomplete).

```csharp
public enum Group { Red, Green, Blue }

public class Letters
{
    [SlashCommand("letter", "Pick a color group")]
    public string Pick(Group group) => group.ToString();
}
```

### SDN014

**`[Global]` on a grouped command.** A group is one command on Discord, so where it is registered is decided once for the whole group, on the class.

<!-- check: wrong SDN014 -->
```csharp
[SlashCommandGroup("tools", "Tools")]
public class Tools
{
    [Global]
    [SlashCommand("ping", "Ping")]
    public string Ping() => "Pong";
}
```

Fix: move `[Global]` (or `[UserInstallable]`) to the class.

```csharp
[Global]
[SlashCommandGroup("tools", "Tools")]
public class Tools
{
    [SlashCommand("ping", "Ping")]
    public string Ping() => "Pong";
}
```

### SDN018

**Group classes disagree.** You may spread one group over several classes, but Discord has one description, one set of translations and one registration setting for it. If the classes differ, the generator can't pick.

<!-- check: wrong SDN018 -->
```csharp
[SlashCommandGroup("admin", "Admin commands")]
public class AdminOne
{
    [SlashCommand("ban", "Ban")]
    public string Ban() => "Banned";
}

[SlashCommandGroup("admin", "Tools for admins")]
public class AdminTwo
{
    [SlashCommand("kick", "Kick")]
    public string Kick() => "Kicked";
}
```

Fix: give the group the same description (or set it on just one class), and the same `[Global]`, `[UserInstallable]` and `[ServerList]` settings, in every class.

```csharp
[SlashCommandGroup("admin", "Admin commands")]
public class AdminOne
{
    [SlashCommand("ban", "Ban")]
    public string Ban() => "Banned";
}

[SlashCommandGroup("admin")]
public class AdminTwo
{
    [SlashCommand("kick", "Kick")]
    public string Kick() => "Kicked";
}
```

### SDN029

**Handler can't be called from generated code.** The generated code lives in another file of your project, so it must be able to reach and call your method. This is reported when the method is private or protected, generic, has `ref` or `out` parameters, or sits in a class that is private, file-local or generic, or when it is an instance method of an abstract class.

<!-- check: wrong SDN029 -->
```csharp
public class Hidden
{
    [SlashCommand("secret", "Secret")]
    private string Secret() => "x";
}
```

Fix: make the method `public` or `internal`.

```csharp
public class Hidden
{
    [SlashCommand("secret", "Secret")]
    public string Secret() => "x";
}
```

## Next

- [Generator Errors](Generator-Errors): the list of every number
- [Slash Commands](Slash-Commands)
