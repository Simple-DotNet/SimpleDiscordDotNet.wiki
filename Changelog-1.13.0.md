# Changelog 1.13.0

The latest release is described in [Changelog 1.13.1](Changelog-1.13.1); this page describes what changed in 1.13.0.

What is new in SimpleDiscordDotNet 1.13.0 compared with 1.12.0. This is an additive release: there are no breaking changes, and existing bots need no code changes. The hosted guild cache is opt-in.

## Before you update

- **Nothing is required for an existing bot.** `CacheGuildData` stays off by default, and the new diagnostics are read-only.
- **Using server hosting and want the cache?** Set `CacheGuildData = true` and give the bot the **Server Members** intent. If you want scheduled-event changes reflected in the cache, also request `DiscordIntents.GuildScheduledEvents`.
- **Diagnostics are not a hot path.** `ServerHosting.GuildCaches` snapshots the stores and decodes their area blobs on each read. Use it in tests, status tools and raw-mode development, not in a tight loop.

## New features

### Hosted guild cache

`ServerHostingOptions.CacheGuildData` makes the host keep a live copy of each served server's data: the guild, channels, threads, roles, emojis, stickers, scheduled events, soundboard sounds, stage instances and members. It is built from the bot's gateway events and rebuilt when a later `GUILD_CREATE` arrives.

- **Logins come from the store.** A client's `GUILD_CREATE` is composed without Discord guild calls. Servers with a complete member list and 250 members or fewer include every member; larger or incomplete stores send the bot's member and mark the login `large`.
- **Whole-server member requests stay off the bot's shard.** The host reads the member list once, keeps it in blocks of 1,000, and answers op 8 with the client's nonce. A client of this library that advertised the member codec receives one binary columnar message per block; other clients receive ordinary `GUILD_MEMBERS_CHUNK` events of at most 100 members.
- **Answers are bounded, not unbounded buffering.** `MaxMemberAnswerBytes` (default 64 MiB) limits a stored member answer waiting for one connection. An answer over the budget, or a failed read, is passed to Discord instead; the client still gets its members, and the login is unaffected.
- **Live changes reach the next answer.** Member, channel, role, thread, emoji, scheduled-event, stage and soundboard changes are applied to the store; an older chunk cannot follow a newer event. A resume replays both JSON and binary frames.
- **Security is unchanged and tested.** Each credential remains bound to one server. Cross-guild REST and command calls are refused, a fake `managedGuildId` does not move the host binding, fake gateway guild IDs are dropped, and events are dispatched only to the matching server's client.

### Cache diagnostics

`ServerHosting.GuildCaches` returns a `HostedGuildCacheInfo` for each guild store the host currently keeps. It is intended for tests, status tools and raw-mode development.

| Group | Fields |
|---|---|
| Store state | `GuildId`, `StorePresent`, `Unavailable`, `MembersComplete`, `Generation` |
| Stored data counts | `MemberCount`, `Channels`, `Threads`, `Roles`, `Emojis`, `Stickers`, `ScheduledEvents`, `SoundboardSounds`, `StageInstances` |
| Login answers | `LoginStoreHits`, `LoginRestBuilds` |
| Op-8 answers | `Op8Requests`, `Op8StoreAnswers`, `Op8Forwarded` |
| Member reads | `MemberReadAttempts`, `MemberReadFailures`, `LastMemberReadUtc` |
| Event application | `EventsApplied`, `LastEventUtc` |

Counters live for the host process; a guild's entry is removed with its client/store. The report exposes counts only, never member identities or credentials.

```csharp
foreach (HostedGuildCacheInfo cache in bot.Hosting!.GuildCaches)
{
    Console.WriteLine(
        $"{cache.GuildId}: {cache.MemberCount} members, complete={cache.MembersComplete}, "
        + $"reads={cache.MemberReadAttempts}/{cache.MemberReadFailures}, "
        + $"op8 store/forwarded={cache.Op8StoreAnswers}/{cache.Op8Forwarded}");
}
```

## Upgrade notes

- `CacheGuildData` remains `false` by default. Turn it on per host; no client changes are needed.
- `MaxMemberAnswerBytes` is the only new tuning knob for stored answers. `0` continues to turn store answers off.
- `GuildCaches` and `HostedGuildCacheInfo` are new public types on the hosting surface. They are diagnostics; no production monitoring guarantee is implied.
- No commands need re-syncing, no attributes changed, and no interfaces changed.

## Verification

- Windows suite: **1998 passed, 3 skipped, 0 failed**.
- Linux suite in a .NET 10 SDK Docker container: **1999 passed, 2 skipped, 0 failed**.
- Native AOT Linux publish/run of a sample using `HostedGuildCacheInfo` and `GuildCaches`: **PASS**.
- Live hosted-cache verification against Discord: 7-member and 2,863-member guilds; 3 REST pages, 29 JSON chunks, 3 binary frames; one member read, zero failures; 21/21 and 2/2 op-8 answers from the store, zero forwarded.
- Live command/menu/button, message, embed, poll, reaction, thread, attachment, member-update, channel, role, emoji and scheduled-event checks passed. Thread and attachment checks needed Admin on the test guild; scheduled events needed the `GuildScheduledEvents` intent.
- Resume was verified by forcing a TCP reset inside the host's resume window: the client logged `Session resumed` and `SessionResumed` fired.

## Known limits

- Stage-instance and soundboard live changes were not exercised because they need voice/stage actions and the voice-states intent; the store and unit tests cover their areas.
- The 10k and 100k numbers remain synthetic measurements; the live large-guild run used 2,863 members.
- Member joins/leaves were not live-tested (member updates were); the event paths are the same.
- A `GuildReady` event for a large guild depends on the client's own member load (`AutoLoadFullGuildData`), not on the host.

## See also

- [Server Hosting](Server-Hosting) — cache behavior and the logging example
- [Hosting Limits](Hosting-Limits) — `MaxMemberAnswerBytes` and the connection limits
- [API: Hosting](API-Hosting#serverhosting) — `GuildCaches` and `HostedGuildCacheInfo`
- [Changelog 1.12.0](Changelog-1.12.0) — the previous release
