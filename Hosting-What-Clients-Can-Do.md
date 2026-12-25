# What Hosted Clients Can Do

> **For hosting and special setups only.** You need this when one bot serves other bots, or your program passes Discord's events on. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

What a client of a [host](Server-Hosting) may call, how its commands and buttons work, who it is told owns the application, and how it uses emojis.

**Before you start:** a host with at least one client (see [Hosting Clients](Hosting-Clients)).

## The rule

A hosted client can act on **its own server only**. The host checks every REST call. A call that is not on the allowed list is refused with `403` and a message such as "That route isn't available through the host.". The list is closed: a route Discord adds later stays refused until the library allows it.

## A simple example

A client sends a message in its own server. This works as it would against Discord:

```csharp
// In the client's program (a bot built with ForServer and the host's addresses)
await client.SendMessageAsync(channelId, "Hello from a hosted client");
```

The same call aimed at a channel in **another** server gets `403` "That channel isn't in the client's server." A call to open a direct message gets `403` "Direct messages aren't available through the host."

## A medium example

A client with slash commands and a button, plus an owner-only command. The client's code is ordinary library code; the host adds the owner's identity and keeps its commands in its server:

```csharp
// Host side: tell the client who owns its application
bot.Hosting!.AddClient(key, guildId, "Customer 42", owner: new HostedClientOwner(customerUserId));

// Client side: normal attribute commands
public sealed class ShopCommands
{
    [SlashCommand("ping", "Check that the bot is alive")]
    public string Ping() => "Pong!";

    [SlashCommand("reset", "Reset the shop")]
    [RequireOwner]   // reads the owner the host gave this client
    public string Reset() => "Shop reset.";
}
```

`[RequireOwner]` asks the host for the application and gets the `HostedClientOwner`, not the host's own owner.

## What is allowed

| Area | A client may |
|---|---|
| Its server | Use the routes under `/guilds/{its server}`, except deleting the server. |
| Channels | Use channels that are in its server, including sending messages and starting threads. Following a channel into another one is refused. |
| Webhooks and invites | Use webhooks and invites that belong to its server. |
| Interactions | Reply to the interactions the host passed to it, and no others. |
| The bot | Read the bot's profile (`GET /users/@me`). It can't change it, because every server shares it. |
| Its server list | `GET /users/@me/guilds` gives only its own server. |
| Gateway info | `GET /gateway` and `/gateway/bot` are answered by the host. |
| Users, stickers, regions | Read users by ID, sticker packs, default soundboard sounds and voice regions. |
| Stage and soundboard | Use stage instances of channels in its server, and send soundboard sounds in channels of its server. |
| The application | Read it (`GET /applications/@me`). The host answers with only what a client needs: id, name, icon, description, summary, `bot_public`, `bot_require_code_grant`, `verify_key`, `flags`, and the owner you chose. |

What a client may **not** do: direct messages, deleting its server, changing the bot's profile or the application, following a channel into another server, command permissions (`403` "Command permissions aren't available through the host."), and any route not listed above.

The host also checks **what is in** some bodies. A message whose reply or forward (`message_reference`) points to another server, or to a channel that isn't in the client's server, is refused ("Replies and forwards must stay in the client's server."). So is a webhook moved to a channel outside the client's server. JSON is read strictly: a body with a repeated key, or anything unreadable, is refused. File uploads (multipart) are allowed on message routes.

## Commands per server

A hosted client's commands become **its server's commands**, next to the bot's own there. Only its server sees them, and they update at once, without Discord's usual delay for global commands.

- A client with this library gets this by building with `ForServer`: all its attribute commands register in that server. It sends its full list again on every fresh login.
- A client built with another library can create commands on the global route or the server route; the host puts both in the client's server.
- **The bot's commands win a name clash.** If the client creates a command with the same name and type as one the bot has in that server (server or global), the client's command is left out and the client gets a `400` naming the commands to rename. Its other commands are added.
- When the host restarts, the commands already in a client's server keep working and go to the client. The client has `ClaimWindow` (10 minutes by default) to send its list again. Afterwards, any command it didn't send is removed, because it may be one of the bot's own that a new version removed. A client that comes back later sends its list again and gets them back at once.

## Buttons, menus and forms

The host decides for each click or submit who gets it:

- A **command** goes to the client when the client registered it, and to the bot when it is the bot's.
- A **button, menu or form** on a message goes to whoever made the message: the host records the messages its clients make. When it has no record (a message from before the host started, say), or the client that made the message was removed, the custom ID decides: the client gets it unless the bot itself handles that ID.
- A client can't put an ID the bot handles on its own buttons, menus or forms. The host refuses such a message, because a click would run the bot's handler.

A client can reply to an interaction only if the host passed it to that client.

## The client's owner

By default a client is told its application has **no owner and no team**. The host's own owner and team are never shown. Give a client its owner when you add it:

```csharp
bot.Hosting!.AddClient(key, guildId, "Customer 42",
    owner: new HostedClientOwner(
        UserId: customerUserId,
        TeamMemberIds: [teammateId, otherTeammateId])); // optional: more owners, up to 25
```

`TeamMemberIds` are shown to the client as a team owned by `UserId`, every member an admin, as Discord describes a team-owned application. `[RequireOwner]` in the client checks these.

## Emojis

Applications can own emojis that work in every server the bot is in. A hosted client sees only:

1. The emojis in the host's `SharedEmojiIds` (read-only for it),
2. The emojis assigned to it (`HostedClientEmojis.AssignedIds`, read-only for it),
3. Its own uploads.

```csharp
// Host side
var host = new ServerHostingOptions
{
    ListenAddress = "https://+:9443/",
    PublicAddress = "https://bots.example.com:9443",
    SelfSignedCertificatePath = "host-certificate.pfx",
    SharedEmojiIds = [sharedEmojiId],     // every client sees this
};

bot.Hosting!.AddClient(key, guildId, "Customer 42",
    emojis: new HostedClientEmojis("c42", [partyEmojiId], MaxUploads: 5));
```

| `HostedClientEmojis` setting | Meaning |
|---|---|
| `Prefix` | What the client's uploads are named with: 1 to 6 letters and digits, different for each client (compared without regard to case). Without a prefix the client can't upload and has no uploads. |
| `AssignedIds` | Application emojis the client may use, by ID. |
| `MaxUploads` | The most uploads the client may have at once. Default 10. |

A client upload is named `{Prefix}_{name}` by the host, and the client may rename or delete only its own uploads. An emoji that is only shared or assigned can be used but not changed (`403`).

Things to know:

- **Keep the prefix the same across restarts**, or the client loses sight of its uploads: the host stores nothing, it recognises uploads by their name.
- **Don't name your own emojis `{prefix}_...`.** Every application emoji that starts with a client's prefix and an underscore counts as that client's upload.
- The application holds at most 2,000 emojis (`ServerHosting.MaxApplicationEmojis`) for you and all clients together. An upload is refused when it is full.
- The host reads the emoji list again every 5 minutes, and at once after a change made through it.
- The `user` object Discord adds to an emoji (who uploaded it) is removed from what clients see.

## Voice

The bot's voice credentials go to a client only while the client holds the bot's voice connection in its server (it sent a voice state with a channel). Voice-state, member-request and soundboard requests a client sends go out on the shard's connection, so they are rate limited (see [Hosting Limits](Hosting-Limits)).

## Common mistakes

- **A client library that sends direct messages.** Those calls get `403`.
- **A command named like one of the bot's.** The client's is dropped; rename it.
- **Changing an emoji prefix.** The client loses its uploads. Keep prefixes stable.
- **Expecting the host's owner in `[RequireOwner]`.** Clients get only the owner you gave with `HostedClientOwner`.

## Next steps

- [Hosting Limits](Hosting-Limits) - size and rate limits a client can hit
- [Hosting Clients](Hosting-Clients) - adding and removing clients
- [Commands](Commands) - writing the commands a client runs
