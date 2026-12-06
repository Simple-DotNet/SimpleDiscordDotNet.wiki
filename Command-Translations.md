# Command Translations

Discord can show a command's name and description in the user's own language. You give the translations with `[Localized]`, once per language.

## Before you start

- A [slash command](Slash-Commands) or [context menu command](Context-Menus).
- The language codes you want. Use a [Discord locale code](https://docs.discord.com/developers/reference#locales) such as `de`, `fr` or `es-ES`.

## A simple example

```csharp
using SimpleDiscordNet.Commands;

public class HelloCommands
{
    [Localized("de", "hallo", "Sag hallo")]
    [Localized("fr", "bonjour", "Dire bonjour")]
    [SlashCommand("hello", "Say hello")]
    public string Hello() => "Hello!";
}
```

A German user sees `/hallo`, a French user sees `/bonjour`, everyone else sees `/hello`. The first value is the locale, then the translated name, then the translated description. The default name and description stay the ones in `[SlashCommand]`.

## A medium example: options and groups

`[Localized]` also goes on an option (a parameter) and on a group class:

```csharp
[Localized("de", "verwaltung", "Verwaltungsbefehle")]
[SlashCommandGroup("admin", "Admin commands")]
public class AdminTools
{
    [Localized("de", "sperren", "Ein Mitglied sperren")]
    [SlashCommand("ban", "Ban a member")]
    public string Ban(
        [Localized("de", "mitglied", "Wen sperren?")]
        [CommandOption("member", "Who to ban")] DiscordUser member)
        => $"Banned {member.Username}";
}
```

For a group, put `[Localized]` on the class. A group is one command on Discord, so if the group is spread over several classes they must all give the same translations, otherwise it is error SDN018.

For a [context menu command](Context-Menus) a translation has a name only. Menu commands have no description, so leave it out:

```csharp
public class MenuTranslations
{
    [Localized("de", "Benutzerinfo")]
    [UserContextMenu("User Info")]
    public string Info(InteractionContext ctx) => $"{ctx.TargetUser?.Username}";
}
```

## Rules

- Slash command, group and option translated names follow the same rule as the originals: 1 to 32 lowercase letters, numbers, `-` and `_`, no spaces. A name that breaks it is error SDN022.
- Translated descriptions are 1 to 100 characters (SDN024).
- A menu command's translated name is 1 to 32 characters and may have capitals and spaces.
- Translations count toward Discord's limit of 8000 characters for one command. Only the longest translation of each field counts.
- For commands you build in code, use `CommandBuilder.WithTranslation("de", "hallo", "Sag hallo")`. See [Runtime Commands](Runtime-Commands).

## Common mistakes

- **A capital letter in a translated slash name.** `"Hallo"` is error SDN022; use `"hallo"`.
- **A description on a menu command's translation.** It is not used; leave it out.

## Next

- [Command Registration](Command-Registration)
- [Generator Errors](Generator-Errors)
