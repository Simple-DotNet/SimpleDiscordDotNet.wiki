# Message Queues

Send many short lines to a channel (logs, join notices, scores) as a few messages instead of one call each.

## Before you start

- A queue is for text only. For embeds, buttons or files, send with `channel.SendMessageAsync` ([Channels](Entity-Channels)).
- The bot needs permission to send messages in the channel. If Discord refuses (403 or 404), the channel's queue stops and `MessageQueueStopped` is raised (see below).
- Why use it: Discord limits how fast a bot may call it (50 calls per second for the whole bot, and per-route limits such as one per channel). A bot that sends one message per event can hit those limits during a busy moment. A queue joins the lines that arrive close together, so a burst of 100 lines costs a handful of calls. See [Rate Limit Monitoring](Rate-Limit-Monitoring).

## A simple example

```csharp
using SimpleDiscordNet;

public sealed class JoinLogger(DiscordBot bot)
{
    private const ulong LogChannelId = 345678901234567890;

    [SimpleDiscordNet.Commands.OnMemberJoined]
    public void Joined(SimpleDiscordNet.Events.MemberEvent e)
    {
        // Returns at once. The line goes out with the others that arrive in the next two seconds.
        bot.EnqueueMessage(LogChannelId, $"{e.User.Username} joined {e.Guild.Name}");
    }
}
```

`EnqueueMessage(channelId, text)` returns `true` when the line was taken. It returns `false` when the queue is full and set to refuse new lines, or when the bot is stopping or disposed.

## How lines are joined

Each channel has its own queue. A message is sent when the first of these happens:

1. `MaxLines` lines are waiting (default 20).
2. `FlushAfter` has passed since the queue took up the first line of the message (default 2 seconds).
3. The next line would take the message past Discord's 2,000 characters.

Lines are put together with `Separator` (default a new line). A single line longer than 2,000 characters is split over several messages.

Mentions in the text do not ping anyone by default, so text from users or logs can't ping `@everyone`. Set `AllowMentions` to allow it.

When the bot stops (`StopAsync` or `DisposeAsync`), everything waiting is sent first, for up to 10 seconds.

## Settings

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Messaging;

DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds)
    // Defaults for every channel
    .WithMessageQueueDefaults(new MessageQueueSettings { MaxLines = 30, FlushAfter = TimeSpan.FromSeconds(1) })
    .Build();

// One busy channel gets its own settings
bot.ConfigureMessageQueue(logChannelId, new MessageQueueSettings
{
    MaxLines = 50,
    FlushAfter = TimeSpan.FromSeconds(5),
    Separator = "\n",
    WhenFull = QueueFullAction.DropOldest,
});
```

| Setting | Default | Meaning |
|---------|---------|---------|
| `MaxLines` | 20 | Send as soon as this many lines wait |
| `FlushAfter` | 2 seconds | The longest the queue waits for more lines once it holds the first |
| `Separator` | a new line | Put between lines in one message |
| `AllowMentions` | off | Whether `@mentions` in the text ping |
| `MaxWaitingLines` | 1,000 | How many lines may wait in all |
| `WhenFull` | `Refuse` | At the limit, `Refuse` makes `EnqueueMessage` return `false`; `DropOldest` throws away the oldest waiting line to make room |
| `IdleRemoveAfter` | 10 minutes | A queue with nothing to send for this long is removed; the next line makes a new one |
| `HeldBackSlowdown` | 4 | While the channel's server is held back as heavy ([Traffic Control](Traffic-Control)), `FlushAfter` is multiplied by this, so more lines share a message |

Settings are checked when you give them; a value out of range throws `ArgumentOutOfRangeException` at once. Per-channel settings apply from the next time that channel's queue is created: right away if it does not exist yet, otherwise after it empties and is removed. `bot.MessageQueueDefaults` can be changed at any time and applies to new queues.

`bot.GetMessageQueueLength(channelId)` tells you how many lines are waiting in a channel.

## A medium example: a log channel that reports its own trouble

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Messaging;

public static class LogQueue
{
    public static void Setup(DiscordBot bot, ulong logChannelId)
    {
        bot.ConfigureMessageQueue(logChannelId, new MessageQueueSettings
        {
            MaxLines = 40,
            FlushAfter = TimeSpan.FromSeconds(3),
        });

        // Raised when Discord refuses the channel's messages, or an unexpected error stops the queue
        bot.MessageQueueStopped += (_, e) =>
            Console.WriteLine($"Queue for channel {e.ChannelId} stopped (status {e.StatusCode}): {e.Message}. {e.LinesDropped} lines were dropped.");
    }

    public static void Log(DiscordBot bot, ulong logChannelId, ulong guildId, string line)
    {
        // Give the server's ID when the cache may not know the channel (raw mode),
        // so the queue can slow down for a heavy server.
        bot.EnqueueMessage(logChannelId, line, guildId);
    }
}
```

`StatusCode` is 403 when the bot may not post in the channel, 404 when the channel is gone, and 0 after an unexpected error. The next line queued for the channel starts a new queue.

## With a cap on the channel

A channel or server can be capped with a rule from [Traffic Control](Traffic-Control). If its `AtCap` is `AtCapAction.Merge`, a queued message that has to wait at the cap keeps collecting the lines that arrive meanwhile, up to 2,000 characters, and they all go out as soon as the message does.

## Common mistakes

- Calling `EnqueueMessage` for text that needs an embed or a button. A queue sends plain text only.
- Ignoring the `false` result when the queue is full. The line is gone; log it or raise `MaxWaitingLines`.

## Next steps

- [Traffic Control](Traffic-Control) for caps and priorities
- [Rate Limit Monitoring](Rate-Limit-Monitoring) to see how close you are to the limits
