# Raw REST Calls

> **Advanced tool.** Any bot can use this, but most don't need it. If you are just starting, see [Getting Started](Getting-Started) and [Choosing Your Setup](Choosing-Your-Setup).

Call any Discord REST route yourself, with the library's rate limiting and retries, and get Discord's answer exactly as it came.

## Before you start

- Use this when the library has no method for a route yet, or when you build a proxy that passes calls on. For everything the library covers, use its own methods: they check arguments and give you typed results.
- You write the route (the part after Discord's base address, such as `/channels/123/messages`) and the JSON body yourself. See Discord's developer documentation for the routes.
- `SendRawRestAsync` is a method of the bot object, so you need the built bot (`DiscordBot.NewBuilder()...Build()`).
- It needs the token and the permission the route needs in the server. Intents do not matter for REST.

## A simple example

```csharp
using System.Text;
using System.Text.Json;
using SimpleDiscordNet;
using SimpleDiscordNet.Entities;

public static class RawSimple
{
    public static async Task WhoAmIAsync(DiscordBot bot)
    {
        RawRestResponse reply = await bot.SendRawRestAsync(HttpMethod.Get, "/users/@me");

        Console.WriteLine($"Status {reply.StatusCode}");
        Console.WriteLine(Encoding.UTF8.GetString(reply.Body));
    }
}
```

`RawRestResponse` has `StatusCode`, `Body` (bytes, usually UTF-8 JSON, empty for 204) and `ContentType` (or `null`).

## A medium example: send a message with a JSON body

```csharp
using System.Text;
using System.Text.Json;
using SimpleDiscordNet;
using SimpleDiscordNet.Entities;

public static class RawSend
{
    public static async Task SendAsync(DiscordBot bot, ulong guildId, ulong channelId)
    {
        byte[] body = Encoding.UTF8.GetBytes("""{"content":"Sent with a raw call"}""");

        RawRestResponse reply = await bot.SendRawRestAsync(
            HttpMethod.Post,
            $"/channels/{channelId}/messages",
            body,
            guildId: guildId,                 // counts the call in this server's statistics
            auditReason: "Raw call example"); // shows in the audit log for routes that support it

        if (reply.StatusCode is >= 200 and < 300)
        {
            using JsonDocument json = JsonDocument.Parse(reply.Body);
            Console.WriteLine($"Sent message {json.RootElement.GetProperty("id").GetString()}");
        }
        else
        {
            // Discord's error reply is in the body, as for every call
            Console.WriteLine($"Discord said {reply.StatusCode}: {Encoding.UTF8.GetString(reply.Body)}");
        }
    }
}
```

## What the call does for you

- It goes through the same rate limiter and retries as every other call. A 429 is waited out and the call is sent again.
- A 5xx answer is retried (1, 2, 4, 8, 16 seconds) except for POST, because a POST that failed with a 5xx may already have taken effect and a retry could post it twice. When the retries run out, the last 5xx is returned.
- Other error statuses (400, 403, 404 and so on) are **returned**, not thrown. Check `StatusCode` yourself.
- The traffic rules for the server or channel in the route apply ([Traffic Control](Traffic-Control)).

## What it throws

| Exception | When |
|-----------|------|
| `ArgumentException` | The route does not start with `/`, or has a `\` or `#` anywhere (write `%23` for a literal `#`), or its path has an empty segment (`//`), a `.` or `..` segment (also as `%2e`) or `://`. The query part after `?` may hold an address, such as `?after=https://example.com/x` |
| `RestRateLimitedException` | Discord still answered 429 after 5 retries. It is an `HttpRequestException` with status 429, and `RetryAfter` has the wait from Discord's last answer |
| `RestCallDroppedException` | A cap you set in [Traffic Control](Traffic-Control) is reached and its rule says `Drop` |
| `HttpRequestException` | The reply body is larger than 16 MiB, or the network failed |
| `TaskCanceledException` | The reply body stops arriving and 30 seconds pass |
| `OperationCanceledException` | You cancelled with the token |

```csharp
try
{
    RawRestResponse reply = await bot.SendRawRestAsync(HttpMethod.Get, "/guilds/123/preview");
    // check reply.StatusCode
}
catch (RestRateLimitedException ex)
{
    // Discord kept saying "slow down". Try later.
    Console.WriteLine($"Rate limited; Discord asked for {ex.RetryAfter.TotalSeconds:F1} s");
}
```

`RestRateLimitedException` and `RestCallDroppedException` are in the `SimpleDiscordNet.Rest` namespace.

## Common mistakes

- Treating a returned 404 or 403 as success because no exception came. Always check `StatusCode`.
- Putting the full address (`https://discord.com/api/...`) in the route. Give only the path.
- Building a route from user text without checking it. The library refuses odd routes with `ArgumentException`, but parse IDs as `ulong` first so a user can't point the call at another route.
- Catching only `HttpRequestException` and missing that error statuses are not thrown at all.

## Next steps

- [Rate Limit Monitoring](Rate-Limit-Monitoring) for how limits and retries work
- [Traffic Control](Traffic-Control)
- [Raw Mode](Raw-Mode) if you run the library as a gateway and proxy only
