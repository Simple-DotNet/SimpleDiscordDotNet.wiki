# Generator Errors: Checks and Events

Build errors about checks, cooldowns and server lists, event handlers, owner events, error handlers and shard data. Part of [Generator Errors](Generator-Errors), which lists every SDN number.

## Before you start

- Every SDN error is a real error: the build fails until you fix it.
- In each example, the first block is the mistake and the second the fix. They assume `using SimpleDiscordNet.Commands;`.

### SDN011

**Unknown event, or wrong event handler parameters.** `[OnEvent("Name")]` and the shortcuts such as `[OnMemberJoined]` connect a method to an event of the bot. The name must be an event, and the method takes that event's data as its only parameter, or nothing. See [Events](Events).

<!-- check: wrong SDN011 -->
```csharp
public class Listeners
{
    [OnEvent("MemberArrived")]     // there is no such event
    public void Arrived() { }
}
```

Fix: use the right event name, or one of the shortcuts.

```csharp
public class Listeners
{
    [OnConnected]
    public void Connected() => Console.WriteLine("Online");
}
```

### SDN012

**Wrong or extra `[OnCommandError]` method.** The error handler takes exactly an `InteractionContext` and an `Exception`, and there is only one per project. See [Command Errors](Command-Errors).

<!-- check: wrong SDN012 -->
```csharp
public class Errors
{
    [OnCommandError]
    public Task OnError(InteractionContext ctx) => ctx.RespondAsync("Oops");   // no exception parameter
}
```

Fix:

```csharp
public class Errors
{
    [OnCommandError]
    public Task OnError(InteractionContext ctx, Exception ex) => ctx.RespondAsync("Oops", ephemeral: true);
}
```

### SDN013

**`[ShardContext]` used wrongly.** `[ShardContext]` fills a parameter with the shard data your bot's owner shares for the server. It only works on command, menu, button, select, modal and autocomplete handlers, and the parameter has to be `ShardInfo?` (nullable, because it is `null` when nothing is shared). See [Sharding](Sharding).

<!-- check: wrong SDN013 -->
```csharp
using SimpleDiscordNet.Sharding;

public class ShardCommands
{
    [SlashCommand("shard", "Which shard")]
    public string Shard([ShardContext] ShardInfo shard) => "x";   // not nullable
}
```

Fix: make it nullable.

```csharp
using SimpleDiscordNet.Sharding;

public class ShardCommands
{
    [SlashCommand("shard", "Which shard")]
    public string Shard([ShardContext] ShardInfo? shard) => shard?.Id is int id ? $"Shard {id}" : "No shard data";
}
```

### SDN016

**Unknown owner event, or wrong parameters.** [Owner events](Owner-Events) take the bot, the event's data, both in that order, or nothing.

<!-- check: wrong SDN016 -->
```csharp
public static class Wrong
{
    [OnRawEvent]
    public static void Seen(RawGatewayEvent e, DiscordBot bot) { }   // the bot comes first
}
```

Fix:

```csharp
public static class Right
{
    [OnRawEvent]
    public static void Seen(DiscordBot bot, RawGatewayEvent e) { }
}
```

### SDN032

**`[RequirePermissions]` on a method with no member.** The attribute checks the member's Discord permissions, so it belongs on a command, menu command, button, select, modal or autocomplete handler. On an event handler or an error handler there is no member.

<!-- check: wrong SDN032 -->
```csharp
public class Events
{
    [RequirePermissions(PermissionFlags.BanMembers)]
    [OnConnected]
    public void Connected() { }
}
```

Fix: remove the attribute.

```csharp
public class Events
{
    [OnConnected]
    public void Connected() { }
}
```

### SDN033

**`[ServerList]` without a list name.** A server list with no name would limit nothing and leave the command in every server, so it is an error and not a quiet mistake.

<!-- check: wrong SDN033 -->
```csharp
public class Lists
{
    [ServerList]
    [SlashCommand("vip", "VIP")]
    public string Vip() => "x";
}
```

Fix: give the name of a list.

```csharp
public class Lists
{
    [ServerList("premium")]
    [SlashCommand("vip", "VIP")]
    public string Vip() => "x";
}
```

### SDN034

**`[Cooldown]` with seconds that can't work.** The seconds must be a number from 0 up to 100 years. A negative number, not-a-number or infinity is reported, because it would refuse everyone or never end.

<!-- check: wrong SDN034 -->
```csharp
public class Pace
{
    [Cooldown(-5)]
    [SlashCommand("slow", "Slow")]
    public string Go() => "x";
}
```

Fix:

```csharp
public class Pace
{
    [Cooldown(5)]
    [SlashCommand("slow", "Slow")]
    public string Go() => "x";
}
```

### SDN035

**Check on a method that isn't an interaction handler.** `[RequireRole]`, `[Cooldown]`, `[RequireOwner]` and the other checks only run for commands, menu commands, components, modals and autocomplete. On an event, owner event or error handler they would only look like a limit, so they are errors.

<!-- check: wrong SDN035 -->
```csharp
public class Listener
{
    [RequireOwner]
    [OnConnected]
    public void Connected() { }
}
```

Fix: remove the check from the event handler. Do the check inside the method if you need one.

```csharp
public class Listener
{
    [OnConnected]
    public void Connected() { }
}
```

### SDN015

**`[ServerList]` on a grouped command.** Same reason as SDN014: put the server list on the group class.

<!-- check: wrong SDN015 -->
```csharp
[SlashCommandGroup("music", "Music")]
public class Music
{
    [ServerList("music")]
    [SlashCommand("play", "Play")]
    public string Play() => "Playing";
}
```

Fix:

```csharp
[ServerList("music")]
[SlashCommandGroup("music", "Music")]
public class Music
{
    [SlashCommand("play", "Play")]
    public string Play() => "Playing";
}
```

### SDN017

**Global command with a server list.** A global command is in every server, so it can't also be limited to some. Use one or the other.

<!-- check: wrong SDN017 -->
```csharp
public class Both
{
    [Global]
    [ServerList("premium")]
    [SlashCommand("vip", "VIP only")]
    public string Vip() => "Welcome";
}
```

Fix: remove `[Global]`. `[ServerList]` already limits where the command exists. See [Command Registration](Command-Registration).

```csharp
public class Both
{
    [ServerList("premium")]
    [SlashCommand("vip", "VIP only")]
    public string Vip() => "Welcome";
}
```

## Next

- [Generator Errors](Generator-Errors): the list of every number
- [Command Checks and Cooldowns](Command-Checks-and-Cooldowns)
