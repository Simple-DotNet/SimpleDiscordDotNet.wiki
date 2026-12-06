# Voice Moderation

Mute, deafen, move and disconnect members who are in a voice channel.

Part of [Moderation](Moderation).

## Before you start

- The member must already be connected to a voice channel. Discord refuses these changes for someone who isn't.
- The bot needs the matching permission: Mute Members, Deafen Members or Move Members.
- This is a server mute or deafen, which is different from the member muting themselves. A server mute stays until you undo it, and it overrides the member's own settings.
- A command class gets the bot by asking for it in its constructor, as `VoiceCommands(DiscordBot bot)` does below. No setup is needed.
- These methods take the server and user IDs as text (`string`). `ctx.GuildId` is already text; use `user.Id.ToString()` for a `ulong`.

## A simple example: mute someone

```csharp
public sealed class VoiceCommands(DiscordBot bot)
{
    [SlashCommand("voicemute", "Mute a member in voice")]
    [RequirePermissions(PermissionFlags.MuteMembers)]
    public async Task VoiceMuteAsync(InteractionContext ctx, DiscordMember target)
    {
        await bot.MuteMemberAsync(ctx.GuildId!, target.User.Id.ToString());
        await ctx.RespondAsync($"Muted {target.DisplayName} in voice.");
    }
}
```

## The four calls

```csharp
string guildId = "123456789012345678";
string userId = "234567890123456789";
string targetChannelId = "456789012345678901";

// Mute and unmute (needs Mute Members)
await bot.MuteMemberAsync(guildId, userId);
await bot.UnmuteMemberAsync(guildId, userId);

// Deafen and undeafen (needs Deafen Members)
await bot.DeafenMemberAsync(guildId, userId);
await bot.UndeafenMemberAsync(guildId, userId);

// Move to another voice channel (needs Move Members, and the bot must be allowed in both channels)
await bot.MoveMemberToVoiceChannelAsync(guildId, userId, targetChannelId);

// Disconnect from voice (needs Move Members)
await bot.DisconnectMemberFromVoiceAsync(guildId, userId);
```

Each returns the updated `DiscordMember?`. A member's own mute and deafen flags are on `member.Mute` and `member.Deaf`. Reading who is in voice needs the `GuildVoiceStates` intent; the `VoiceStateUpdated` event ([Events](Events)) tells you when someone joins, leaves or changes state.

## A medium example: send everyone in voice to the lobby

Discord tells you when people join or leave voice (`VoiceStateUpdated`, which needs the `GuildVoiceStates` intent). This class keeps a list of who is connected, and one command moves all of them to a lobby channel.

```csharp
using System.Collections.Concurrent;

public sealed class VoiceRoom(DiscordBot bot)
{
    // user ID -> nothing. Static, so the event method and the command see the same list.
    private static readonly ConcurrentDictionary<string, byte> InVoice = new();

    [OnVoiceStateUpdated]
    public void Track(VoiceStateUpdateEvent e)
    {
        string user = e.UserId.ToString();
        if (e.ChannelId is null) InVoice.TryRemove(user, out _);
        else InVoice[user] = 0;
    }

    [SlashCommand("lobby", "Move everyone in voice to the lobby")]
    [RequirePermissions(PermissionFlags.MoveMembers)]
    public async Task LobbyAsync(InteractionContext ctx, DiscordChannel lobby)
    {
        string[] everyone = InVoice.Keys.ToArray();
        foreach (string user in everyone)
            await bot.MoveMemberToVoiceChannelAsync(ctx.GuildId!, user, lobby.Id.ToString());

        await ctx.RespondAsync($"Moved {everyone.Length} members.");
    }
}
```

This sketch counts people in every server the bot is in. A real bot would key the list by server (`e.GuildId`).

## Common mistakes

- Calling these for a member who is not in voice: Discord answers with an error, so the call throws `HttpRequestException`.
- Forgetting the `GuildVoiceStates` intent when you track who is in voice.
- Moving a member to a channel the bot can't see or a channel that is not a voice channel.

## Next steps

- [Moderation](Moderation) for bans, kicks, timeouts and roles.
- [Events](Events) for `VoiceStateUpdated`.
