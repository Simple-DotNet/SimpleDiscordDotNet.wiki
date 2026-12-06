# Messages

Read a message, react to it, pin, forward and delete it, and work with polls, searches and application emojis.

Part of [Entities](Entities).

## Before you start

- The library does not keep messages in memory. A message you get from an event (`e.Content`, `e.Author`) is the one Discord sent; to read an older one you ask Discord with `bot.GetMessageAsync` or `channel.GetMessagesAsync`.
- To read the text of a message (`Content`) you need the `MessageContent` intent. It is a privileged intent: turn it on in the Developer Portal as well.
- Pinning needs Discord's Pin Messages permission. Deleting other people's messages needs Manage Messages.
- Sending messages with embeds, buttons and files: see [Embeds](Embeds) and [Components](Components).

## Properties

Each `DiscordMessage` has:
- `Id` - Message ID
- `ChannelId` - Channel ID
- `GuildId` - Guild ID (null for DMs)
- `Author` - The user who sent the message
- `Content` - Message text content
- `Embeds` - Array of embeds
- `Attachments` - Array of file attachments
- `Pinned` - Whether message is pinned
- `Poll` - The message's poll, on messages fetched through REST

## Message Operations

```csharp
// Pin and unpin a message. Requires the PinMessages permission.
await message.PinAsync();
await message.UnpinAsync();

// Forward a message to another channel
await message.ForwardAsync(logChannelId);

// Delete a message
await message.DeleteAsync();

// Check message type
if (message.Type == DiscordMessage.MessageType.Default)
    Console.WriteLine("Regular message");
```

## Sending Messages

All send methods return the created `DiscordMessage`:

```csharp
// Send and get the message back
var sentMessage = await channel.SendMessageAsync("Hello!");

// Pin it immediately
await sentMessage.PinAsync();

// Send a DM
var dmMessage = await user.SendDMAsync("Private message!");
```

## Polls

```csharp
// A quick poll that runs for 24 hours
await channel.SendMessageAsync(new MessageBuilder().WithPoll("Pizza or tacos?", "Pizza", "Tacos"));

// A poll with custom settings
var poll = new PollBuilder("What should we play?")
    .AddAnswer("Chess", "♟️")
    .AddAnswer("Go")
    .WithDuration(hours: 48)
    .AllowMultipleAnswers();

var sent = await channel.SendMessageAsync(new MessageBuilder().WithPoll(poll));

// See who voted, and end it early
var voters = await sent!.GetPollVotersAsync(sent.Poll!.Answers[0].Answer_Id);
await sent.EndPollAsync();
```

`PollVoteAdded` and `PollVoteRemoved` report votes as they happen. They need the `GuildMessagePolls` or `DirectMessagePolls` intent.

## Searching Messages

```csharp
var results = await guild.SearchMessagesAsync("release notes");
```

This needs the Read Message History permission and the Message Content intent. Discord may return fewer results than the limit.

## Application Emojis

Emojis owned by your application work in every guild the bot is in.

```csharp
var emojis = await bot.GetApplicationEmojisAsync();
await bot.CreateApplicationEmojiAsync("party", "data:image/png;base64,...");
```

## Editing, reacting and deleting in bulk

```csharp
// Edit a message. A MessageBuilder's mention settings and flags (such as Components V2) are sent with the edit.
await bot.EditMessageAsync(channelId, messageId, new MessageBuilder().WithContent("Updated!").WithNoMentions());

// React with an emoji (a Unicode emoji, or name:id for a custom one)
await bot.AddReactionAsync(channelId, messageId, "🎉");

// Delete the last 20 messages of a channel. Returns which ones were deleted and which were too old (over 14 days).
BulkDeleteResult result = await channel.BulkDeleteMessagesAsync(20);
Console.WriteLine($"{result.Deleted.Count} deleted, {result.TooOld.Count} too old");
```

`BulkDeleteMessagesAsync` on the bot takes any number of IDs and sends them in batches of 100. If a later batch fails, a `BulkOperationException<BulkDeleteResult>` says what the earlier batches did and which IDs were not sent. A reaction emoji that is empty, `.` or `..` is refused with `ArgumentException`.

## Common mistakes

- Reading `Content` as an empty string: the `MessageContent` intent is missing (or not enabled in the Developer Portal).
- Expecting `message.Poll` on a message from an event. It is filled on messages read through REST.
- Using `message.PinAsync()` without the Pin Messages permission (it used to be Manage Messages).

## Next steps

- [Channels](Entity-Channels) for `SendMessageAsync`
- [Embeds](Embeds) for rich messages
- [Message Queues](Message-Queues) for sending many short lines without hitting rate limits
