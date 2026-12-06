# Application Info

Read your bot's application from Discord: its ID, its owner or team, and its **flags**, which show which privileged intents are switched on in the Developer Portal.

**Before you start:** a valid bot token. `GetApplicationInfoAsync` is a REST call, so you can use it before `StartAsync`, for example to warn about a missing intent before Discord closes the connection.

## A simple example

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .Build();

ApplicationInfo? app = await bot.GetApplicationInfoAsync();
if (app is not null)
    Console.WriteLine($"Application {app.Id}, flags: {app.Flags}");
```

`GetApplicationInfoAsync` returns `ApplicationInfo?`. It is `null` when Discord returns nothing.

## What is in it

| Property | Meaning |
|---|---|
| `Id` | The application's ID, as text. |
| `Owner` | The owner (`ApplicationUser` with an `Id`). **Check `Team` first**: a team-owned application reports a placeholder here. |
| `Team` | The team that owns the application, or `null`. It has `Owner_User_Id` and `Members`, each with a `User`, a `Membership_State` and a `Role`. |
| `Flags` | The application's public flags (`ApplicationFlags`). |

For a team, `Membership_State` is `1` (invited) or `2` (accepted), and `0` means Discord didn't send it. `Role` is `admin`, `developer` or `read_only`.

`[RequireOwner]` uses the same data: for a team it accepts the team's owner and every member who **accepted** and isn't `read_only`; for a single owner it accepts that user. See [Commands](Commands).

## The flags

`ApplicationFlags` lists only the gateway intent flags. Each privileged intent has two flags:

| Flag | Meaning |
|---|---|
| `GatewayPresence` | The Presence intent, approved for a verified bot. |
| `GatewayPresenceLimited` | The Presence intent, turned on for a bot in fewer than 100 servers. |
| `GatewayGuildMembers` | The Server Members intent, approved for a verified bot. |
| `GatewayGuildMembersLimited` | The Server Members intent, turned on for a bot in fewer than 100 servers. |
| `GatewayMessageContent` | The Message Content intent, approved for a verified bot. |
| `GatewayMessageContentLimited` | The Message Content intent, turned on for a bot in fewer than 100 servers. |

An intent is available when **either** of its two flags is set. Discord sends more flag bits than the enum lists, so test the flags you care about with a mask instead of comparing the whole value.

## A medium example

Check at start that the privileged intents your bot asks for are switched on, and say so in plain words instead of letting Discord close the connection with code 4014:

```csharp
DiscordIntents wanted = DiscordIntents.Guilds | DiscordIntents.GuildMessages | DiscordIntents.MessageContent;

var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(wanted)
    .Build();

ApplicationInfo? app = await bot.GetApplicationInfoAsync();
ApplicationFlags flags = app?.Flags ?? ApplicationFlags.None;

const ApplicationFlags messageContent = ApplicationFlags.GatewayMessageContent | ApplicationFlags.GatewayMessageContentLimited;
const ApplicationFlags guildMembers = ApplicationFlags.GatewayGuildMembers | ApplicationFlags.GatewayGuildMembersLimited;

if (wanted.HasFlag(DiscordIntents.MessageContent) && (flags & messageContent) == 0)
{
    Console.WriteLine("Switch on the Message Content intent in the Developer Portal, or remove it from the bot's intents.");
    return;
}

if (wanted.HasFlag(DiscordIntents.GuildMembers) && (flags & guildMembers) == 0)
{
    Console.WriteLine("Switch on the Server Members intent in the Developer Portal.");
    return;
}

await bot.StartAsync();
```

## Common mistakes

- **Reading `Owner` of a team-owned application.** It is a placeholder. Use `Team`.
- **Comparing `Flags` to one value with `==`.** Other bits are set too. Use `(flags & mask) != 0`.
- **Checking only the "approved" flag.** A small bot has the `...Limited` flag instead.
- **A hosted client.** It gets the application from the [host](Hosting-What-Clients-Can-Do#the-clients-owner), with the owner the host chose, not the host's own.

## Next steps

- [Configuration](Configuration#gateway-intents) - choosing intents
- [Bot Options Reference](Bot-Options-Reference)
