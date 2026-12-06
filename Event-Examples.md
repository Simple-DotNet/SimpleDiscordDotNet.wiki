# Event Examples

Short examples for each group of events, written as `DiscordEvents` subscriptions.

Part of [Events](Events).

## Before you start

- Each event needs the right intent. See [Required Intents](Events#required-intents).
- Subscribe before `StartAsync`, and keep handlers quick (see [Events](Events#keep-handlers-quick)).
- You can write the same thing with an attribute, for example `[OnMessageCreated]` instead of `DiscordEvents.MessageCreated +=`.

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

## Next steps

- [Events](Events) for the attributes, intents and every event
- [Commands](Commands) for slash commands
