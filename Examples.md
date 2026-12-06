# Examples

Complete small bots you can copy, and a guide to the page that explains each feature.

## Before you start

- Do [Getting Started](Getting-Started) first. It makes the project and puts the token in an environment variable.
- Every bot below uses the same `Program.cs`. Only the handler classes change. Put each class in its own file in your project; you do not register them.
- Replace placeholder IDs such as `123456789012345678` with your own.

## The shared Program.cs

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Events;

string token = Environment.GetEnvironmentVariable("DISCORD_TOKEN")
    ?? throw new InvalidOperationException("Set the DISCORD_TOKEN environment variable first.");

await using DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken(token)
    // Guilds for servers, GuildMembers for the welcome bot (privileged: switch it on in the Developer Portal)
    .WithIntents(DiscordIntents.Guilds | DiscordIntents.GuildMembers)
    .WithCommandRegistration(CommandRegistration.PerServer)
    .Build();

DiscordEvents.Log += (_, msg) => Console.WriteLine($"[{msg.Level}] {msg.Message}");
DiscordEvents.Error += (_, ex) => Console.WriteLine($"Error: {ex.Message}");

await bot.StartAsync();
await Task.Delay(Timeout.Infinite);
```

If you only want the simplest start, `QuickStart.CreateBot(token, perServerCommands: true)` builds a bot with the usual intents (servers, messages, message content, direct messages) in one line. `QuickStart.CreateFullBot` adds reactions and members. Both return the same `DiscordBot` as the builder. The builder is clearer about what you asked for, so the examples use it.

## Bot 1: ping and info (simple)

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;

public sealed class PingBot
{
    [SlashCommand("ping", "Check if the bot is responding")]
    public string Ping() => "Pong!";

    [Ephemeral]
    [SlashCommand("info", "About this bot")]
    public async Task InfoAsync(InteractionContext ctx)
    {
        EmbedBuilder embed = new EmbedBuilder()
            .WithTitle("About")
            .WithDescription("A small bot built with SimpleDiscordDotNet.")
            .WithColor(DiscordColor.Blurple);

        await ctx.RespondAsync(embed: embed);
    }
}
```

A command can reply just by returning text. Pages: [Commands](Commands), [Embeds](Embeds).

## Bot 2: welcome bot (events, an embed and a button)

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Events;
using SimpleDiscordNet.Extensions;

public sealed class WelcomeBot
{
    private const string WelcomeChannelName = "welcome";

    // Needs the GuildMembers intent
    [OnMemberJoined]
    public async Task WelcomeAsync(MemberEvent e)
    {
        DiscordChannel? channel = e.Guild.Channels.FirstOrDefault(c => c.Name == WelcomeChannelName);
        if (channel is null) return;

        EmbedBuilder embed = EmbedPresets.UserProfile(e.User.Username, e.User.GetAvatarUrl())
            .WithTitle($"Welcome, {e.User.DisplayName}!")
            .WithDescription("We are glad you are here.")
            .WithColor(DiscordColor.DiscordGreen)
            .AddField("Account created", DiscordFormatting.Timestamp(e.User.CreatedAt, TimestampStyle.Relative), inline: true);

        MessageBuilder message = new MessageBuilder()
            .WithContent(DiscordFormatting.MentionUser(e.User.Id.ToString()))
            .WithEmbed(embed)
            .WithButton("Read the rules", "rules", style: 1);

        await channel.SendMessageAsync(message);
    }

    [Ephemeral]
    [ButtonHandler("rules")]
    public async Task RulesAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("1. Be kind. 2. No spam. 3. Have fun.");
    }
}
```

Pages: [Events](Events), [Embeds](Embeds), [Text Formatting](Text-Formatting), [Components](Components).

## Bot 3: status bot (presence and statistics)

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Statistics;

public sealed class StatusBot(DiscordBot bot)
{
    [Ephemeral]
    [SlashCommand("stats", "Show how the bot is doing")]
    public string Stats()
    {
        BotStatistics stats = bot.GetStatistics();
        return $"{stats.ServerCount} servers, {stats.RestCalls} REST calls, {stats.Rest429s} rate limited.";
    }

    [Ephemeral]
    [SlashCommand("playing", "Change what the bot is playing")]
    public async Task PlayingAsync(
        InteractionContext ctx,
        [CommandOption("game", "What to play")] string game)
    {
        await bot.SetGameAsync(game);
        await ctx.RespondAsync($"Now playing {game}.");
    }
}
```

The bot comes in through the class constructor. Pages: [Presence](Presence), [Statistics](Statistics). Anyone in the server could change the status here; add `[RequirePermissions(PermissionFlags.Administrator)]` to limit it ([Permissions](Permissions)).

## Bot 4: moderation bot

Ban, time out and read the audit log with slash commands: see [Moderation Bot Example](Moderation-Bot-Example).

## Find a feature

| I want to... | Read |
|--------------|------|
| Send a message, with text, an embed or buttons | [Entities](Entities), [Channels](Entity-Channels), [Embeds](Embeds), [Components](Components) |
| Reply with files, or only to one person | [Auto Defer and Responses](Auto-Defer-and-Responses) |
| Give a command options and choices | [Command Options](Command-Options) |
| Limit who can use a command, or add a cooldown | [Command Checks and Cooldowns](Command-Checks-and-Cooldowns), [Permissions](Permissions) |
| Ask yes or no, or show pages | [Interactive Questions](Interactive-Questions) |
| Open a form | [Modals](Modals) |
| React to events | [Events](Events), [Event Examples](Event-Examples) |
| Ban, kick, time out, assign roles | [Moderation](Moderation), [Voice Moderation](Voice-Moderation), [Audit Logs](Audit-Logs) |
| Make text bold, mention people, show times | [Text Formatting](Text-Formatting) |
| Set the bot's status | [Presence](Presence) |
| Work with channels, members, roles and messages | [Entities](Entities) |
| Send many log lines without hitting limits | [Message Queues](Message-Queues) |
| Run in many servers | [Sharding](Sharding) |
| See every feature with a simple and a realistic example | [Feature Examples](Feature-Examples) |

## Next steps

- [Beginners Guide](Beginners-Guide)
- [FAQ](FAQ)
- [API Reference](API-Reference)
