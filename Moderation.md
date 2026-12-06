# Moderation

Ban, kick, time out and manage the roles of members, from a command or from your own code.

Related pages: [Voice Moderation](Voice-Moderation), [Audit Logs](Audit-Logs), [A Moderation Bot](Moderation-Bot-Example).

## Before you start

- The bot needs the matching Discord permission in the server (Ban Members, Kick Members, Moderate Members, Manage Roles). If it lacks one, Discord refuses the call and the call throws `HttpRequestException`.
- The bot's highest role must be higher than the member's highest role. Discord never lets a bot act on someone above it.
- The `GuildMembers` intent is not needed to ban or kick by ID. You need it only to see members in the cache (see [Entity Cache and Preload](Entity-Cache-and-Preload)).
- Put `[RequirePermissions(PermissionFlags.BanMembers)]` on a command so Discord hides it from people who can't use it. See [Permissions](Permissions).

## The easy way: methods on the member

If you already have a `DiscordMember` (for example `ctx.Member`, or a command parameter of that type), the member can do it to itself:

```csharp
// A command that kicks the member you pick
public sealed class KickCommand
{
    [SlashCommand("kick", "Kick a member")]
    [RequirePermissions(PermissionFlags.KickMembers)]
    public async Task KickAsync(InteractionContext ctx, DiscordMember target, string? reason = null)
    {
        await target.KickAsync(reason: reason);
        await ctx.RespondAsync($"Kicked {target.DisplayName}.");
    }
}
```

`member.BanAsync(deleteMessageDays, ct, reason)`, `member.TimeoutAsync(duration)`, `member.RemoveTimeoutAsync()`, `member.AddRoleAsync(roleId)` and `member.RemoveRoleAsync(roleId)` work the same way.

## The bot methods: by ID

When you only have IDs, use the bot's methods. A command class gets the bot by asking for it in its constructor (`public sealed class ModCommands(DiscordBot bot)`); no setup is needed. The examples below use a variable called `bot`. Most of them take the IDs as text (`string`), so convert a `ulong` with `ToString()`. `ctx.GuildId` is already text.

```csharp
string guildId = "123456789012345678";
string userId = "234567890123456789";

await bot.KickMemberAsync(guildId, userId, reason: "Spamming");
```

Every moderation method on the bot takes an optional `reason`. Discord shows it in the server's audit log, so always give one (see [Audit Logs](Audit-Logs)).

## Bans

```csharp
// Ban and delete the last 7 days of their messages (0 to 7; anything else throws ArgumentOutOfRangeException)
await bot.BanMemberAsync(guildId, userId, deleteMessageDays: 7, reason: "Spam and harassment");

// Lift the ban
await bot.UnbanMemberAsync(guildId, userId, reason: "Appeal accepted");
```

Needs the Ban Members permission.

### Reading the ban list

```csharp
IEnumerable<DiscordBan> bans = await bot.GetGuildBansAsync(guildId);
foreach (DiscordBan ban in bans)
    Console.WriteLine($"{ban.user.Id}: {ban.reason ?? "no reason given"}");

// One user: null means "not banned"
DiscordBan? one = await bot.GetGuildBanAsync(guildId, userId);
```

### Banning many users at once

`guild.BulkBanAsync` bans up to 200 users in one request, which helps during a raid. It needs the Ban Members and Manage Server permissions.

```csharp
ulong[] raiders = [111111111111111111, 222222222222222222];
BulkBanResult? result = await guild.BulkBanAsync(raiders, deleteMessageSeconds: 3600, reason: "Raid");

Console.WriteLine($"Banned {result!.Banned_Users.Length}, failed {result.Failed_Users.Length}");
```

If you pass more IDs than one request holds, the library sends them in batches. When a later batch fails, a `BulkOperationException<BulkBanResult>` tells you what the earlier batches did and which IDs were not sent. A failed first batch throws its own error.

## Timeouts

A timed-out member can't send messages, react, speak or start threads until the timeout ends.

```csharp
// 1 hour
await bot.TimeoutMemberAsync(guildId, userId, TimeSpan.FromHours(1), reason: "Cool down");

// End it early
await bot.RemoveTimeoutMemberAsync(guildId, userId);
```

The duration is counted from now on the bot's clock. It must be more than zero and at most 28 days (Discord's limit); anything else throws `ArgumentOutOfRangeException`. Needs the Moderate Members permission.

`member.IsTimedOut` tells you whether a cached member is currently timed out.

## Roles

```csharp
await bot.AddRoleToMemberAsync(guildId, userId, roleId);
await bot.RemoveRoleFromMemberAsync(guildId, userId, roleId);

// Does a member have a role? Reads the member if it isn't cached. False for someone who isn't in the server.
bool hasRole = await bot.MemberHasRoleAsync(guildId, userId, roleId);
```

Needs the Manage Roles permission, and the role must be below the bot's highest role.

## Several changes in one call

`ModifyGuildMemberAsync` changes a member's nickname, roles, voice state and timeout in one request. It is handy when you would otherwise make three calls.

```csharp
await bot.ModifyGuildMemberAsync(
    guildId,
    userId,
    nick: "Quiet corner",
    roles: ["345678901234567890"],
    communicationDisabledUntil: DateTimeOffset.UtcNow.AddHours(24));
```

## Pruning and leaving

```csharp
// How many members have not been seen for 30 days (days must be 1 to 30)
int? wouldPrune = await bot.GetPruneCountAsync(guildId, days: 30);

// Remove them. Returns how many were pruned, or null when Discord did not count them
int? pruned = await bot.PruneMembersAsync(guildId, days: 7);

// Make the bot leave a server
await bot.LeaveGuildAsync(guildId);
```

Pruning removes members, so look at the count first. A `days` outside 1 to 30 throws `ArgumentOutOfRangeException`.

## Handling errors

A refused call (missing permission, role too high, unknown member) throws `HttpRequestException`. A call Discord keeps rate limiting for longer than the library retries throws `RestRateLimitedException` (a kind of `HttpRequestException`). Catch them where you answer the user:

```csharp
try
{
    await bot.BanMemberAsync(guildId, userId, reason: "Requested by a moderator");
    await ctx.RespondAsync("Banned.");
}
catch (HttpRequestException ex)
{
    await ctx.RespondAsync($"I could not ban that user: {ex.Message}");
}
```

## Common mistakes

- Banning someone with a role above the bot's. Move the bot's role up in the server settings.
- Forgetting `reason`. The audit log then only says the bot did it.
- Using `ulong` IDs with a method that takes `string` (a compile error). Use `userId.ToString()`, or the member and guild methods that take `ulong`.

## Next steps

- [Voice Moderation](Voice-Moderation): mute, deafen and move members in voice.
- [Audit Logs](Audit-Logs): see who did what.
- [A Moderation Bot](Moderation-Bot-Example): ban and audit commands together.
- [Events](Events): react to `BanAdded`, `MemberLeft` and `AuditLogEntryCreated`.
