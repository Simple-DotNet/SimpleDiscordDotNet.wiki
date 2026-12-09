# Hosting Limits

> **For hosting and special setups only.** You need this when one bot serves other bots, or your program passes Discord's events on. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

The size, connection and rate limits of a [host](Server-Hosting), which ones you can change, and what a client sees when it hits one.

**Before you start:** a host built with `WithServerHosting`. The defaults suit most hosts. Change a limit only when you see a client refused for a reason on this page.

## A simple example

Lower the largest upload a client may send, and set a gentler per-address limit:

```csharp
new ServerHostingOptions
{
    ListenAddress = "https://+:9443/",
    PublicAddress = "https://bots.example.com:9443",
    SelfSignedCertificatePath = "host-certificate.pfx",
    MaxRequestBytes = 10 * 1024 * 1024,   // 10 MiB instead of 26 MiB
    MaxConnectionsPerAddress = 100,       // one address may hold 100 connections
}
```

## A medium example

A client's command list is refused with `413`. The list is bigger than the default 4 MiB JSON cap, so raise the cap. It can't pass `MaxRequestBytes`, so raise both if needed:

```csharp
new ServerHostingOptions
{
    ListenAddress = "https://+:9443/",
    PublicAddress = "https://bots.example.com:9443",
    SelfSignedCertificatePath = "host-certificate.pfx",
    MaxJsonBodyBytes = 8 * 1024 * 1024,   // JSON the host reads: 8 MiB (default 4 MiB)
    MaxRequestBytes = 32 * 1024 * 1024,   // any body, files included (default 26 MiB)
}
```

A host behind a proxy that passes every client on from its own address should turn the per-address limits off, or all clients share one limit:

```csharp
new ServerHostingOptions
{
    ListenAddress = "http://localhost:9080/",
    PublicAddress = "https://bots.example.com",   // the proxy serves https
    MaxConnectionsPerAddress = 0,                  // 0: no per-address limit
}
```

## Sizes

| Setting | Default | Allowed | What happens past it |
|---|---|---|---|
| `MaxRequestBytes` | 26 MiB | 1 KiB to 1 GiB | The call is refused with `413`. This is the largest body, attachments included. |
| `MaxJsonBodyBytes` | 4 MiB | 1 KiB to 1 GiB | A JSON body the host reads (a message, thread, webhook or interaction reply, a stage or soundboard call, an upload's `payload_json`, a client's commands or emojis) over it is refused with `413` before any of it is read. A value above `MaxRequestBytes` has no effect. It is not applied to your own code (`HostedServer`). |
| `ResumeBufferBytes` | 256 KiB | 0 or more | The events kept per session so a client can resume. A client that missed more starts a new session, as with Discord. `0` turns resuming off. |
| `MaxWaitingBytes` | 1 MiB | 64 KiB or more | The events that may wait for one connection, or for one `HostedServer`'s handlers. A client that falls this far behind is disconnected. |
| `MaxMemberAnswerBytes` | 64 MiB | 0 or more | With `CacheGuildData`, the bytes of a stored member answer that may wait for one connection. A slow client isn't disconnected just because the answer is large; a larger roster is passed to Discord instead. `0` turns store answers off. |

The `413` body is `{"message": "Request entity too large", "code": 40005}`, the shape Discord uses.

**Why JSON has its own, lower cap.** To check a JSON body the host has to read it, and reading takes much more memory than the body (up to 34 times for text made of tiny values such as `[],[],`; the most measured is 33.5). So the host sets aside **36 times** a JSON body's size from its room for request bodies in memory before it reads one. A body that is only passed on unread (a server's settings with a base64 icon, an upload's files) is held to `MaxRequestBytes` and not counted this way. The default 4 MiB is far above what Discord takes in a message (2,000 characters of content and 6,000 across embeds) and above a bulk overwrite of the most commands Discord allows (about 1 MB of text before the JSON around it). Raise it if a client's command list gets `413`.

## Connections

| Setting | Default | What it does |
|---|---|---|
| `MaxConnections` | 20,000 | Connections open at once, gateway plus REST. A further one is closed as soon as it is accepted. The default is enough for 10,000 clients with one of each. |
| `MaxConnectionsPerAddress` | 2,000 | Connections one IP address may hold at once, so one address can't take every place. An IPv6 address counts by its /64 network. While set, one address may also hold at most 12 times `MaxRequestBytes` of request bodies in memory at once, and never less than room for two of the largest JSON bodies. `0` turns both limits off. |

## Memory for bodies

Request bodies are held in memory while they are read and answered. The host limits that room overall (at least 256 MiB, 24 times `MaxRequestBytes`) and per address (see above). When there is no room, the call gets **`503` with `Retry-After: 1`**, and the client tries again. A client of this library does that for you.

## Rates

| Setting | Default | What it does |
|---|---|---|
| `ClientInvalidRequestLimit` | 1,000 | Replies of `401`, `403` or `429` from Discord that one hosted server's calls may get in 10 minutes. Discord blocks the bot's IP address at 10,000 such replies in 10 minutes, so one client calling routes it isn't allowed must not use that up for every server. Calls still waiting count too. Past the limit the client gets `429` from the host, without a call to Discord, until the count drops. `0` turns it off. |
| `ClientGatewayRequestsPerMinute` | 10 | Voice-state, member and soundboard requests (gateway opcodes 4, 8 and 31) one client may send a minute. They go out on the shard's connection, whose send budget (about 120 a minute) the bot and every server on that shard share. A client that sends more is disconnected with `4008` (rate limited), as Discord does, and resumes. |
| `ClientLoginInterval` | 5 seconds | The shortest time between two logins of one client. A login sooner gets opcode 9 (invalid session), as Discord answers a bot that logs in too fast, and the client tries again. Resuming isn't limited. At least 1 second. |

With [`CacheGuildData`](Server-Hosting#member-lists-behind-a-host), the host keeps a copy of each server's guild data. A whole-server member request is answered from that copy. It still counts against `ClientGatewayRequestsPerMinute` but uses none of the shard's send budget. A client of this library that asked for the member codec gets one binary columnar message per 1,000-member block; other clients get ordinary `GUILD_MEMBERS_CHUNK` events of at most 100 members each. The answer is streamed within `MaxMemberAnswerBytes` instead of `MaxWaitingBytes`, so a slow client isn't disconnected just because the roster is large; events that can wait (messages, member events) are held and sent after the answer, while interactions and voice updates go immediately. It still counts against `ResumeBufferBytes` like any other event. Requests for a query, named users or presences still go to Discord.

## Timing

| Setting | Default | What it does |
|---|---|---|
| `HeartbeatInterval` | 41.25 seconds | How often clients must heartbeat (1 second to 1 hour). A client silent for 1.5 times this plus 5 seconds is closed with `4009` (session timed out). |
| `ResumeWindow` | 1 minute | How long a session is kept after its connection ends, so the client can resume without missing events. |
| `ClaimWindow` | 10 minutes | After the host starts, how long clients have to send their command lists again (0 to 1 day). See [What Hosted Clients Can Do](Hosting-What-Clients-Can-Do#commands-per-server). |

A client may hold up to 8 gateway sessions; a new login past that ends its oldest.

## Fixed time limits (not settings)

The host also protects itself with limits you can't change:

| Limit | Value |
|---|---|
| TLS handshake (`HandshakeTimeout`) | 10 seconds. A connection that hasn't finished the handshake by then is dropped. |
| Gateway login | A connection with no accepted login (`IDENTIFY` or `RESUME`) 20 seconds after `HELLO` is closed with `4003`. |
| Encryption handshake | 10 seconds, for the encrypted gateway's first message. |
| Request headers | 15 seconds after the first byte, and at most 32 KiB and 100 headers. |
| A connection that has shown no key | May wait 10 seconds for its next request, so a caller without a key can't hold a connection. One that has waits up to 120 seconds. |
| A slow body | Must arrive at an average of at least 16 KiB a second, after a 10 second grace, or the connection is closed. |
| Requests per connection | 10,000, then the connection is closed. |

## What a client sees

REST:

| Status | When |
|---|---|
| `401` | The key is unknown, or its client was removed. With `RequireEncryption`, also an unencrypted call. |
| `403` | The route or something in the body isn't allowed ([What Hosted Clients Can Do](Hosting-What-Clients-Can-Do)). |
| `413` | The body is over `MaxRequestBytes`, or a JSON body is over `MaxJsonBodyBytes`. |
| `429` | The client is over `ClientInvalidRequestLimit`, or a cap dropped its call, or Discord kept answering `429`. The `Retry-After` header is in whole seconds, rounded up, and the body has `retry_after`. |
| `503` | There is no room for the body in memory, or the host is stopping. `Retry-After: 1` is set. |

Gateway close codes:

| Code | When |
|---|---|
| `4002` | A gateway message over 64 KiB or empty, or a request over what Discord takes in one message (4096 bytes). |
| `4003` | No login within 20 seconds of `HELLO`. |
| `4004` | Authentication failed: unknown or removed key, or an unencrypted gateway connection with `RequireEncryption`. |
| `4008` | More than `ClientGatewayRequestsPerMinute` requests in a minute, or too many requests queued before login finished (16). |
| `4009` | Silent for too long, or its oldest session ended by a new login past 8. |
| `1001` | The host is stopping. Clients reconnect and start new sessions when it is back. |

## Common mistakes

- **Raising `MaxJsonBodyBytes` above `MaxRequestBytes`.** It has no effect past `MaxRequestBytes`.
- **A proxy and `MaxConnectionsPerAddress` left on.** Every client then shares the proxy's address and one limit. Set it to `0`.
- **Treating `503` as an error.** It is "try again in a second".
- **Expecting `HandshakeTimeout` to be a setting.** It is fixed at 10 seconds.

## Next steps

- [Hosting Clients](Hosting-Clients)
- [What Hosted Clients Can Do](Hosting-What-Clients-Can-Do)
- [Hosting Encryption and Certificates](Hosting-Encryption-and-Certificates)
