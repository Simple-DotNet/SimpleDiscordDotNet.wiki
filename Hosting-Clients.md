# Hosting Clients

> **For hosting and special setups only.** You need this when one bot serves other bots, or your program passes Discord's events on. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

How to add, list and remove the clients of a [host](Server-Hosting), how a client connects, and how your own code can watch one server.

**Before you start:** a bot built with `WithServerHosting` (see [Server Hosting](Server-Hosting)). Then `bot.Hosting` is the host. It is `null` when hosting is not turned on, so the samples write `bot.Hosting!`.

## A simple example

Give a customer a client key for their server:

```csharp
string key = ServerHosting.NewClientKey();            // 43 random characters
bot.Hosting!.AddClient(key, guildId, "Customer 42");  // key, server, a name for your logs

Console.WriteLine($"Key for the customer: {key}");
```

The customer's program connects with that key as its token. Later, to take access away:

```csharp
bool removed = bot.Hosting!.RemoveClient(key);        // false if no client has that key
```

## A medium example

A small admin service that keeps the keys in your own storage, adds every client at start, and rotates a key:

```csharp
// At start: add every client you know. The host keeps clients in memory only, so do this on every start.
foreach (CustomerRecord customer in database.Customers)
{
    bot.Hosting!.AddClient(
        customer.ClientKey,
        customer.GuildId,
        customer.Name,
        owner: new HostedClientOwner(customer.OwnerUserId),
        emojis: new HostedClientEmojis(customer.EmojiPrefix));
}

// Rotate a leaked key: remove the old one, then add the new one for the same server
string newKey = ServerHosting.NewClientKey();
bot.Hosting!.RemoveClient(oldKey);
bot.Hosting.AddClient(newKey, customer.GuildId, customer.Name);
database.SaveKey(customer, newKey);

// See who is connected
foreach (HostedClientInfo info in bot.Hosting.Clients)
    Console.WriteLine($"{info.Name}: server {info.GuildId}, {info.ConnectedSessions} connection(s)");
```

The host never shows a key again: it keeps only a hash, so **you** keep the key (in your database) to hand it over and to add the client again after a restart. Nothing in the library saves clients to disk.

## AddClient

```csharp
public void AddClient(string clientKey, ulong guildId, string? name = null,
                      HostedClientOwner? owner = null, HostedClientEmojis? emojis = null)
```

| Parameter | Meaning |
|---|---|
| `clientKey` | The client's token. At least 32 characters, no space at the start or end, and not used by another client. `ServerHosting.NewClientKey()` makes a good one. |
| `guildId` | The one server the client runs in. Not `0`. |
| `name` | A name for your logs and `Clients`. Without it: `Client for server <id>`. |
| `owner` | Who the client is told owns its application. See [What Hosted Clients Can Do](Hosting-What-Clients-Can-Do#the-clients-owner). |
| `emojis` | Which application emojis the client sees and how it uploads. See [What Hosted Clients Can Do](Hosting-What-Clients-Can-Do#emojis). |

What it throws:

- `ArgumentException` when the key is shorter than 32 characters or has whitespace at an end, when the server **already has a client**, when another client uses the same emoji prefix, or when the prefix isn't 1 to 6 letters and digits.
- `ArgumentOutOfRangeException` when `guildId` is `0`, or a number in the owner or emoji settings isn't allowed (a user or emoji ID of `0`, more than 25 team members, a negative `MaxUploads`).
- `InvalidOperationException` when the key is already used by a client.

A server has at most **one** client, because every client in a server would see the same events and replace each other's commands. To give a server another client, `RemoveClient` the first.

## RemoveClient

`RemoveClient(key)` ends the client's access at once:

- Its connections are closed (close code 4004, authentication failed), and a login or resume already under way can't bring a session back.
- Its commands leave the server (they are removed in the background).
- What the host kept for it is dropped: the tokens of its interactions, and its hold on the bot's voice connection. A client added to that server later starts with none of it.
- The messages it made stay in Discord, and no client owns them any more. A client added to that server later can edit them, and gets the clicks on their buttons and menus unless the bot itself handles that custom ID. So a client you remove and add again, with a new key say, keeps working with its old messages. If you give the server to a **different** customer, that customer's client can edit them too: delete them first if it shouldn't.
- Removing a client doesn't change who owns the bot's own messages: a client added later can't edit them either. The host only knows this for messages from the last 7 days that were made after it started.
- It returns `false` when no client has that key.

## Watching clients

`bot.Hosting.Clients` lists every client as `HostedClientInfo(Name, GuildId, ConnectedSessions)`. The key is never shown.

Two events tell you when a client's connection starts or ends:

```csharp
bot.Hosting!.ClientConnected += (_, e) => log.Info($"{e.Name} connected (server {e.GuildId})");
bot.Hosting.ClientDisconnected += (_, e) => log.Info($"{e.Name} disconnected: {e.Reason}");
```

`ClientConnected` is raised for a login and for a resume. A disconnected client may resume within the resume window (one minute by default), so a `ClientDisconnected` is not the end of a client.

A client may hold up to 8 gateway sessions at once. A new login past that ends its oldest session.

## The client side

A client is a bot pointed at the host. With this library:

```csharp
var client = DiscordBot.NewBuilder()
    .WithToken(clientKey)                  // the key from AddClient
    .ForServer(guildId)                    // the server it was added for
    .WithApiBaseUrl(restAddress)           // bot.Hosting.RestAddress
    .WithGatewayUrl(gatewayAddress)        // bot.Hosting.GatewayAddress
    .Build();
```

`ForServer` makes the client's attribute commands register in that server, and nowhere else. On every fresh login the client sends its command list again, which the host needs after a restart (see [What Hosted Clients Can Do](Hosting-What-Clients-Can-Do#commands-per-server)). The trust and encryption settings for the addresses are on [Custom Addresses and Proxy](Custom-Addresses-and-Proxy) and [Hosting Encryption and Certificates](Hosting-Encryption-and-Certificates).

Any other Discord library works too, if it can be pointed at a custom REST and gateway address.

## Your own code: HostedServer

Code **in the host's program** that should only ever touch one server can use a scoped view of it:

```csharp
HostedServer server = bot.Hosting!.Server(guildId);

server.EventReceived += (_, e) =>
{
    if (e.Name == "MESSAGE_CREATE") Console.WriteLine(e.Data);
};

RawRestResponse reply = await server.SendAsync(
    HttpMethod.Post,
    $"/channels/{channelId}/messages",
    """{"content":"hi"}"""u8.ToArray());
```

- `EventReceived` gives that server's events as Discord sent them (`RawGatewayEvent`, with `ShardId` always `0` and no `Sequence`). Handlers run one at a time, in order. A handler that throws is reported through `DiscordEvents.Error`.
- `SendAsync` is a REST call checked like a client's: a call aimed at another server gets `403`. Give the route as Discord documents it, without `/api/v10`. Error statuses are returned, not thrown.
- If handlers fall more than `MaxWaitingBytes` behind (1 MiB by default), events are dropped and counted in `server.DroppedEvents`.

## Common mistakes

- **Adding clients only once.** They live in memory. Add them again at every start.
- **Losing the key.** It can't be read back. Remove the client and add it with a new key.
- **Putting the key in the client's source code that you share.** It is the client's token: keep it secret.
- **Expecting a second client in the same server.** It throws; remove the first.

## Next steps

- [What Hosted Clients Can Do](Hosting-What-Clients-Can-Do)
- [Hosting Limits](Hosting-Limits)
- [Server Hosting](Server-Hosting)
