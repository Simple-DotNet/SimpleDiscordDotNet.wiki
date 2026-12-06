# A Moderation Bot

A small, complete moderation bot: a `/ban` command, a `/timeout` command and an `/audit` command that lists recent entries.

Part of [Moderation](Moderation).

## Before you start

- Intents: `Guilds` is enough for the commands. Add `GuildMembers` only if you also want members in the cache.
- In the Developer Portal the bot needs no privileged intent for this example.
- In the server the bot needs Ban Members, Moderate Members and View Audit Log, and its role must sit above the members it moderates.
- The commands use `[RequirePermissions(...)]`, so Discord hides them from people without that permission. See [Permissions](Permissions).

## Program.cs

```csharp
using SimpleDiscordNet;

string token = Environment.GetEnvironmentVariable("DISCORD_TOKEN")
    ?? throw new InvalidOperationException("Set DISCORD_TOKEN first.");

DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds)
    .WithCommandRegistration(SimpleDiscordNet.Commands.CommandRegistration.PerServer) // changes show at once
    .Build();

await bot.StartAsync();
await Task.Delay(Timeout.Infinite);
```

`PerServer` registers the commands in each server the bot is in, so new commands show up straight away while you build. See [Commands](Commands) for the global option.

## ModCommands.cs

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Entities;
using SimpleDiscordNet.Primitives;

public sealed class ModCommands(DiscordBot bot)
{
    [SlashCommand("ban", "Ban a member from the server")]
    [RequirePermissions(PermissionFlags.BanMembers)]
    [Ephemeral]
    public async Task BanAsync(
        InteractionContext ctx,
        [CommandOption("user", "Who to ban")] DiscordUser user,
        [CommandOption("reason", "Why")] string? reason = null,
        [CommandOption("delete_days", "Days of messages to delete (0 to 7)", MinValue = 0, MaxValue = 7)] int deleteDays = 1)
    {
        try
        {
            await bot.BanMemberAsync(ctx.GuildId!, user.Id.ToString(), deleteDays, reason: reason ?? "No reason given");
            await ctx.RespondAsync($"Banned {user.Username}.");
        }
        catch (HttpRequestException ex)
        {
            await ctx.RespondAsync($"I could not ban {user.Username}: {ex.Message}");
        }
    }

    [SlashCommand("timeout", "Time a member out for a while")]
    [RequirePermissions(PermissionFlags.ModerateMembers)]
    [Ephemeral]
    public async Task TimeoutAsync(
        InteractionContext ctx,
        [CommandOption("member", "Who to time out")] DiscordMember member,
        [CommandOption("minutes", "How long", MinValue = 1, MaxValue = 40320)] int minutes)
    {
        await member.TimeoutAsync(TimeSpan.FromMinutes(minutes));
        await ctx.RespondAsync($"{member.DisplayName} is timed out for {minutes} minutes.");
    }

    [SlashCommand("audit", "Show the latest audit log entries")]
    [RequirePermissions(PermissionFlags.ViewAuditLog)]
    [Ephemeral]
    public async Task AuditAsync(InteractionContext ctx)
    {
        DiscordAuditLog? log = await bot.GetAuditLogAsync(ctx.GuildId!, limit: 5);
        if (log is null || log.audit_log_entries.Length == 0)
        {
            await ctx.RespondAsync("No audit log entries.");
            return;
        }

        EmbedBuilder embed = new EmbedBuilder().WithTitle("Recent audit log entries").WithColor(DiscordColor.Blurple);
        foreach (DiscordAuditLogEntry entry in log.audit_log_entries)
        {
            var action = (AuditLogAction)entry.action_type;
            DiscordUser? who = log.users?.FirstOrDefault(u => u.Id.ToString() == entry.user_id);
            embed.AddField(action.ToString(), $"By {who?.Username ?? "unknown"}\nTarget: <@{entry.target_id}>\nReason: {entry.reason ?? "none"}");
        }

        await ctx.RespondAsync(embed: embed);
    }
}
```

## How it works

- The source generator finds `[SlashCommand]` methods and registers them for you. The class gets the bot from its constructor.
- `[Ephemeral]` makes every reply visible only to the person who ran the command.
- A `DiscordUser` or `DiscordMember` parameter becomes a "pick a user" option. The library fills it in, including the member's roles for `DiscordMember`.
- `MinValue` and `MaxValue` on `[CommandOption]` make Discord's own option box refuse numbers outside the range.
- `ban` throws `HttpRequestException` when Discord refuses (the bot's role is too low, for instance), and the command tells the moderator why.

## Next steps

- [Moderation](Moderation), [Voice Moderation](Voice-Moderation), [Audit Logs](Audit-Logs)
- [Commands](Commands) for options, checks and cooldowns.
