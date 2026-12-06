# Hosting Encryption and Certificates

> **For hosting and special setups only.** You need this when one bot serves other bots, or your program passes Discord's events on. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

How the traffic between a [host](Server-Hosting) and its clients is protected: `https://` with a certificate (a public one, a self-signed one the host makes, or a file), or this library's own encryption over plain `http://`.

**Before you start:** a host built with `WithServerHosting` (see [Server Hosting](Server-Hosting)). Client keys and bot events travel over this connection, so don't leave it unprotected on a network you don't control.

## Pick one

| You have | Use | Clients need |
|---|---|---|
| A name and a certificate from a public authority (such as Let's Encrypt) | `https://` with `CertificatePath` | Nothing extra |
| No public certificate, but a name or IP address | `https://` with `SelfSignedCertificatePath` | The host's fingerprint or certificate file |
| A proxy in front that already serves `https://` | The host on `http://` behind it, `PublicAddress` set to the proxy's `https://` address | Nothing extra |
| Only plain `http://` and clients of this library | `http://` with `RequireEncryption` | `WithEncryptedPlainConnections()` |

The host serves `https://` itself, the same way on Windows and Linux, with no URL reservation. You set exactly one certificate source.

## A simple example

A host with a certificate it makes for itself. The first start creates `host-certificate.pfx`, and later starts reuse it, so the fingerprint stays the same:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithServerHosting(new ServerHostingOptions
    {
        ListenAddress = "https://+:9443/",
        PublicAddress = "https://bots.example.com:9443",
        SelfSignedCertificatePath = "host-certificate.pfx",
        CertificatePassword = "choose a password",   // encrypts the key inside the file
    })
    .Build();

await bot.StartAsync();

// Give these to each client
string fingerprint = bot.Hosting!.CertificateFingerprint!;   // for WithHostCertificatePin
File.WriteAllText("host.crt", bot.Hosting.ExportCertificatePem()); // for WithHostCertificateFile
```

The client trusts it one of two ways (see [Custom Addresses and Proxy](Custom-Addresses-and-Proxy#trusting-a-certificate)):

```csharp
.WithHostCertificatePin(fingerprint)         // by fingerprint
.WithHostCertificateFile("host.crt")         // or by certificate file
```

The host also logs its fingerprint at start.

## A medium example

A host with a Let's Encrypt certificate, and a second one that loads its certificate itself:

```csharp
// 1. PEM files: the certificate chain and the private key
new ServerHostingOptions
{
    ListenAddress = "https://+:9443/",
    PublicAddress = "https://bots.example.com:9443",
    CertificatePath = "/etc/letsencrypt/live/bots.example.com/fullchain.pem",
    CertificateKeyPath = "/etc/letsencrypt/live/bots.example.com/privkey.pem",
};

// 2. A certificate the app loaded: it must hold its private key. The app keeps ownership; the host doesn't dispose it.
X509Certificate2 certificate = X509CertificateLoader.LoadPkcs12FromFile("host.pfx", "pfx password");
new ServerHostingOptions
{
    ListenAddress = "https://+:9443/",
    PublicAddress = "https://bots.example.com:9443",
    Certificate = certificate,
};
```

## Certificate sources

| Setting | What it is |
|---|---|
| `CertificatePath` | A PEM (`.pem`, `.crt`) or PFX (`.pfx`, `.p12`) file. A PEM may hold the private key too; otherwise set `CertificateKeyPath`. |
| `CertificateKeyPath` | The PEM private key, when it isn't in `CertificatePath`. |
| `CertificatePassword` | The password of a PFX or an encrypted PEM key. With `SelfSignedCertificatePath`, the password the host encrypts its file with. |
| `Certificate` | An `X509Certificate2` you loaded, with its private key. Don't also set `CertificatePath`, `CertificateKeyPath` or `CertificatePassword`. |
| `SelfSignedCertificatePath` | The host makes its own certificate and keeps it in this PFX file. Don't set `CertificateKeyPath` with it. |

The options are checked when you call `WithServerHosting` or `FromOptions`, and they throw `ArgumentException` with a plain message when:

- the listen address is `https://` and no certificate source is set,
- the listen address is `http://` and a certificate setting is set (it would never be used),
- more than one source is set,
- a loaded `Certificate` has no private key.

Files are checked **once a minute**, and a renewed certificate is used without a restart.

### The self-signed certificate

- It is ECDSA P-256 and valid for 2 years. It names the host of `PublicAddress` (or `ListenAddress`), plus `localhost`, `127.0.0.1` and `::1` when the host listens on loopback or on every address.
- It is reused across restarts, so the fingerprint stays the same. It is **replaced** 30 days before it ends (also while running), and at start when the file is missing, damaged, made with another password, or doesn't name every address above. A replaced certificate has a new fingerprint, logged as a warning: **give it to the clients again.**
- To replace it on purpose, delete the file and restart.
- A file that exists but can't be opened (locked, or no permission) stops the start with an error and is left as it is.
- The file holds the private key, encrypted with AES-256 under `CertificatePassword` (an empty password when you set none). On Linux and macOS it is created readable by its owner only. On Windows it takes the permissions of its folder, so keep it in a folder only the bot's account can read, or set a password.

### Windows and certificate chains

On Windows, a certificate file that holds a **chain** (a Let's Encrypt `fullchain.pem`, or a PFX exported with its intermediates) makes .NET copy the intermediate certificates into the user's certificate store (`CurrentUser\CA`) when the host loads the file. The library does not remove them. If you don't want your account's store to grow, give the host a file with only its own certificate, or use `SelfSignedCertificatePath`, which has no chain. This note is about Windows; the library's own tests that load a chain run on Linux only.

## Encryption over plain http

A host may listen on `http://`. Then client keys, events and REST calls travel unencrypted unless the client turns on the library's encryption. The host logs a warning at start. A client made with this library can encrypt everything:

```csharp
// Host: take only clients that encrypt
new ServerHostingOptions
{
    ListenAddress = "http://+:9080/",
    PublicAddress = "http://bots.example.com:9080",
    RequireEncryption = true,
}

// Client
var client = DiscordBot.NewBuilder()
    .WithToken(clientKey)
    .ForServer(guildId)
    .WithApiBaseUrl("http://bots.example.com:9080/api/v10")
    .WithGatewayUrl("ws://bots.example.com:9080/gateway")
    .WithEncryptedPlainConnections()
    .Build();
```

What it does:

- **Both sides prove they know the client key** with a signature, and agree new keys for each session (ECDH P-256, AES-256-GCM, one key per direction). The key pairs are thrown away, so recorded traffic stays unreadable even if the client key leaks later.
- It encrypts REST calls (method, path, query, headers, body) and their replies, and every gateway message both ways. Someone on the way sees only the host's address, sizes, timing and close codes.
- When the client turns it on and the host doesn't offer it (or doesn't know its key), the client refuses to connect: REST calls throw `HttpRequestException` and starting fails. It **never falls back** to unencrypted.
- The host needs no setting for it. With `RequireEncryption = true` the host takes **only** clients that use it: unencrypted REST calls get `401`, and unencrypted gateway connections are closed with `4004`.
- It has no effect on an `https://` listen address: `https://` already encrypts every connection, so every client is taken and the library's encryption isn't offered there.
- A client's clock must be within 10 minutes of the host's. A REST session lasts an hour, a client may hold up to 8, and the host takes at most 120 signed hellos a minute from one client.

`RequireEncryption` can't take back a key that was already sent in the clear. A client that connected without encryption has sent its key readable on the way, and the host refuses the call only after it arrived. Give such a client a new key: `RemoveClient`, then `AddClient`.

Other Discord libraries can't use this encryption. They connect over plain `http://` as it is, which `RequireEncryption` refuses.

## Common mistakes

- **`ListenAddress` is `https://` and no certificate is set.** The options are refused. Set one source.
- **A self-signed host and no pin or file on the client.** The client's TLS check fails. Give it `WithHostCertificatePin` or `WithHostCertificateFile`.
- **Forgetting that a renewed self-signed certificate has a new fingerprint.** Update the clients' pins.
- **`RequireEncryption` with clients that aren't this library.** They are refused. Serve `https://` for them.
- **Certificate settings on an `http://` host.** They would never be used, so they are refused.

## Next steps

- [Hosting Limits](Hosting-Limits)
- [Custom Addresses and Proxy](Custom-Addresses-and-Proxy)
- [Hosting Clients](Hosting-Clients)
