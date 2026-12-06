# Events

React when something happens in Discord: a message is sent, a member joins, a channel changes.

## Before you start

- Discord sends an event only if the bot has the matching intent. Message text needs `MessageContent`, and member events need `GuildMembers`; both are privileged, so also turn them on in the Developer Portal. The full list is under [Required Intents](#required-intents).
- There are two ways to handle an event: put an attribute such as `[OnMemberJoined]` on a method (the simple way), or subscribe to the static `DiscordEvents` class.
- Events about the library itself (raw gateway events, shards, statistics warnings) are owner-only and have their own section below.

## A simple example

Mark a method with the event's attribute. The library finds it and calls it:

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Events;

public sealed class WelcomeBot
{
    [OnMemberJoined]
    public async Task WelcomeAsync(MemberEvent e)
    {
        await e.User.SendDMAsync($"Welcome to {e.Guild.Name}!");
    }
}
```

This needs the `GuildMembers` intent (`DiscordIntents.Guilds | DiscordIntents.GuildMembers`). The rest of this page shows each event, a medium example, and the details.

## A medium example: subscribe in code

Events live on the static `DiscordEvents` class. Subscribe before calling `StartAsync` so you don't miss early events.

Events live on the static `DiscordEvents` class. Subscribe before calling `StartAsync` so you don't miss early events.

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Events;

var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMessages | DiscordIntents.MessageContent)
    .Build();

DiscordEvents.Connected += (sender, args) =>
{
    Console.WriteLine($"Connected as {bot.BotUser?.Username}");
};

await bot.StartAsync();
```

## Event Attributes

You can also mark a method, with no subscribing. Put it in any class. These methods run off the receive loop, so they can safely take their time.

```csharp
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Events;

public sealed class Greeter
{
    [OnMemberJoined]
    public async Task WelcomeAsync(MemberEvent e)
    {
        await e.User.SendDMAsync($"Welcome to {e.Guild.Name}!");
    }

    [OnConnected]
    public void Ready() => Console.WriteLine("Connected!");
}
```

Each attribute is `On` plus the event's name, and the method takes that event's data, or no parameters at all. A wrong type is a compile error, and the message tells you the right one.

**Connection**

| Attribute | Fires when | Method receives |
|-----------|-----------|-----------------|
| `[OnConnected]` | The bot connects | Nothing |
| `[OnSessionResumed]` | The bot picks up after a brief disconnect | Nothing |
| `[OnDisconnected]` | The bot loses its connection | `Exception?` |
| `[OnError]` | Something goes wrong in the library or an event handler | `Exception` |

**Servers**

| Attribute | Fires when | Method receives |
|-----------|-----------|-----------------|
| `[OnGuildReady]` | A server finishes loading | `GuildEvent` |
| `[OnGuildAdded]` | The bot joins a server | `GuildEvent` |
| `[OnGuildUpdated]` | A server's settings change | `GuildEvent` |
| `[OnGuildRemoved]` | The bot leaves a server | `string`, the server's ID |
| `[OnGuildEmojisUpdated]` | A server's emojis change | `GuildEmojisUpdateEvent` |

**Messages and reactions**

| Attribute | Fires when | Method receives |
|-----------|-----------|-----------------|
| `[OnMessageCreated]` | A message is sent | `MessageCreateEvent` |
| `[OnMessageUpdated]` | A message is edited | `MessageUpdateEvent` |
| `[OnMessageDeleted]` | A message is deleted | `MessageEvent` |
| `[OnMessagesBulkDeleted]` | Many messages are deleted at once | `MessageEvent` |
| `[OnDirectMessage]` | Someone DMs the bot | `DirectMessageEvent` |
| `[OnReactionAdded]`, `[OnReactionRemoved]` | A reaction changes | `ReactionEvent` |
| `[OnChannelPinsUpdated]` | A message is pinned or unpinned | `ChannelPinsUpdateEvent` |
| `[OnTypingStarted]` | Someone starts typing | `TypingStartEvent` |
| `[OnPollVoteAdded]` | Someone votes on a poll | `PollVoteAddedEvent` |
| `[OnPollVoteRemoved]` | Someone removes their vote | `PollVoteRemovedEvent` |

**Members and moderation**

| Attribute | Fires when | Method receives |
|-----------|-----------|-----------------|
| `[OnMemberJoined]`, `[OnMemberLeft]`, `[OnMemberUpdated]` | A member changes | `MemberEvent` |
| `[OnBanAdded]`, `[OnBanRemoved]` | A user is banned or unbanned | `BanEvent` |
| `[OnAuditLogEntryCreated]` | A new audit log entry appears | `AuditLogEvent` |
| `[OnAutoModerationActionExecution]` | AutoMod takes action | `AutoModerationActionExecutionEvent` |
| `[OnPresenceUpdated]` | Someone's status or activity changes | `PresenceUpdateEvent` |
| `[OnVoiceStateUpdated]` | Someone joins, leaves or changes state in voice | `VoiceStateUpdateEvent` |

**Channels, roles and threads**

| Attribute | Fires when | Method receives |
|-----------|-----------|-----------------|
| `[OnChannelCreated]`, `[OnChannelUpdated]`, `[OnChannelDeleted]` | A channel changes | `ChannelEvent` |
| `[OnRoleCreated]`, `[OnRoleUpdated]`, `[OnRoleDeleted]` | A role changes | `RoleEvent` |
| `[OnThreadCreated]`, `[OnThreadUpdated]`, `[OnThreadDeleted]` | A thread changes | `ThreadEvent` |
| `[OnThreadMembersUpdated]` | People join or leave a thread | `ThreadMembersUpdateEvent` |

**Invites and scheduled events**

| Attribute | Fires when | Method receives |
|-----------|-----------|-----------------|
| `[OnInviteCreated]` | An invite is created | `InviteCreateEvent` |
| `[OnInviteDeleted]` | An invite is deleted | `InviteDeleteEvent` |
| `[OnGuildScheduledEventCreated]` | A scheduled event is created | `GuildScheduledEventCreatedEvent` |
| `[OnGuildScheduledEventUpdated]` | A scheduled event changes | `GuildScheduledEventUpdatedEvent` |
| `[OnGuildScheduledEventDeleted]` | A scheduled event is deleted | `GuildScheduledEventDeletedEvent` |

Many events need a matching intent, or Discord won't send them. See [Required Intents](#required-intents).

`[OnCommandError]` is also an attribute; it handles errors from commands and is covered in [Commands](Commands).

### Handling Several Events

Stack attributes to run one method for several events. Take no parameters when the events send different data.

```csharp
[OnBanAdded]
[OnBanRemoved]
public void BansChanged() => Console.WriteLine("The ban list changed");
```

### Rarer Events

Anything else on `DiscordEvents`, such as stage instances, webhooks and integrations, works with `[OnEvent]`:

```csharp
[OnEvent(nameof(DiscordEvents.WebhooksUpdated))]
public void OnWebhooks(WebhooksUpdateEvent e) => Console.WriteLine("Webhooks changed");
```

Exceptions in these methods go to `DiscordEvents.Error`, so `[OnError]` is a handy place to log them. A handler that throws does not stop the handlers after it, or the bot: each handler is called on its own, and an exception in an `Error` or `Log` handler is ignored. A command's own errors are handled by `[OnCommandError]` (see [Commands](Commands)).

The class can be static, have a parameterless constructor, or [receive services](Configuration#dependency-injection).

## Keep Handlers Quick

Handlers run on the gateway's receive loop, so a handler that blocks holds up every event behind it. A long block can even look like a dead connection. Use `async` and `await` for anything slow, and catch exceptions inside async handlers.

```csharp
DiscordEvents.MessageCreated += async (sender, e) =>
{
    try
    {
        await Task.Delay(100); // slow work, such as saving e.Content to a database
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error handling message: {ex.Message}");
    }
};
```

Slash command and component handlers don't have this limit. They run off the receive loop automatically.

## More event examples

Examples of each group of events written with `DiscordEvents` (connection, servers, messages, members, roles, channels, threads and interactions) are on [Event Examples](Event-Examples).

## Other Events

These follow the same pattern. Those without an attribute of their own work with `[OnEvent(nameof(DiscordEvents.Name))]`. See the `DiscordEvents` class for the full list.

| Event | Fires when |
|-------|-----------|
| `ReactionAdded`, `ReactionRemoved` | A reaction is added or removed |
| `ReactionsCleared` | Every reaction is removed from a message (receives `MessageEvent`) |
| `ReactionsClearedForEmoji` | Every reaction of one emoji is removed from a message |
| `BanAdded`, `BanRemoved` | A user is banned or unbanned |
| `AuditLogEntryCreated` | A new audit log entry appears |
| `VoiceStateUpdated` | A user joins, leaves or changes voice state |
| `PresenceUpdated` | A user's status changes |
| `TypingStarted` | A user starts typing |
| `InviteCreated`, `InviteDeleted` | An invite changes |
| `WebhooksUpdated` | A channel's webhooks change |
| `GuildEmojisUpdated` | A guild's emojis change |
| `GuildMembersChunk` | A part of a server's member list arrives (see below) |
| `BotUserUpdated` | The bot's own user changes |
| `AutoModerationActionExecution` | AutoMod takes action |
| `AutoModerationRuleCreated`, `AutoModerationRuleUpdated`, `AutoModerationRuleDeleted` | An AutoMod rule changes |
| `PollVoteAdded`, `PollVoteRemoved` | Someone votes on a poll |
| `StageInstanceCreated`, `StageInstanceUpdated`, `StageInstanceDeleted` | A stage changes |
| `GuildScheduledEventUserAdded`, `GuildScheduledEventUserRemoved` | A user subscribes to or leaves a scheduled event |
| `IntegrationCreated`, `IntegrationUpdated`, `IntegrationDeleted`, `GuildIntegrationsUpdated` | A server's integrations change |
| `VoiceServerUpdated` | A voice server is updated for a server |
| `GuildJoinRequestCreated`, `GuildJoinRequestUpdated`, `GuildJoinRequestDeleted` | A join request changes |
| `ThreadMemberUpdated` | The bot's own membership of a thread changes |
| `ThreadListSynced` | The bot gains access to a channel and receives its active threads |
| `GatewayRateLimited` | Discord rejects a gateway request as too frequent. Member requests are retried for you |

### Member list chunks

`GuildMembersChunk` carries one part of a member list the bot asked Discord for (`GuildId`, `Members`, `ChunkIndex`, `ChunkCount`). Its `Nonce` is the tag of the request the chunk answers, or `null` when the request had none. The library's own request for a server's full member list carries a nonce, and only a chunk with it ends the wait for that list; a request your app sends with raw gateway sends may carry a nonce of its own (up to 32 bytes), so you can tell your chunks from the library's.

## Owner-Only Events

Raw gateway events, shard connections, login limits, statistics warnings, traffic stages and message queue stops are for the app that owns the bot. Their attributes (`[OnRawEvent]`, `[OnShardConnected]`, `[OnStatisticsWarning]` and so on) run only for code in your own project. See [Owner Events](Owner-Events).

## Unsubscribing

Keep a reference to your handler so you can remove it:

```csharp
void OnGuildAdded(object? sender, GuildEvent e) => Console.WriteLine(e.Guild.Name);

DiscordEvents.GuildAdded += OnGuildAdded;
DiscordEvents.GuildAdded -= OnGuildAdded;
```

`DiscordEvents.UnsubscribeAll()` removes every handler, which is useful at shutdown.

## Required Intents

| Event | Required intent | Privileged |
|-------|----------------|-----------|
| `MessageCreated` in guilds | `GuildMessages` | No |
| `MessageCreated` in DMs, `DirectMessageReceived` | `DirectMessages` | No |
| Message text in `e.Content` | `MessageContent` | Yes |
| `MemberJoined`, `MemberUpdated`, `MemberLeft` | `GuildMembers` | Yes |
| `PresenceUpdated` | `GuildPresences` | Yes |
| `VoiceStateUpdated` | `GuildVoiceStates` | No |
| `ReactionAdded`, `ReactionRemoved`, `ReactionsCleared`, `ReactionsClearedForEmoji` | `GuildMessageReactions` | No |
| Guild, channel, role and thread events | `Guilds` | No |
| `ChannelPinsUpdated` | `Guilds` | No |
| `GuildEmojisUpdated` | `GuildEmojisAndStickers` | No |
| `BanAdded`, `BanRemoved`, `AuditLogEntryCreated` | `GuildBans` (Discord now calls it Guild Moderation) | No |
| `AutoModerationActionExecution` | `AutoModerationExecution` | No |
| `AutoModerationRuleCreated`, `...Updated`, `...Deleted` | `AutoModerationConfiguration` | No |
| `GuildMembersChunk` | `GuildMembers` | Yes |
| `TypingStarted` | `GuildMessageTyping` | No |
| `PollVoteAdded`, `PollVoteRemoved` | `GuildMessagePolls` | No |
| `InviteCreated`, `InviteDeleted` | `GuildInvites` | No |
| Scheduled event events | `GuildScheduledEvents` | No |

## Common mistakes

- Reading `e.Content` as empty because the `MessageContent` intent is missing.
- Subscribing to a `DiscordEvents` event inside a short-lived object and never unsubscribing. The event is static, so the object is never freed. Use attributes, or unsubscribe.
- Blocking inside a `DiscordEvents` handler (see Keep Handlers Quick).
- Replying to the bot's own messages in a `MessageCreated` handler, which loops. Check `e.Author.IsBot` first.

## Next Steps

- [Commands](Commands) - Create slash commands
- [Embeds](Embeds) - Create rich embed messages
- [API Reference](API-Reference) - Full API documentation
