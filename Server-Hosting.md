# Server Hosting

> **For hosting and special setups only.** You need this when one bot serves other bots, or your program passes Discord's events on. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

Server hosting lets **one real bot serve other bots**. The real bot (the host) holds the Discord token. Other programs (clients) connect to the host as if it were Discord, and each client sees and acts on **one Discord server only**.

**Before you start:**
- A bot that is already invited to the servers its clients will run in.
- An address clients can reach (a port on a machine with a name or IP address), and a certificate for `https://` (see [Hosting Encryption and Certificates](Hosting-Encryption-and-Certificates)).
- Intents for every event your clients need. A client gets only events the host's bot receives (see [Configuration](Configuration#gateway-intents)).

## What hosting is for

Use it when you want to let someone else's code (a customer, a plugin author, a second program of yours) run commands and handle events **in one server**, without ever giving them your bot token.

```
   Client A (server 1) --+
                         |   client key        token
   Client B (server 2) --+--------> HOST BOT ---------> Discord
                         |   (one real bot)
   Client C (server 3) --+
```

The host does the work for you:

- A client logs in with a **client key** instead of the token. The host stores only the key's hash.
- The client gets only its own server's events, its own interactions and its own commands.
- Every REST call is checked: a call about another server, a direct message, or a route that isn't allowed is refused.
- A client's commands become its server's commands, next to the bot's own, and update at once.
- Calls are counted per server, so the usual caps and fair share apply.

You don't need hosting for a normal bot, and it is not [sharding](Sharding): sharding splits one bot over connections, hosting shares one bot with other programs.

A client is **any Discord bot library** pointed at the host's addresses. With this library that is `WithApiBaseUrl` and `WithGatewayUrl`, as on [Custom Addresses and Proxy](Custom-Addresses-and-Proxy).

## A simple example

The host, using a self-signed certificate it makes for itself (good for trying it out):

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMessages)
    .WithRawMode() // the host only passes events on, so it needs no cache
    .WithServerHosting(new ServerHostingOptions
    {
        ListenAddress = "https://+:9443/",                    // listen on every address of this machine
        PublicAddress = "https://bots.example.com:9443",      // what clients are told to connect to
        SelfSignedCertificatePath = "host-certificate.pfx",   // made on first start, kept for later
    })
    .Build();

await bot.StartAsync();

string key = ServerHosting.NewClientKey();            // a random key; give it to the client
bot.Hosting!.AddClient(key, guildId, "Customer 42");  // this client may use this one server

Console.WriteLine($"Certificate fingerprint: {bot.Hosting.CertificateFingerprint}");
Console.WriteLine($"Give the client: key {key}, REST {bot.Hosting.RestAddress}, gateway {bot.Hosting.GatewayAddress}");
```

The client, a normal bot made with this library:

```csharp
var client = DiscordBot.NewBuilder()
    .WithToken(key)                                           // the client key is its token
    .ForServer(guildId)                                       // its one server
    .WithApiBaseUrl("https://bots.example.com:9443/api/v10")
    .WithGatewayUrl("wss://bots.example.com:9443/gateway")
    .WithHostCertificatePin(fingerprint)                      // trusts the host's self-signed certificate
    .Build();

await client.StartAsync();
```

## A medium example

A host with a certificate from a public authority, an owner for the client, a shared emoji, and a log line when clients connect. `WithServerHosting` and the `DiscordBotOptions.ServerHosting` property take the same `ServerHostingOptions`:

```csharp
var options = new DiscordBotOptions
{
    Token = "YOUR_BOT_TOKEN",
    Intents = DiscordIntents.Guilds | DiscordIntents.GuildMessages,
    RawMode = true,
    ServerHosting = new ServerHostingOptions
    {
        ListenAddress = "https://+:9443/",
        PublicAddress = "https://bots.example.com:9443",
        CertificatePath = "/etc/letsencrypt/live/bots.example.com/fullchain.pem",
        CertificateKeyPath = "/etc/letsencrypt/live/bots.example.com/privkey.pem",
        SharedEmojiIds = [123456789012345678], // every client sees this application emoji
    },
};

var bot = DiscordBot.FromOptions(options);

bot.Hosting!.ClientConnected += (_, e) => Console.WriteLine($"{e.Name} connected for server {e.GuildId}");
bot.Hosting.ClientDisconnected += (_, e) => Console.WriteLine($"{e.Name} left: {e.Reason}");

await bot.StartAsync();

bot.Hosting.AddClient(
    ServerHosting.NewClientKey(),
    guildId,
    "Customer 42",
    owner: new HostedClientOwner(customerUserId),
    emojis: new HostedClientEmojis("c42"));
```

`StartAsync` starts the host after the bot's gateway connections are up. You can add clients before or after it.

## How a client's login works

1. The client opens the gateway at the host's address and logs in with its client key.
2. The host answers as Discord would, with a `READY` and a `GUILD_CREATE` for the client's server only.
3. From then on the client gets that server's events as they happen, and its REST calls go to the host, which checks them and forwards the allowed ones.
4. If the connection drops, the client can resume within the resume window and miss nothing (see [Hosting Limits](Hosting-Limits)).

## Member lists behind a host

A client's `GUILD_CREATE` is built by the host. Without a store it holds only the bot's own member, plus whatever live member events have arrived since. `GetMembersInGuild`, `GetMember` and `Guild.Members` therefore start nearly empty, exactly as a direct bot without the Server Members intent would.

With `CacheGuildData` the host keeps a live copy of each hosted server's data, built from the bot's gateway events:

```csharp
new ServerHostingOptions
{
    ListenAddress = "https://+:9443/",
    PublicAddress = "https://bots.example.com:9443",
    SelfSignedCertificatePath = "host-certificate.pfx",
    CacheGuildData = true, // the bot needs the Server Members intent
}
```

What happens:

- **The login costs no Discord guild calls.** The host composes `GUILD_CREATE` from its copy: the guild, channels, threads, roles, emojis, stickers, scheduled events, soundboard sounds and stage instances are all in it.
- **Small servers include every member.** When the member list is complete and the server has 250 members or fewer, `GUILD_CREATE` holds all of them, so a client's own member load finishes without a request.
- **Large servers send the bot's member only.** The client asks for the rest the way it always does: `WithIntents(... | DiscordIntents.GuildMembers)` and `AutoLoadFullGuildData` on (the default), or its own op 8. A client that does not ask gets nothing; the store never pushes members at it.
- **The member request never reaches the bot's shard.** The host reads the server's members page by page once, keeps them in blocks of 1,000, and answers the request from them. The client's nonce is copied into the answer, so its load completes and `GuildReady` fires as it does for a direct bot. It uses none of the shard's send budget but still counts against `ClientGatewayRequestsPerMinute`.
- **Clients of this library get a compact answer.** They advertise a member codec when they log in; the host then sends each stored block as one binary columnar message. Other clients get ordinary `GUILD_MEMBERS_CHUNK` events of at most 100 members each. The answer is streamed within `MaxMemberAnswerBytes`; events that can wait are held and sent after it (interactions and voice updates go immediately), so an older chunk can't follow a newer event.
- **Live changes are in the next answer.** A member who joined, changed or left, or a channel, role or thread that changed, is in the next login or member answer. A `GUILD_CREATE` the bot's shard sends later (a reconnect) rebuilds the copy.
- **A request for a name query, a list of user IDs or presences** asks for something the store is not, and is passed to Discord unchanged.
- **The bot needs the Server Members intent**, the same one a direct bot needs. Without it Discord refuses the read; the host logs a warning (once per server per ten minutes) and passes the request on, so the client still logs in normally.

Default off: without it, every login reads the server over REST and every member request goes to Discord through the shared bot, as before.

## Cache diagnostics

For tests, status tools and raw-mode development, `bot.Hosting!.GuildCaches` returns one `HostedGuildCacheInfo` per guild store the host currently keeps:

```csharp
foreach (HostedGuildCacheInfo cache in bot.Hosting!.GuildCaches)
{
    logger.LogInformation(
        "Server {Guild}: {Members} members, complete={Complete}, reads={Attempts}/{Failures}, "
        + "op8 store/forwarded={StoreAnswers}/{Forwarded}, events={Events}",
        cache.GuildId, cache.MemberCount, cache.MembersComplete,
        cache.MemberReadAttempts, cache.MemberReadFailures,
        cache.Op8StoreAnswers, cache.Op8Forwarded, cache.EventsApplied);
}
```

It reports store state, stored area counts and answer counters only; it never returns member identities or credentials. Each read snapshots the stores and decodes their area blobs, so treat it as a diagnostic read, not a hot-path or production monitoring API. Counters live for the host process, and a guild's entry is removed with its client/store. The same data is exposed by callers such as Nebula's management status; a panel can only see the guild its credential is bound to.

## The pages of this section

| Page | What it covers |
|---|---|
| [Hosting Clients](Hosting-Clients) | Adding, removing and listing clients; the client side; your own code with `HostedServer` |
| [What Hosted Clients Can Do](Hosting-What-Clients-Can-Do) | Allowed calls, commands per server, buttons, owner, emojis |
| [Hosting Encryption and Certificates](Hosting-Encryption-and-Certificates) | https, self-signed and file certificates, encryption over plain `http://` |
| [Hosting Limits](Hosting-Limits) | Size, connection and rate limits, and what a client sees when it hits one |

## Common mistakes

- **`ListenAddress` with `+` and no `PublicAddress`.** Clients can't be told where to connect, so the options are refused. Set `PublicAddress`.
- **Two clients for one server.** A server has at most one client. Remove the first before adding another.
- **A client key shorter than 32 characters.** Use `ServerHosting.NewClientKey()`.
- **Giving clients the bot token.** Give them the client key. The token never leaves the host.

## Next steps

- [Hosting Clients](Hosting-Clients)
- [Custom Addresses and Proxy](Custom-Addresses-and-Proxy)
- [Raw Mode](Raw-Mode)
