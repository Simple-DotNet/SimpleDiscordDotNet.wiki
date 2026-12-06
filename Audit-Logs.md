# Audit Logs

Read a server's audit log (who banned, kicked or changed what), or react to new entries as they happen.

Part of [Moderation](Moderation).

## Before you start

- The bot needs the View Audit Log permission.
- To read the log on demand you need nothing else. To be told about new entries as they happen, use the `GuildBans` intent (Discord calls it Guild Moderation) and the `AuditLogEntryCreated` event.
- Moderation calls that take a `reason` (for example `BanMemberAsync(..., reason: "Spam")`) put that text in the log. See [Moderation](Moderation).

## A simple example: the last 10 entries

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Entities;

public sealed class AuditSimple(DiscordBot bot)
{
    public async Task PrintRecentAsync(string guildId)
    {
        DiscordAuditLog? log = await bot.GetAuditLogAsync(guildId, limit: 10);
        if (log is null) return;

        foreach (DiscordAuditLogEntry entry in log.audit_log_entries)
        {
            var action = (AuditLogAction)entry.action_type;
            Console.WriteLine($"{action} by {entry.user_id} on {entry.target_id}: {entry.reason ?? "no reason"}");
        }
    }
}
```

`limit` is 1 to 100 (the default is 50). The result can be `null`, so check it.

## Filtering

```csharp
// Only bans
DiscordAuditLog? bans = await bot.GetAuditLogAsync(
    guildId, actionType: (int)AuditLogAction.MemberBanAdd, limit: 100);

// Only what one moderator did
DiscordAuditLog? byMod = await bot.GetAuditLogAsync(guildId, userId: 234567890123456789UL, limit: 100);
```

`userId` filters by the person who acted, not the person acted on.

## Paging back through history

`before` takes the ID of an entry and returns the entries older than it.

```csharp
DiscordAuditLog? page = await bot.GetAuditLogAsync(guildId, limit: 50);
while (page is { audit_log_entries.Length: > 0 })
{
    foreach (DiscordAuditLogEntry entry in page.audit_log_entries)
        Console.WriteLine(entry.id);

    ulong oldest = ulong.Parse(page.audit_log_entries[^1].id);
    page = await bot.GetAuditLogAsync(guildId, before: oldest, limit: 50);
}
```

## A medium example: log new entries to a channel

`AuditLogEntryCreated` fires as the entry is written. This sends every ban to a log channel, with the person who did it and the reason.

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Events;

public sealed class BanLogger(DiscordBot bot)
{
    private const ulong LogChannelId = 345678901234567890;

    [OnAuditLogEntryCreated]
    public async Task LogAsync(AuditLogEvent e)
    {
        if (e.Action != AuditLogAction.MemberBanAdd) return;

        string who = e.User?.Username ?? e.Entry.user_id ?? "someone";
        string target = e.TargetUser?.Username ?? e.Entry.target_id ?? "someone";
        string why = e.HasReason ? e.Entry.reason! : "no reason given";

        await bot.SendMessageAsync(LogChannelId, $"{who} banned {target} ({why}) in {e.Guild.Name}.");
    }
}
```

`e.User` and `e.TargetUser` come from the cache, so they can be `null`; the IDs on `e.Entry` are always there.

## What an entry holds

| Field | Meaning |
|-------|---------|
| `id` | The entry's ID (also its place in time, used for paging) |
| `action_type` | The kind of action. Cast it to `AuditLogAction` |
| `user_id` | Who did it |
| `target_id` | What it was done to (a user, channel, role and so on) |
| `reason` | The reason text, or `null` |
| `changes` | What changed: a key with its old and new value |
| `options` | Extra details for some actions, such as `delete_member_days` for a prune |

`log.users` holds the users the entries mention, so you can look up a name by ID without another call.

`AuditLogAction` lists every action Discord documents, for example `MemberKick = 20`, `MemberBanAdd = 22`, `MemberBanRemove = 23`, `MemberUpdate = 24`, `MemberRoleUpdate = 25`, `ChannelCreate = 10`, `RoleDelete = 32`, `MessageDelete = 72` and `MessageBulkDelete = 73`.

## Common mistakes

- Treating a missing `reason` as an error. Discord leaves it out when the moderator gave none.
- Filtering `userId` with the target's ID. It is the moderator's.

## Next steps

- [Moderation](Moderation) and [A Moderation Bot](Moderation-Bot-Example).
- [Events](Events) for the intents each event needs.
