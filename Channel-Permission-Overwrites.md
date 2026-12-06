# Channel Permission Overwrites

Allow or deny what a role or a member can do in one channel, without changing the role itself.

Part of [Channels](Entity-Channels).

## Before you start

- The bot needs the Manage Roles permission (Discord's rule for overwrites) and must be above the role or member it changes.
- `PermissionFlags` lists the permissions. You can combine them with `|`.
- An overwrite has two lists: `allow` and `deny`. A permission in neither is "inherited", meaning the role's normal setting decides.

## A simple example: make a channel read-only

```csharp
// Nobody in @everyone can send messages in this channel
await channel.DenyPermissionAsync(everyoneRoleId, PermissionFlags.SendMessages);
```

`everyoneRoleId` is a `ulong`: the @everyone role has the same ID as the server.

## Three ways to change permissions

SimpleDiscordNet provides three ways to manage channel permissions, depending on what objects you have available:

### 1. Channel-Centric API
Use these methods when you have a channel and want to modify permissions by ID:

```csharp
// Add a single permission for a role
await channel.AddPermissionAsync(roleId, PermissionFlags.AttachFiles);

// Add a permission for a specific member
await channel.AddPermissionAsync(userId, PermissionFlags.AttachFiles, isRole: false);

// Remove a permission (resets to inherited/default)
await channel.RemovePermissionAsync(roleId, PermissionFlags.AttachFiles);

// Deny a permission (explicit deny overrides allows)
await channel.DenyPermissionAsync(roleId, PermissionFlags.SendMessages);

// Set multiple permissions with bitwise OR
await channel.ModifyPermissionsAsync(roleId,
    allow: PermissionFlags.SendMessages |
           PermissionFlags.ViewChannel |
           PermissionFlags.AttachFiles |
           PermissionFlags.EmbedLinks);

// Delete all permission overwrites for a target
await channel.DeletePermissionOverwriteAsync(roleId);
```

### 2. Role-Centric API
Use these methods when you have a `DiscordRole` object:

```csharp
// Add permission for this role
await role.AddChannelPermissionAsync(channel, PermissionFlags.AttachFiles);

// Remove permission
await role.RemoveChannelPermissionAsync(channel, PermissionFlags.AttachFiles);

// Deny permission
await role.DenyChannelPermissionAsync(channel, PermissionFlags.SendMessages);

// Set multiple permissions at once
await role.ModifyChannelPermissionsAsync(channel,
    allow: PermissionFlags.SendMessages | PermissionFlags.ViewChannel,
    deny: PermissionFlags.MentionEveryone);

// Delete all overwrites for this role
await role.DeleteChannelPermissionOverwriteAsync(channel);
```

### 3. Member-Centric API
Use these methods when you have a `DiscordMember` object:

```csharp
// Add permission for this member
await member.AddChannelPermissionAsync(channel, PermissionFlags.AttachFiles);

// Remove permission
await member.RemoveChannelPermissionAsync(channel, PermissionFlags.AttachFiles);

// Deny permission (overrides role-based allows)
await member.DenyChannelPermissionAsync(channel, PermissionFlags.SendMessages);

// Set multiple permissions
await member.ModifyChannelPermissionsAsync(channel,
    allow: PermissionFlags.SendMessages | PermissionFlags.ViewChannel);

// Delete all overwrites for this member
await member.DeleteChannelPermissionOverwriteAsync(channel);
```

### Reading Current Permissions

```csharp
// Get permission overwrite for a specific role or member
var overwrite = channel.GetOverwrite(roleId);
if (overwrite != null)
{
    // Check if specific permission is allowed
    if (overwrite.HasAllow(PermissionFlags.SendMessages))
        Console.WriteLine("Send messages is allowed");

    // Check if specific permission is denied
    if (overwrite.HasDeny(PermissionFlags.SendMessages))
        Console.WriteLine("Send messages is denied");
}

// Get all role overwrites
foreach (var roleOverwrite in channel.GetRoleOverwrites())
{
    Console.WriteLine($"Role {roleOverwrite.Id}: Allow={roleOverwrite.Allow}, Deny={roleOverwrite.Deny}");
}

// Get all member overwrites
foreach (var memberOverwrite in channel.GetMemberOverwrites())
{
    Console.WriteLine($"Member {memberOverwrite.Id}: Allow={memberOverwrite.Allow}, Deny={memberOverwrite.Deny}");
}
```

### Common Permission Patterns

```csharp
// Read-only channel for @everyone
await channel.ModifyPermissionsAsync(everyoneRoleId,
    deny: PermissionFlags.SendMessages);

// Private channel visible only to specific role
await channel.ModifyPermissionsAsync(everyoneRoleId,
    deny: PermissionFlags.ViewChannel);
await channel.ModifyPermissionsAsync(privateRoleId,
    allow: PermissionFlags.ViewChannel | PermissionFlags.SendMessages);

// Mute a specific user in a channel
await member.DenyChannelPermissionAsync(channel, PermissionFlags.SendMessages);

// Grant admin-like permissions in a channel
await role.ModifyChannelPermissionsAsync(channel,
    allow: PermissionFlags.ViewChannel |
           PermissionFlags.SendMessages |
           PermissionFlags.ManageMessages |
           PermissionFlags.ManageChannels);
```

## Common mistakes

- Denying a permission to @everyone and then forgetting that role overwrites are checked before member overwrites: a member overwrite that allows it wins.
- Expecting `RemovePermissionAsync` to deny. It resets the permission to inherited; `DenyPermissionAsync` is the one that blocks.
- Changing overwrites on a channel the bot can't see.

## Next steps

- [Channels](Entity-Channels)
- [Permissions](Permissions) for who may run a command.
