# Custom Addresses and Proxy

> **For hosting and special setups only.** You need this when one bot serves other bots, or your program passes Discord's events on. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

By default the bot talks to Discord's own addresses. You can point it somewhere else, such as a proxy, a [host](Server-Hosting) that runs your bot for a customer, or a test server that speaks Discord's API, and you can switch off the system proxy.

**Before you start:** you need the address of the server you want to use, and, if it is `https://` or `wss://` with a certificate no public authority signed, the certificate's fingerprint or file (see [Trusting a certificate](#trusting-a-certificate)). Most bots never need this page.

## A simple example

Send everything to a test server on your own machine:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithApiBaseUrl("http://localhost:5000/api/v10")
    .WithGatewayUrl("ws://localhost:5000/gateway")
    .Build();
```

`WithApiBaseUrl` is where REST calls (create a message, read a server) go. `WithGatewayUrl` is where the live connection (events) opens. You can set one and keep Discord's address for the other.

## A medium example

A bot that is a client of a host at `bots.example.com`, which serves a self-signed certificate. The bot trusts that one certificate by its fingerprint, and the host gave it a client key to use as its token:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(clientKeyTheHostGaveYou)
    .ForServer(guildId)
    .WithApiBaseUrl("https://bots.example.com:9443/api/v10")
    .WithGatewayUrl("wss://bots.example.com:9443/gateway")
    .WithHostCertificatePin("3A:F1:...") // the host's certificate fingerprint
    .Build();

await bot.StartAsync();
```

The same with `DiscordBotOptions`:

```csharp
var options = new DiscordBotOptions
{
    Token = clientKeyTheHostGaveYou,
    Server = guildId,
    ApiBaseUrl = "https://bots.example.com:9443/api/v10",
    GatewayUrl = "wss://bots.example.com:9443/gateway",
    HostCertificatePin = "3A:F1:...",
};
```

## The REST address

`WithApiBaseUrl` takes the full prefix the routes follow, **with the API version**. Discord's own is `https://discord.com/api/v10`, and that is the default. The bot adds routes such as `/channels/123/messages` to it.

- It must be an absolute `http://` or `https://` address, with no user name or password, query or fragment. A trailing `/` is removed.
- Every call carries the bot token. Use `https://` unless the server is on this machine or a private network you trust.
- `Build()` checks it and throws `ArgumentException` when it is wrong. The message never repeats an address that contains `@`, because that may hold a password.
- Distributed [sharding](Sharding) uses it too.

## The gateway address

`WithGatewayUrl` takes a `ws://` or `wss://` address. Discord's is `wss://gateway.discord.gg`, the default.

- The library adds `?v=10&encoding=json` itself, so give the address without a query.
- When you set it, a reconnect goes back to **your** address. Normally Discord names a resume address of its own; the bot ignores it, because it would skip your proxy.
- The login carries the bot token, so prefer `wss://`.

## Plain addresses and the token

If you give an `http://` or `ws://` address on **another machine**, the token travels unencrypted. The bot logs a warning at build time naming the address. Addresses on this machine (loopback, such as `localhost`) get no warning.

When the server is a library [host](Server-Hosting), you can encrypt that traffic with the library's own encryption instead of switching to `https://`:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(clientKey)
    .ForServer(guildId)
    .WithApiBaseUrl("http://bots.example.com:9080/api/v10")
    .WithGatewayUrl("ws://bots.example.com:9080/gateway")
    .WithEncryptedPlainConnections()
    .Build();
```

When it is on, the bot refuses to connect to a host that doesn't offer it. It never falls back to unencrypted. How it works is on [Hosting Encryption and Certificates](Hosting-Encryption-and-Certificates).

## The system proxy

By default the bot's calls go through the system proxy (`HttpClient.DefaultProxy`), if your machine has one. To skip it:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithProxy(false) // or UseProxy = false in DiscordBotOptions
    .Build();
```

`WithProxy` covers REST calls, gateway connections and the coordinator's shard count lookup. It does **not** change calls between the nodes of a [sharding](Sharding) cluster: those never use a proxy, whatever you set, because a node is called at the address it advertises, which a proxy wouldn't reach.

## Trusting a certificate

For an `https://` or `wss://` custom address whose certificate no public authority signed (a host's self-signed certificate, or your own authority), you tell the bot what to trust. Pick one:

**By fingerprint.** The host shows its fingerprint (`ServerHosting.CertificateFingerprint`) and logs it at start. 64 hex digits, any case, colons allowed:

```csharp
.WithHostCertificatePin("3A:F1:9C:...")
```

The certificate must match exactly and be in date. Its name and issuer are not checked, because the pin names that one certificate. When the host replaces its certificate, the fingerprint changes and you must update the pin.

**By certificate file.** A PEM or DER file (`.crt`, `.cer`, `.pem`): the host's own certificate (`ServerHosting.ExportCertificatePem()`) or the root of your own authority:

```csharp
.WithHostCertificateFile("host.crt")
```

The certificates in the file are the **only** trusted roots for those addresses. The server's certificate must chain to one of them, be in date and name the address's host. When the server's certificate is itself the one in the file (a self-signed host), the name isn't checked. Revocation isn't checked. The file is read when the bot is built, and nothing is added to any certificate store.

Rules for both:

- They apply only to the custom `https://` and `wss://` addresses you set (their host and port), never to Discord's addresses, and only to REST calls and gateway connections.
- Set the pin **or** the file, never both: `Build()` throws `ArgumentException`.
- With no custom `https://` or `wss://` address there is nothing to trust, and `Build()` throws.
- There is no option to accept any certificate.
- REST calls to a trusted address don't follow redirects, so a redirect can't send the token anywhere else.

## Common mistakes

- **Forgetting the version.** `WithApiBaseUrl("https://example.com")` is missing `/api/v10`, so every route is wrong. Give the full prefix.
- **A query on the gateway address.** The library adds `?v=10&encoding=json`; give the address without one.
- **Using the pin after the host renewed its certificate.** A new certificate has a new fingerprint. A self-signed host logs a warning when it makes a new certificate.
- **Expecting `WithProxy(false)` to affect shard-to-shard traffic.** It never goes through a proxy anyway.

## Next steps

- [Server Hosting](Server-Hosting) - the host these addresses usually point at
- [Hosting Encryption and Certificates](Hosting-Encryption-and-Certificates)
- [Bot Options Reference: Advanced](Bot-Options-Reference-Advanced)
