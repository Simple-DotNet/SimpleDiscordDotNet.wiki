# Changelog 1.11.0

What 1.11.0 added and changed compared with 1.10.17. This is an older release: the latest is described in [Changelog 1.13.1](Changelog-1.13.1), with the intermediate [Changelog 1.12.0](Changelog-1.12.0) for what changed when you update from 1.11.0. Some things named below no longer exist in 1.13.0 (for example `[GuildOnly]` and `[AllowInDMs]`); the 1.12 page lists them.

## Before you update

1. **Re-sync your commands.** The first start after the update sends your command list again. `ulong` parameters are now string options, because Discord's integer options cannot hold a snowflake (an ID). Context menu commands are registered with the empty description Discord requires.
2. **Running a cluster (distributed sharding)? Update every node together.** Cluster traffic now requires a secret derived from the bot token. The mode is experimental, and there is no automatic coordinator failover in this release.
3. **Do you implement `IDiscordBot` or `IDiscordContextOperations` yourself** (for tests, for example)? They gained members: `RateLimitMonitor`, optional `reason` parameters on the kick, ban, unban and timeout methods, and the new thread, poll, search and emoji methods.

## Upgrade notes

- **`[CommandOption]`:** `Required`, `MinLength`, `MaxLength`, `MinValue` and `MaxValue` are not nullable any more. Code that compiled before still compiles.
- **Channel creation:** the `permissionOverwrites` parameter is now `ChannelPermissionOverwrite[]?`. Code that passed an `object` must build `ChannelPermissionOverwrite` values.
- **Pins:** pinning needs Discord's `PinMessages` permission, not `ManageMessages`. `GetPinnedMessagesAsync` uses Discord's current routes and returns every pin.
- **Forum posts:** `WithForumPost` goes to Discord's thread route, so the returned message's `ChannelId` is the new post's thread.
- **`TextInput`:** the `label` argument is optional. Discord deprecated it; wrap the input in a `Label` instead.
- **Option defaults:** a command parameter's default value applies when the option is omitted. `int age = 18` used to arrive as 0.
- **`[CommandChoice]`** failed to compile before and now works. `CommandChoice.Create` builds a choice for autocomplete.
- **`DiscordBot.FromOptions`** registers your generated commands, which it used to skip.
- **Handler classes** whose only public constructor takes parameters get them from `WithServices`, instead of being a compile error.
- **`DiscordRole.Guild`** is no longer `required`.
- **POST requests are not retried on 5xx replies**, because Discord may already have done the work. Handle those errors yourself where it matters.
- **`GuildRemoved` no longer fires** when a server is only temporarily unavailable during a Discord outage.
- **`WithGatewayDebug()` output** goes through the logger at Debug level, not the console.
- **The project no longer builds a package on every build.** Use `dotnet pack`.
- **Gateway member limits:** Discord allows one full member request per server every 30 seconds. Rejected requests are retried after the wait Discord asks for.
- **Threads** stay in the cache as they are created, updated and deleted.

## New features

- **Checks:** `[Cooldown]`, `[RequireRole]`, `[RequireBotPermissions]` and `[RequireOwner]` run before a handler and tell the user why it failed. See [Command Checks and Cooldowns](Command-Checks-and-Cooldowns).
- **Enum options** become a list of choices. **Handlers can return a reply** (a string, `EmbedBuilder` or `MessageBuilder`, or a `Task` of one). See [Command Options](Command-Options) and [Auto-Defer and Responses](Auto-Defer-and-Responses).
- **Data in component IDs:** `[ButtonHandler("vote:{pollId}:{choice}")]` binds parts of the ID to parameters. See [Component IDs and Templates](Component-IDs-and-Templates).
- **Questions and pages:** `ctx.ConfirmAsync()`, `ctx.ChooseAsync()` and `ctx.PaginateAsync()`. See [Interactive Questions](Interactive-Questions).
- **Event attributes:** `[OnMemberJoined]`, `[OnMessageCreated]` and others, plus `[OnEvent]` for any event. See [Events](Events).
- **Services in handlers:** constructor injection with `WithServices`. **Errors and help:** `[OnCommandError]` and `[assembly: GenerateHelp]`. See [Help Command](Help-Command).
- **Compile errors point at the file and line.** See [Generator Errors](Generator-Errors).
- **Forms:** define a modal as a class with `[Modal]` and field attributes such as `[ModalText]`, `[ModalSelect]`, `[ModalCheckbox]` and `[ModalFile]`; open it with `ctx.OpenModalAsync<TForm>()` and receive it filled in through `[ModalHandler]`. See [Modals](Modals).
- **Where commands work:** `[GuildOnly]`, `[AllowInDMs]` and `[UserInstallable]`.
- **Translations:** `[Localized]` on commands, groups, parameters and context menu commands. See [Command Translations](Command-Translations).
- **Polls:** `WithPoll`, `PollBuilder`, `EndPollAsync` and `GetPollVotersAsync`.
- **Threads and forum posts:** `CreateThreadAsync`, `CreateForumPostAsync`, `GetArchivedThreadsAsync` and `GetActiveThreadsAsync`. Channels expose forum tags and thread details.
- **Layout messages** (Components V2) with `WithText`, `WithContainer`, `WithSection`, `WithGallery` and `WithSeparator`. See [Layout Messages](Layout-Messages).
- **More actions:** `ForwardAsync`, `UnpinAsync`, `SearchMembersAsync`, `SearchMessagesAsync`, `BulkBanAsync` and application emoji methods.
- **Permissions:** `PermissionFlags` has `PinMessages`, `SendPolls`, `CreateEvents`, `CreateGuildExpressions`, `BypassSlowmode`, `UseExternalApps` and more.
- **Events:** `ChannelPinsUpdated`, `ThreadMemberUpdated`, `ThreadMembersUpdated`, `ThreadListSynced` and `GatewayRateLimited`.
- **Hidden channels:** `DiscordChannel.IsObfuscated` detects channels Discord hides from the bot.

## Fixed

- **Entities and cache:** parsing of users, members, roles, guilds and audit logs that failed or lost data on real gateway payloads; messages in DMs and uncached channels now reach handlers; member, channel and role lookups are dictionary lookups; live collections raise change notifications for bulk updates.
- **Gateway:** connection handling was rewritten. Resume uses `resume_gateway_url`, close codes follow Discord's rules, heartbeat requests are answered, the first heartbeat is jittered, fatal close codes stop reconnecting, and outgoing commands respect the 120 per 60 seconds send limit.
- **REST:** rate limits are tracked per resource, and the library follows the current pin routes.
- **Commands:** command parameters, modal parsing, `[CommandChoice]` and async autocomplete, and context menu commands.
- **Sharding:** cluster traffic is authenticated, and `max_concurrency` is honored.
- **Quality:** an automated test suite, a Native AOT smoke test and CI that runs both.

## See also

- [Changelog 1.13.1](Changelog-1.13.1), the latest release.
- [Changelog 1.12.0](Changelog-1.12.0), the previous release.
- [Version History](Version-History), for releases before 1.11.0.
