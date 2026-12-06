# Bot Options Reference: Advanced

> **For hosting and special setups only.** You need this when one bot serves other bots, or your program passes Discord's events on. A normal bot needs none of it: see [Choosing Your Setup](Choosing-Your-Setup).

The settings for sharding, custom addresses, raw mode and hosting, as a builder method and as a `DiscordBotOptions` property, with defaults. The everyday settings are in [Bot Options Reference](Bot-Options-Reference).

**Before you start:** these settings are for bots that run many shards, sit behind a proxy, forward events, or host other bots. A small bot doesn't need any of them.

## A simple example

Run every shard in one process:

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken("YOUR_BOT_TOKEN")
    .WithShards() // Discord's recommended shard count
    .Build();
```

## A medium example

A proxy-style bot: raw mode, every shard, a custom host's certificate trusted by its fingerprint:

```csharp
var options = new DiscordBotOptions
{
    Token = "YOUR_BOT_TOKEN",
    RawMode = true,
    RunAllShards = true,
    ApiBaseUrl = "https://bots.example.com:9443/api/v10",
    GatewayUrl = "wss://bots.example.com:9443/gateway",
    HostCertificatePin = "3A:F1:...", // the fingerprint of the host's certificate
};
```

## Sharding

Sharding splits a big bot over several gateway connections. The [Sharding](Sharding) page explains the modes with examples; this is only the list of settings.

| Option | Builder method | Default | What it does |
|---|---|---|---|
| `ShardMode` | set by the methods below | `SingleProcess` | `SingleProcess` runs the shards in this process, `Distributed` shares them across machines. |
| `RunAllShards` | `WithShards()` | off | Runs every shard in this process. |
| `TotalShards` | `WithShards(int? totalShards)` | `null`: the count Discord recommends at start | The number of shards. Must be at least 1. Without `RunAllShards` it only counts together with `ShardId`. |
| `ShardId` | `WithSharding(int shardId, int totalShards)` | `null` | Runs this one shard (0-based, below `TotalShards`). Ignored with `RunAllShards`. Refused with `Distributed`. |
| `CoordinatorUrl` | `WithDistributedWorker(coordinatorUrl, listenUrl, workerId)` | `null` | The coordinator's address. Set: this process is a worker. Not set: it is the coordinator. |
| `WorkerListenUrl` | `WithDistributedCoordinator(listenUrl)` or `WithDistributedWorker(...)` | `http://+:8080/` for a worker, `http://+:8443/` for a coordinator | Where this process listens for the cluster. Always `http://`: cluster traffic is signed and encrypted by the cluster. |
| `WorkerId` | `WithDistributedWorker(..., workerId)` | machine name and port, such as `BUILD01-8080` | A worker's stable ID: 1 to 128 characters, no spaces, control or invisible characters, and not `coordinator`. |
| `MinimumClusterSize` | `WithMinimumClusterSize(int)` | `0`: no minimum | For the coordinator: the number of machines the cluster normally has (the coordinator and its workers). It renews leases only after hearing from more than half of the members it knows, or of this number when that is larger, so a coordinator that restarts where it can't reach most of them can't start shards a worker's temporary coordinator already runs. Set too high, no shard starts (this is logged). |
| `WorkerMaxShards` | `WithWorkerShardLimit(int)` | `null`: no limit | For a worker: the most shards the coordinator gives it. Must be at least 1. |

`FromOptions` refuses `ShardId` or `TotalShards` together with `ShardMode.Distributed`, because the coordinator decides those. The builder's shard calls replace each other: the last one wins completely. `IsOriginalCoordinator` and the two-argument `WithDistributedCoordinator` are obsolete and do nothing.

```csharp
// Worker number 1 of a cluster, allowed up to 16 shards
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithDistributedWorker("http://192.168.1.100:8443/", "http://+:8080/", "worker-1")
    .WithWorkerShardLimit(16)
    .Build();
```

## Addresses and trust

Where the bot talks to, instead of Discord. All of it is explained, with examples, in [Custom Addresses and Proxy](Custom-Addresses-and-Proxy).

| Option | Builder method | Default | What it does |
|---|---|---|---|
| `ApiBaseUrl` | `WithApiBaseUrl(string)` | `https://discord.com/api/v10` | Where REST calls go. The full prefix, version included; `http://` or `https://`. |
| `GatewayUrl` | `WithGatewayUrl(string)` | `wss://gateway.discord.gg` | Where gateway connections open; `ws://` or `wss://`. |
| `UseProxy` | `WithProxy(bool)` | `true` | Whether calls go through the system proxy (`HttpClient.DefaultProxy`). |
| `HostCertificatePin` | `WithHostCertificatePin(string)` | none | Trusts the custom address's certificate by its SHA-256 fingerprint. |
| `HostCertificateFile` | `WithHostCertificateFile(string)` | none | Trusts the custom address's certificate from a PEM or DER file. Set the pin or the file, not both. |
| `EncryptPlainConnections` | `WithEncryptedPlainConnections(bool enabled = true)` | off | Encrypts the traffic to a [host](Server-Hosting) at a plain `http://` or `ws://` address, with this library's own encryption. |

## Raw mode

| Option | Builder method | Default | What it does |
|---|---|---|---|
| `RawMode` | `WithRawMode()` | off | Hands every Discord event to you as it came, and keeps no cache. See [Raw Mode](Raw-Mode). |

## Hosting

| Option | Builder method | Default | What it does |
|---|---|---|---|
| `ServerHosting` | `WithServerHosting(ServerHostingOptions)` | `null`: off | Turns on the built-in host that other bots connect to. See [Server Hosting](Server-Hosting). The host's own settings are in [Hosting Limits](Hosting-Limits) and [Hosting Encryption and Certificates](Hosting-Encryption-and-Certificates). |

```csharp
var bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithServerHosting(new ServerHostingOptions
    {
        ListenAddress = "https://+:9443/",
        PublicAddress = "https://bots.example.com:9443",
        SelfSignedCertificatePath = "host-certificate.pfx",
    })
    .Build();
```

## Common mistakes

- **Mixing builder shard calls and expecting both to apply.** Only the last of `WithShards`, `WithSharding`, `WithDistributedCoordinator` and `WithDistributedWorker` counts.
- **Setting both a pin and a file.** `Build()` throws `ArgumentException`.
- **A pin or file with no custom `https://` or `wss://` address.** There is nothing to trust, so `Build()` throws.

## Next steps

- [Custom Addresses and Proxy](Custom-Addresses-and-Proxy)
- [Raw Mode](Raw-Mode)
- [Server Hosting](Server-Hosting)
