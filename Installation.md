# Installation

Add SimpleDiscordDotNet to a .NET project.

## Before you start

- The .NET 10 SDK (the library targets `net10.0`).
- A project to add it to. A new console project is enough: `dotnet new console -n MyDiscordBot`.

## A simple example: the command line

```bash
dotnet add package SimpleDiscordDotNet
```

That is all. The package holds the library and the source generator that finds your commands.

## A medium example: edit the project file by hand

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="SimpleDiscordDotNet" Version="1.13.0" />
  </ItemGroup>
</Project>
```

The library has no other package dependencies, so nothing else is added to your project. It is marked as Native AOT and trim compatible (see [Performance](Performance-Optimizations#native-aot)).

## Prerequisites

Before installing SimpleDiscordNet, ensure you have:

- **.NET SDK 10.0 or newer** - [Download here](https://dotnet.microsoft.com/download/dotnet/10.0)
- **C# 14** (included with .NET 10 SDK)
- **A Discord bot token** - see [Getting Started](Getting-Started#1-create-the-bot-in-discord)

### Checking Your .NET Version

```bash
dotnet --version
```

You should see `10.0.x` or higher.

---

## NuGet Installation (Recommended)

The easiest way to install SimpleDiscordNet is via NuGet. The package includes both the runtime library and the source generator.

### Using .NET CLI

```bash
dotnet add package SimpleDiscordDotNet
```

### Using Package Manager Console (Visual Studio)

```powershell
Install-Package SimpleDiscordDotNet
```

### Using Visual Studio GUI

1. Right-click your project in Solution Explorer
2. Select **Manage NuGet Packages**
3. Search for **SimpleDiscordDotNet**
4. Click **Install**

### Manually Editing .csproj

Add this to your project file:

```xml
<ItemGroup>
  <PackageReference Include="SimpleDiscordDotNet" Version="*" />
</ItemGroup>
```

**Note:** Replace `*` with a specific version number for production apps.

---

## Source Reference (Advanced)

For contributors or if you need to modify the library locally, you can reference the projects directly.

### Important

You must include **BOTH** projects:
- `SimpleDiscordNet.csproj` - Runtime library
- `SimpleDiscordNet.Generators.csproj` - Source generator

Without the generator, command/component discovery won't work.

### Clone the Repository

```bash
git clone https://github.com/Simple-DotNet/SimpleDiscordDotNet.git
```

### Add the Projects to Your Solution

```bash
dotnet sln add SimpleDiscordDotNet/SimpleDiscordNet/SimpleDiscordNet.csproj
dotnet sln add SimpleDiscordDotNet/SimpleDiscordNet.Generators/SimpleDiscordNet.Generators.csproj
dotnet add <YourApp.csproj> reference SimpleDiscordDotNet/SimpleDiscordNet/SimpleDiscordNet.csproj
```

### Reference the Generator as an Analyzer

A plain project reference doesn't run a source generator. Add this to your app's project file:

```xml
<ItemGroup>
  <ProjectReference Include="SimpleDiscordDotNet/SimpleDiscordNet.Generators/SimpleDiscordNet.Generators.csproj"
                    OutputItemType="Analyzer"
                    ReferenceOutputAssembly="false" />
</ItemGroup>
```

Build the solution to trigger source generation.

---

## Verifying Installation

### 1. Check Build Output

Build your project:

```bash
dotnet build
```

You should see no errors related to SimpleDiscordNet.

### 2. Test Import

Create a test file:

```csharp
using SimpleDiscordNet;
using SimpleDiscordNet.Commands;

Console.WriteLine("SimpleDiscordNet is installed!");
```

If there are no errors, the installation is successful.

### 3. Verify Source Generator

The source generator should automatically discover commands and components. You'll know it's working when your `[SlashCommand]` and `[ComponentHandler]` attributes work correctly at runtime.

---

## Project Structure

After installation, your project should look like this:

```
YourBotProject/
├── YourBotProject.csproj (references SimpleDiscordDotNet)
├── Program.cs (bot startup code)
└── Commands/
    ├── BasicCommands.cs
    └── ... (your command files)
```

---

## Next Steps

Now that SimpleDiscordNet is installed:

1. **[Create your first bot](Getting-Started)** - Follow the getting started guide
2. **[Configure the Discord application](Getting-Started#1-create-the-bot-in-discord)** - Get your bot token and intents
3. **[Write slash commands](Commands)** - Add functionality to your bot
4. **[Changelog 1.13.0](Changelog-1.13.0)** - What changed, if you upgrade

---

## Troubleshooting

### Package Not Found

If NuGet can't find the package:

```bash
# Clear NuGet cache
dotnet nuget locals all --clear

# Try installing again
dotnet add package SimpleDiscordDotNet
```

### Source Generator Not Working

If commands aren't being discovered:

1. Clean and rebuild:
   ```bash
   dotnet clean
   dotnet build
   ```

2. Verify both projects are referenced (for source reference installs)

3. Check that your command classes are marked with `[SlashCommand]` attributes

4. Ensure your project targets `net10.0`

### Version Conflicts

If you get version conflicts:

```xml
<ItemGroup>
  <PackageReference Include="SimpleDiscordDotNet" Version="1.13.0" />
</ItemGroup>
```

Specify an explicit version number. If you upgrade from an earlier version, read [Changelog 1.13.0](Changelog-1.13.0) first.

---

**Need help?** Check the [FAQ](FAQ) or open an issue on [GitHub](https://github.com/Simple-DotNet/SimpleDiscordDotNet/issues).
