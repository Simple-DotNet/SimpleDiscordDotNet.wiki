# Rate Limit Monitoring

See how close the bot is to Discord's request limits, and be told when it is limited.

## Before you start

- Discord limits how fast a bot may call its REST API: 50 calls per second for the whole bot, plus a separate limit for each group of routes (a "bucket"). The library already waits for these limits, so most bots never need this page.
- Look at it if the bot feels slow, if you see `RestRateLimitedException`, or if you run in many servers.
- The same numbers for the whole bot, with figures per server and shard, are in [Statistics](Statistics). Sharing the limit between servers is in [Traffic Control](Traffic-Control).

## What the library does for you

- **Buckets.** It tracks Discord's buckets (from the `X-RateLimit-Bucket` header) per channel, server or webhook.
- **Waits before a 429.** When a bucket is used up, the next call waits for it to reset instead of being refused.
- **Retries.** A 429 is retried up to 5 times, after the wait Discord asks for. When it is still refused after the fifth retry, the call throws `RestRateLimitedException` (an `HttpRequestException` with status 429; its `RetryAfter` has Discord's last wait).
- **Server errors.** A 5xx answer is retried up to 5 times with exponential backoff (1, 2, 4, 8, 16 seconds), except for POST: Discord may have processed a POST that returned a 5xx, so repeating it could send a message twice. After the retries the last answer is used as it is.
- **No retry** for other 4xx errors, or when you cancel the call with its `CancellationToken`.
- **Raw calls.** [Raw REST Calls](Raw-REST-Calls) go through the same limiter and retries.

## A simple example: ask the bot

```csharp
using SimpleDiscordNet;

public static class RateLimitSimple
{
    public static void Show(DiscordBot bot)
    {
        Console.WriteLine($"429 answers so far: {bot.RateLimitMonitor.GetTotal429Count()}");
        Console.WriteLine($"Waits before a limit: {bot.RateLimitMonitor.GetTotalPreEmptiveWaits()}");
        Console.WriteLine($"Buckets limited now: {bot.RateLimitMonitor.GetRateLimitedBuckets().Count}");
    }
}
```

A bucket is "limited" while it has no calls left until it resets.

## A medium example: events

Three static events tell you what the limiter is doing. They are on `RateLimitEventManager`, so you need no bot object.

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Rest;

RateLimitEventManager.BucketUpdated += (sender, e) =>
    Console.WriteLine($"Bucket {e.BucketId}: {e.Remaining}/{e.Limit} left");

RateLimitEventManager.RateLimitHit += (sender, e) =>
    Console.WriteLine($"Rate limited on {e.Route} (bucket {e.BucketId}), retry after {e.RetryAfter.TotalSeconds}s, global: {e.IsGlobal}, total 429s: {e.Total429Count}");

RateLimitEventManager.PreEmptiveWait += (sender, e) =>
    Console.WriteLine($"Waiting {e.WaitDuration.TotalSeconds:F1}s before {e.Route} ({e.Remaining}/{e.Limit} left)");
```

`RateLimitHit` is a 429 Discord actually sent. `PreEmptiveWait` is the library waiting so it does not get one.

Like every static event, subscribe once and keep the handler quick.

## Ask about buckets

`bot.RateLimitMonitor` (an `IRateLimitMonitor`) answers on demand:

| Method | Returns |
|--------|---------|
| `GetAllBuckets()` | Every bucket, as `RateLimitBucketInfo` |
| `GetBucket(bucketId)` | One bucket, or `null` |
| `GetRateLimitedBuckets()` | Buckets with no calls left right now |
| `GetMostUtilizedBucket()` | The bucket with the least left, in percent |
| `GetTotal429Count()` | 429 answers so far |
| `GetTotalPreEmptiveWaits()` | Waits before a limit so far |

A `RateLimitBucketInfo` has `BucketId`, `Route`, `Remaining`, `Limit`, `RemainingPercentage`, `ResetAt`, `TimeUntilReset`, `IsRateLimited`, `TotalRequests`, `TotalWaits` and `Total429s`.

## More examples

A console dashboard, alerts when a bucket runs low, queries and a metrics export are on [Rate Limit Examples](Rate-Limit-Examples).

## Common mistakes

- Treating pre-emptive waits as errors. They are the limiter working; a `RateLimitHit` (a real 429) is the one to watch.
- Sending many calls in a loop and ignoring `RestRateLimitedException`. Catch it and try again later.
- Retrying a POST yourself after a 5xx without checking whether the first one went through.
- Hitting limits often. Reduce the calls: use [Message Queues](Message-Queues), the cache ([Entity Cache and Preload](Entity-Cache-and-Preload)) and [Traffic Control](Traffic-Control).

## Next steps

- [Rate Limit Examples](Rate-Limit-Examples)
- [Statistics](Statistics)
- [Traffic Control](Traffic-Control)
- [Message Queues](Message-Queues)
- [Raw REST Calls](Raw-REST-Calls)
