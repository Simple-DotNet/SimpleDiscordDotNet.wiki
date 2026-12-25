# Changelog 1.13.1

What changed in SimpleDiscordDotNet 1.13.1 compared with 1.13.0. This release fixes one bug in server hosting. There are no breaking changes, and bots need no code changes.

## Who needs it

- **You host other bots (clients) with `ServerHosting`:** update the host. The fix is in the host, so clients can stay on 1.13.0.
- **Everyone else:** nothing changes for your bot.

## What is fixed

**A client that was removed and added again couldn't edit its earlier messages.**

`RemoveClient` threw away the host's record of which messages the client had made. When a client was added to that server again, the host took the client's older messages for the bot's own. It refused to let the client edit them (403, "that message is the host bot's own"), and sent clicks on their buttons and menus to the bot.

This happened when you:

- gave a client a new key, by removing it and adding it again;
- renamed a client that way;
- unlinked a server and linked it again.

A client that only lost its connection and came back was not affected.

Now the host keeps the record when it removes a client:

- A client added to that server later can edit the removed client's messages.
- It also gets the clicks on them, unless the bot itself handles that custom ID.
- The bot's own messages stay the bot's: a client still can't edit them.

## Good to know

- **Giving a server to a different customer?** That customer's client can edit the earlier client's messages too. Delete those messages first if it shouldn't.
- The record lives in the host's memory. It covers messages from the last 7 days that were made after the host started, except those of its first minute.

See [Hosting Clients](Hosting-Clients) for how removing a client works.
