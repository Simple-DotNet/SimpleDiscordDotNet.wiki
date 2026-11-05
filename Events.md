# Events

Handle Discord events to make your bot interactive and responsive.

## Subscribing to Events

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

Exceptions in these methods go to `DiscordEvents.Error`, so `[OnError]` is a handy place to log them.

The class can be static, have a parameterless constructor, or [receive services](Configuration#dependency-injection).

## Keep Handlers Quick

Handlers run on the gateway's receive loop, so a handler that blocks holds up every event behind it. A long block can even look like a dead connection. Use `async` and `await` for anything slow, and catch exceptions inside async handlers.

```csharp
DiscordEvents.MessageCreated += async (sender, e) =>
{
    try
    {
        await SaveToDatabaseAsync(e.Content);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error handling message: {ex.Message}");
    }
};
```

Slash command and component handlers don't have this limit. They run off the receive loop automatically.

## Connection Events

```csharp
DiscordEvents.Connected += (sender, args) => Console.WriteLine("Ready");
DiscordEvents.SessionResumed += (sender, args) => Console.WriteLine("Resumed, no events were missed");
DiscordEvents.Disconnected += (sender, ex) => Console.WriteLine($"Disconnected: {ex?.Message}");
DiscordEvents.Error += (sender, ex) => Console.WriteLine($"Error: {ex.Message}");
DiscordEvents.Log += (sender, log) => Console.WriteLine($"[{log.Level}] {log.Message}");
```

The library reconnects by itself. `Disconnected` fires once per outage, followed by `SessionResumed` if the session survived or `Connected` if it had to start a new one.

It stops reconnecting only when Discord says retrying can't help, such as with a bad token (4004) or a privileged intent that isn't enabled (4014). `Disconnected` carries the reason.

## Guild Events

```csharp
DiscordEvents.GuildAdded += (sender, e) => Console.WriteLine($"Joined {e.Guild.Name}");
DiscordEvents.GuildUpdated += (sender, e) => Console.WriteLine($"Updated {e.Guild.Name}");
DiscordEvents.GuildRemoved += (sender, guildId) => Console.WriteLine($"Left {guildId}");

// All channels and members for the guild are cached
DiscordEvents.GuildReady += (sender, e) => Console.WriteLine($"{e.Guild.Name} is fully loaded");
```

`GuildAdded` also fires for existing guilds when the bot connects. A Discord outage doesn't count as leaving, so `GuildRemoved` doesn't fire for one and the cached guild stays.

## Message Events

```csharp
DiscordEvents.MessageCreated += async (sender, e) =>
{
    if (e.Author.IsBot) return;

    Console.WriteLine($"{e.Author.Username}: {e.Content}");

    if (e.Content == "!ping")
    {
        await e.Channel.SendMessageAsync("Pong!");
    }
};

DiscordEvents.MessageUpdated += (sender, e) => Console.WriteLine($"Edited {e.MessageId}: {e.Content}");
DiscordEvents.MessageDeleted += (sender, e) => Console.WriteLine($"Deleted {e.MessageId} in {e.ChannelId}");
```

`e.Guild` is null in DMs. Reading `e.Content` requires the `MessageContent` intent.

### Direct Messages

DMs raise `MessageCreated` and `DirectMessageReceived`. Both need the `DirectMessages` intent.

```csharp
DiscordEvents.DirectMessageReceived += (sender, e) =>
{
    Console.WriteLine($"DM from {e.Message.Author.Username}: {e.Message.Content}");
};
```

## Member Events

These need the privileged `GuildMembers` intent.

```csharp
DiscordEvents.MemberJoined += async (sender, e) =>
{
    DiscordChannel? welcome = e.Guild.Channels.FirstOrDefault(c => c.Name == "welcome");
    if (welcome is not null)
    {
        await welcome.SendMessageAsync($"Welcome {e.User.Username}!");
    }
};

DiscordEvents.MemberUpdated += (sender, e) => Console.WriteLine($"Updated {e.User.Username}");
DiscordEvents.MemberLeft += (sender, e) => Console.WriteLine($"{e.User.Username} left {e.Guild.Name}");
```

## Role, Channel and Thread Events

```csharp
DiscordEvents.RoleCreated += (sender, e) => Console.WriteLine($"Role created: {e.Role.Name}");
DiscordEvents.RoleUpdated += (sender, e) => Console.WriteLine($"Role updated: {e.Role.Name}");
DiscordEvents.RoleDeleted += (sender, e) => Console.WriteLine($"Role deleted: {e.Role.Id}");

DiscordEvents.ChannelCreated += (sender, e) => Console.WriteLine($"Channel created: {e.Channel.Name}");
DiscordEvents.ChannelUpdated += (sender, e) => Console.WriteLine($"Channel updated: {e.Channel.Name}");
DiscordEvents.ChannelDeleted += (sender, e) => Console.WriteLine($"Channel deleted: {e.Channel.Name}");

DiscordEvents.ThreadCreated += (sender, e) => Console.WriteLine($"Thread created: {e.Thread.Name}");
DiscordEvents.ThreadMembersUpdated += (sender, e) => Console.WriteLine($"{e.AddedUserIds.Length} joined thread {e.ThreadId}");
DiscordEvents.ChannelPinsUpdated += (sender, e) => Console.WriteLine($"Pins changed in {e.ChannelId}");
```

## Interaction Events

`InteractionCreated` fires for every interaction, before your handler runs. It's useful for logging. Use `[SlashCommand]` and the component attributes to respond.

```csharp
DiscordEvents.InteractionCreated += (sender, e) => Console.WriteLine($"Interaction: {e.Type}");
```

## Other Events

These follow the same pattern. See the `DiscordEvents` class for the full list.

| Event | Fires when |
|-------|-----------|
| `ReactionAdded`, `ReactionRemoved` | A reaction is added or removed |
| `BanAdded`, `BanRemoved` | A user is banned or unbanned |
| `AuditLogEntryCreated` | A new audit log entry appears |
| `VoiceStateUpdated` | A user joins, leaves or changes voice state |
| `PresenceUpdated` | A user's status changes |
| `TypingStarted` | A user starts typing |
| `InviteCreated`, `InviteDeleted` | An invite changes |
| `WebhooksUpdated` | A channel's webhooks change |
| `GuildEmojisUpdated` | A guild's emojis change |
| `AutoModerationActionExecution` | AutoMod takes action |
| `PollVoteAdded`, `PollVoteRemoved` | Someone votes on a poll |
| `ThreadMemberUpdated` | The bot's own membership of a thread changes |
| `ThreadListSynced` | The bot gains access to a channel and receives its active threads |
| `GatewayRateLimited` | Discord rejects a gateway request as too frequent. Member requests are retried for you |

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
| `ReactionAdded`, `ReactionRemoved` | `GuildMessageReactions` | No |
| Guild, channel, role and thread events | `Guilds` | No |
| `ChannelPinsUpdated` | `Guilds` | No |
| `GuildEmojisUpdated` | `GuildEmojisAndStickers` | No |
| `BanAdded`, `BanRemoved`, `AuditLogEntryCreated` | `GuildBans` | No |
| `AutoModerationActionExecution` | `AutoModerationExecution` | No |
| `TypingStarted` | `GuildMessageTyping` | No |
| `PollVoteAdded`, `PollVoteRemoved` | `GuildMessagePolls` | No |
| `InviteCreated`, `InviteDeleted` | `GuildInvites` | No |
| Scheduled event events | `GuildScheduledEvents` | No |

## Next Steps

- [Commands](Commands) - Create slash commands
- [Embeds](Embeds) - Create rich embed messages
- [API Reference](API-Reference) - Full API documentation
