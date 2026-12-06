# Generator Errors

The source generator reads your command, component, form and event attributes while you build. When something is wrong (or Discord would refuse it), the build stops with an error named `SDN` and a number, for example `error SDN003: Duplicate command name`. The point is to find the problem on your computer, not after your bot is running.

Find your number below. Each page explains its errors in plain words, with a short wrong example and a fixed one.

## How to read an error

- The error shows the method or class it is about, and what to change. For example: `Slash command name 'ping' is used more than once ('A.One' and 'B.Two')`.
- Every SDN error is a real error, not a warning. The build fails until you fix it.
- A method with some of these errors is left out of the generated code, so you usually don't get a second confusing error on top. A modal handler whose form has its own error gets SDN037 as well.

## The pages

- [Commands and groups](Generator-Errors-Commands): Build errors about handler classes, command and group names, and where commands are registered.
- [Options and limits](Generator-Errors-Options): Build errors about command options, names, texts and Discord's size limits.
- [Components and modals](Generator-Errors-Components-and-Modals): Build errors about button and select handlers, component IDs and pop-up forms.
- [Checks and events](Generator-Errors-Checks-and-Events): Build errors about checks, cooldowns and server lists, event handlers, owner events, error handlers and shard data.

## Every number

| ID | Meaning | Page |
|----|---------|------|
| [SDN001](Generator-Errors-Commands#sdn001) | Handler type can't be created | Commands and groups |
| [SDN002](Generator-Errors-Commands#sdn002) | Subcommand group requires a top-level command group | Commands and groups |
| [SDN003](Generator-Errors-Commands#sdn003) | Duplicate command name | Commands and groups |
| [SDN004](Generator-Errors-Commands#sdn004) | Unsupported slash command parameter type | Commands and groups |
| [SDN005](Generator-Errors-Components-and-Modals#sdn005) | Modal handler needs a form parameter | Components and modals |
| [SDN006](Generator-Errors-Components-and-Modals#sdn006) | Unsupported modal field | Components and modals |
| [SDN007](Generator-Errors-Components-and-Modals#sdn007) | Wrong number of modal fields | Components and modals |
| [SDN008](Generator-Errors-Components-and-Modals#sdn008) | Modal form needs a parameterless constructor | Components and modals |
| [SDN009](Generator-Errors-Commands#sdn009) | Enum doesn't fit Discord's choices | Commands and groups |
| [SDN010](Generator-Errors-Components-and-Modals#sdn010) | Component ID parameter problems | Components and modals |
| [SDN011](Generator-Errors-Checks-and-Events#sdn011) | Unknown event, or wrong event handler parameters | Checks and events |
| [SDN012](Generator-Errors-Checks-and-Events#sdn012) | Wrong or extra `[OnCommandError]` method | Checks and events |
| [SDN013](Generator-Errors-Checks-and-Events#sdn013) | `[ShardContext]` used wrongly | Checks and events |
| [SDN014](Generator-Errors-Commands#sdn014) | `[Global]` on a grouped command | Commands and groups |
| [SDN015](Generator-Errors-Checks-and-Events#sdn015) | `[ServerList]` on a grouped command | Checks and events |
| [SDN016](Generator-Errors-Checks-and-Events#sdn016) | Unknown owner event, or wrong parameters | Checks and events |
| [SDN017](Generator-Errors-Checks-and-Events#sdn017) | Global command with a server list | Checks and events |
| [SDN018](Generator-Errors-Commands#sdn018) | Group classes disagree | Commands and groups |
| [SDN019](Generator-Errors-Options#sdn019) | Invalid option setting | Options and limits |
| [SDN020](Generator-Errors-Options#sdn020) | Wrong autocomplete return type | Options and limits |
| [SDN021](Generator-Errors-Options#sdn021) | Unsupported handler parameter | Options and limits |
| [SDN022](Generator-Errors-Options#sdn022) | Invalid command name | Options and limits |
| [SDN023](Generator-Errors-Options#sdn023) | Required option after an optional one | Options and limits |
| [SDN024](Generator-Errors-Options#sdn024) | Text too long for Discord | Options and limits |
| [SDN025](Generator-Errors-Options#sdn025) | Too many | Options and limits |
| [SDN026](Generator-Errors-Options#sdn026) | Choices with autocomplete | Options and limits |
| [SDN027](Generator-Errors-Options#sdn027) | Duplicate option name | Options and limits |
| [SDN028](Generator-Errors-Options#sdn028) | Command too long for Discord | Options and limits |
| [SDN029](Generator-Errors-Commands#sdn029) | Handler can't be called from generated code | Commands and groups |
| [SDN030](Generator-Errors-Components-and-Modals#sdn030) | Invalid component handler | Components and modals |
| [SDN031](Generator-Errors-Components-and-Modals#sdn031) | Duplicate component handler | Components and modals |
| [SDN032](Generator-Errors-Checks-and-Events#sdn032) | `[RequirePermissions]` on a method with no member | Checks and events |
| [SDN033](Generator-Errors-Checks-and-Events#sdn033) | `[ServerList]` without a list name | Checks and events |
| [SDN034](Generator-Errors-Checks-and-Events#sdn034) | `[Cooldown]` with seconds that can't work | Checks and events |
| [SDN035](Generator-Errors-Checks-and-Events#sdn035) | Check on a method that isn't an interaction handler | Checks and events |
| [SDN036](Generator-Errors-Components-and-Modals#sdn036) | Modal form can't be used from generated code | Components and modals |
| [SDN037](Generator-Errors-Components-and-Modals#sdn037) | Modal handler's form can't be used | Components and modals |

## Next

- [Commands](Commands) and [Components](Components): the overview pages
