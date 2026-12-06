# Event handler attributes

The attributes that mark a method as an event handler: [OnMemberJoined], [OnMessageCreated] and the rest, plus the owner-only event types.

Part of the [API Reference](API-Reference). Guides: [Events](Events).

### Event handler attributes

Put one of these on a method and the method runs when the event happens. These all derive from `EventAttribute` and have a parameterless constructor. They go on a method and may be repeated on it. Guide: [Events](Events).

| Attribute | Runs when |
|---|---|
| `[OnAuditLogEntryCreated]` | Runs when a new audit log entry appears. |
| `[OnAutoModerationActionExecution]` | Runs when AutoMod takes action. |
| `[OnBanAdded]` | Runs when a user is banned. |
| `[OnBanRemoved]` | Runs when a user is unbanned. |
| `[OnChannelCreated]` | Runs when a channel is created. |
| `[OnChannelDeleted]` | Runs when a channel is deleted. |
| `[OnChannelPinsUpdated]` | Runs when a message is pinned or unpinned. |
| `[OnChannelUpdated]` | Runs when a channel changes. |
| `[OnConnected]` | Runs when the bot connects. |
| `[OnDirectMessage]` | Runs when someone sends the bot a direct message. |
| `[OnDisconnected]` | Runs when the bot loses its connection. The library reconnects by itself. |
| `[OnError]` | Runs when something goes wrong in the library or in an event handler. |
| `[OnGuildAdded]` | Runs when the bot joins a guild. |
| `[OnGuildEmojisUpdated]` | Runs when a guild's emojis change. |
| `[OnGuildReady]` | Runs when a guild's data has finished loading. |
| `[OnGuildRemoved]` | Runs when the bot leaves a guild. The method receives the guild's ID as a string. |
| `[OnGuildScheduledEventCreated]` | Runs when a scheduled event is created. |
| `[OnGuildScheduledEventDeleted]` | Runs when a scheduled event is deleted. |
| `[OnGuildScheduledEventUpdated]` | Runs when a scheduled event changes. |
| `[OnGuildUpdated]` | Runs when a guild's settings change. |
| `[OnInviteCreated]` | Runs when an invite is created. |
| `[OnInviteDeleted]` | Runs when an invite is deleted. |
| `[OnMemberJoined]` | Runs when a member joins a guild. |
| `[OnMemberLeft]` | Runs when a member leaves a guild. |
| `[OnMemberUpdated]` | Runs when a member changes. |
| `[OnMessageCreated]` | Runs when a message is sent. |
| `[OnMessageDeleted]` | Runs when a message is deleted. |
| `[OnMessageUpdated]` | Runs when a message is edited. |
| `[OnMessagesBulkDeleted]` | Runs when many messages are deleted at once. |
| `[OnPollVoteAdded]` | Runs when someone votes on a poll. |
| `[OnPollVoteRemoved]` | Runs when someone removes their poll vote. |
| `[OnPresenceUpdated]` | Runs when someone's online status or activity changes. |
| `[OnReactionAdded]` | Runs when a reaction is added. |
| `[OnReactionRemoved]` | Runs when a reaction is removed. |
| `[OnRoleCreated]` | Runs when a role is created. |
| `[OnRoleDeleted]` | Runs when a role is deleted. |
| `[OnRoleUpdated]` | Runs when a role changes. |
| `[OnSessionResumed]` | Runs when the bot picks up its session again after a brief disconnect. |
| `[OnThreadCreated]` | Runs when a thread is created. |
| `[OnThreadDeleted]` | Runs when a thread is deleted. |
| `[OnThreadMembersUpdated]` | Runs when people join or leave a thread. |
| `[OnThreadUpdated]` | Runs when a thread changes, such as being archived. |
| `[OnTypingStarted]` | Runs when someone starts typing. |
| `[OnVoiceStateUpdated]` | Runs when someone joins, leaves or changes state in a voice channel. |

### Owner-only event attributes

These derive from `OwnerEventAttribute`: events only the app that owns the bot may see. A method with one of these runs only if it is in the app's own assembly or in one named with `TrustAssembly`. The method may take the bot (`DiscordBot`), the event's data, both in that order, or nothing. Guide: [Events](Events).

| Attribute | Runs when |
|---|---|
| `[OnMessageQueueStopped]` | Runs when a message queue stops. Data: MessageQueueStoppedEvent. |
| `[OnServerStageChanged]` | Runs when a busy server's traffic stage changes. Data: ServerStageChangedEvent. |
| `[OnSessionStartsLow]` | Runs when the bot token's fresh gateway logins run low. Data: SessionStartsLowEvent. |
| `[OnShardConnected]` | Runs when a shard connects (READY). Data: ShardConnectionEvent. |
| `[OnShardDisconnected]` | Runs when a shard loses its connection; the library reconnects by itself. Data: ShardConnectionEvent. |
| `[OnShardResumed]` | Runs when a shard picks up its session again after a brief disconnect. Data: ShardConnectionEvent. |
| `[OnStatisticsWarning]` | Runs when a statistics warning is raised. Data: StatisticsWarning. |

### OnCommandErrorAttribute

`sealed class` : `Attribute`. Goes on: method.

Handles every exception from a command, button or modal handler, in place of the default error message. Guide: [Command Errors](Command-Errors).

### OnEventAttribute

`sealed class` : `EventAttribute`. Goes on: method (may repeat).

Runs a method when a `DiscordEvents` event fires. The method takes the event's data as its only parameter, or no parameters. Guide: [Events](Events).

**Constructors**

- `OnEventAttribute(string eventName)`

### OnRawEventAttribute

`sealed class` : `OwnerEventAttribute`

Runs for every gateway event as Discord sent it, or only for one name. Handlers run one at a time, in order. Guide: [Raw Mode](Raw-Mode).

**Constructors**

- `OnRawEventAttribute(string? name = default)`

**Properties**

- `string? Name { get; }` - The dispatch name to run for, for example MESSAGE_CREATE; null for all.

### EventAttribute

`abstract class` : `Attribute`. Goes on: method (may repeat).

The base of [OnEvent] and its shortcuts such as [OnMemberJoined]. Only this library defines them: the source generator reads the event from [OnEvent]'s argument, and from a shortcut's name. Guide: [Events](Events).

**Properties**

- `string EventName { get; }` - The name of the event on DiscordEvents.

---

### OwnerEventAttribute

`abstract class` : `Attribute`. Goes on: method (may repeat).

Base for attributes on events only the app that owns the bot may see: raw gateway events, shard connections, session-start limits, statistics warnings, server traffic stages and message queue stops. Guide: [Events](Events).

---

### OwnerEventKind

`enum`

The owner-only events attribute code can handle. Guide: [Events](Events).

Values: `RawEvent`, `ShardConnected`, `ShardDisconnected`, `ShardResumed`, `SessionStartsLow`, `StatisticsWarning`, `ServerStageChanged`, `MessageQueueStopped`.

---

### OwnerEventDefinition

`sealed class`

One owner-only handler in an `IOwnerEventProvider`: its event, the dispatch name for raw events, and the code. Guide: [Events](Events).

**Constructors**

- `OwnerEventDefinition(OwnerEventKind kind, string? filter, Func<DiscordBot, object, ValueTask> invoke)`

**Properties**

- `string? Filter { get; }` - For RawEvent: the dispatch name to run for, such as MESSAGE_CREATE; null for all.
- `Func<DiscordBot, object, ValueTask> Invoke { get; }`
- `OwnerEventKind Kind { get; }`

---

### OwnerEventRegistry

`static class`

Where generated code lists owner-only handlers. It holds code only, never event data: each bot decides which handlers it runs (only those from its owner's assemblies) and passes them its own events. Guide: [Events](Events).

**Methods**

- `static void Register(IOwnerEventProvider provider)` - Registers the provider's handlers, with the provider's own assembly. Called by generated code.

---

### IOwnerEventProvider

`interface`

The owner-only handlers of one assembly. The source generator writes one, as an internal sealed class, in each assembly with owner-only attributes and registers it with `Register`. Guide: [Events](Events).

**Properties**

- `IReadOnlyList<OwnerEventDefinition> OwnerEvents { get; }`

---
