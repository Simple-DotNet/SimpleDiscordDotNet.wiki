# Getting Started

Make a Discord bot with a working slash command in a few minutes.

## Before you start

- The [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and a code editor (Visual Studio, VS Code or Rider).
- A Discord account and a server where you can add a bot.
- The library has no other dependencies: you add one NuGet package.

## 1. Create the bot in Discord

Discord changes its website now and then, so if a button has moved, look for the same name nearby.

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and choose **New Application**. Give it a name.
2. Open **Bot** in the sidebar. Under **Token**, choose **Reset Token** and copy it. **Keep the token secret.** Anyone who has it controls your bot. Never put it in a file you commit.
3. Under **Privileged Gateway Intents**, leave everything off for now. Slash commands need none. You turn on **Server Members** only when you use member events, and **Message Content** only when you read message text. See [Events](Events#required-intents).
4. Open **OAuth2**, then **URL Generator**. Select the scopes `bot` and `applications.commands`, and the permissions your bot needs (for example Send Messages). Open the address it makes and add the bot to your server.

## 2. Create the project

```bash
dotnet new console -n MyDiscordBot
cd MyDiscordBot
dotnet add package SimpleDiscordDotNet
```

See [Installation](Installation) for other ways to install and the target frameworks.

Put the token in an environment variable, so it never appears in your code:

```bash
# Windows PowerShell
$env:DISCORD_TOKEN="your_bot_token_here"

# Windows CMD
set DISCORD_TOKEN=your_bot_token_here

# Linux or macOS
export DISCORD_TOKEN="your_bot_token_here"
```

## 3. A simple example: one command

Create `BasicCommands.cs`:

```csharp
using SimpleDiscordNet.Commands;

namespace MyDiscordBot;

public sealed class BasicCommands
{
    [SlashCommand("ping", "Check if the bot is responding")]
    public async Task PingAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Pong!");
    }

    [Ephemeral]
    [SlashCommand("hello", "Say hello (only you see the reply)")]
    public async Task HelloAsync(InteractionContext ctx)
    {
        await ctx.RespondAsync("Hello!");
    }
}
```

Replace `Program.cs` with:

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;
using SimpleDiscordNet.Events;

string token = Environment.GetEnvironmentVariable("DISCORD_TOKEN")
    ?? throw new InvalidOperationException("Set the DISCORD_TOKEN environment variable first.");

await using DiscordBot bot = DiscordBot.NewBuilder()
    .WithToken(token)
    .WithIntents(DiscordIntents.Guilds)
    .WithCommandRegistration(CommandRegistration.PerServer) // commands show up at once
    .Build();

DiscordEvents.Log += (_, msg) => Console.WriteLine($"[{msg.Level}] {msg.Message}");
DiscordEvents.Error += (_, ex) => Console.WriteLine($"Error: {ex.Message}");

await bot.StartAsync();
Console.WriteLine("Bot is running. Press Ctrl+C to stop.");

using CancellationTokenSource stop = new();
Console.CancelKeyPress += (_, e) => { e.Cancel = true; stop.Cancel(); };

try { await Task.Delay(Timeout.Infinite, stop.Token); }
catch (OperationCanceledException) { }

Console.WriteLine("Shutting down...");
```

Run it with `dotnet run`, then type `/ping` and `/hello` in your server.

What to notice:

- You never register commands. The source generator finds every `[SlashCommand]` while you build.
- Command names must be lowercase, 1 to 32 characters, with letters, numbers, `-` and `_` only. The build tells you if a name breaks the rule.
- `[Ephemeral]` makes the reply visible only to the person who ran the command.
- If your command takes longer than a moment, the library answers Discord for you ("thinking...") and sends your reply when it is ready (auto-defer). See [Auto Defer and Responses](Auto-Defer-and-Responses).
- `await using` stops the bot cleanly when the program ends.

### Why `PerServer`?

By default (`CommandRegistration.Global`) the bot sends one list of commands for every server, and Discord can take up to an hour to show a change. `PerServer` gives each server its own list, which shows at once. It is the better choice while you are building. See [Command Registration](Command-Registration).

## 4. A medium example: options, a group and an embed

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;

namespace MyDiscordBot;

[SlashCommandGroup("fun", "Fun commands")]
public sealed class FunCommands
{
    // /fun greet name:Sam
    [SlashCommand("greet", "Greet someone")]
    public async Task GreetAsync(
        InteractionContext ctx,
        [CommandOption("name", "Who to greet")] string name)
    {
        await ctx.RespondAsync($"Hello, {name}!");
    }

    // /fun info
    [SlashCommand("info", "Show bot info")]
    public async Task InfoAsync(InteractionContext ctx)
    {
        EmbedBuilder embed = new EmbedBuilder()
            .WithTitle("Bot Information")
            .WithDescription("A simple bot built with SimpleDiscordDotNet.")
            .WithColor(DiscordColor.Blurple)
            .AddField("Library", "SimpleDiscordDotNet", inline: true);

        await ctx.RespondAsync(embed: embed);
    }
}
```

More on options: [Command Options](Command-Options). More on embeds: [Embeds](Embeds).

## Troubleshooting

| Problem | What to check |
|---------|---------------|
| `/ping` does not appear | Did you add the bot with the `applications.commands` scope? With the default `Global` registration, a change can take up to an hour; use `PerServer`. Refresh Discord with Ctrl+R |
| The bot does not connect | The token is wrong or empty. Read the console: `DiscordEvents.Log` and `DiscordEvents.Error` print why |
| "Disallowed intents" close code (4014) | You asked for an intent that is not turned on in the Developer Portal (Presence, Server Members or Message Content) |
| The bot can't do something | The bot lacks a permission in the server or channel, or its role is below the role it changes |
| A command in a DM does nothing | Commands only work in servers unless marked `[Global(AllowDMs = true)]` |

More answers are in the [FAQ](FAQ).

## Next steps

- [Beginners Guide](Beginners-Guide) explains how the pieces fit together
- [Commands](Commands) and [Slash Commands](Slash-Commands) for everything a command can do
- [Components](Components) for buttons and menus
- [Embeds](Embeds), [Events](Events), [Moderation](Moderation) and [Entities](Entities)
- [Examples](Examples) for complete small bots
- [Configuration](Configuration) for dependency injection and settings
