# The Changes
DSharpPlus Version 5 will include many breaking changes to your bots, As will Version 5 of Scaffolding.

For the DSharpPlus Changes, visit: https://dsharpplus.github.io/DSharpPlus/articles/migration/4x_to_5x.html 

Here is what is changing in Scaffolding:

 - Rewrite of plugin system to now use [natemcmaster/DotNetCorePlugins](https://github.com/natemcmaster/DotNetCorePlugins)
 - Removed DSharpPlus.CommandsNext and DSharpPlus.SlashCommands as these have been deprecated for DSharpPlus.Commands 
 - Removed support for dotnet6 in favor of dotnet9 (This is required for DSharpPlus
 - With the change to how Commands are handled within DSharpPlus, the way to add commands (Regardless of Slash to Text commands) is now to add the commands to bot.CommandsList (See Example Below):
 - Added Support for setting Privileged Intents

## New Method to Register Commands:

```
var exampleCommands = CommandBuilder.From(typeof(ExampleCommands));
bot.CommandsList.Add(exampleCommands);

```
## Privileged Intents / Debug Guild

in `appsettings.json` add the following to the `Discord` section

```
"priviligedIntents": {
    "guildMembers": false,
    "guildPresences": false,
    "messageContents": false
},
"debugGuildId": 0
```

Set any Privileged Intents you plan on using to `true` and make sure you enable them in the Discord Developer Portal.
Setting the debug guild to a guild ID will mean this bot will only work in the specified guild, set it to zero for Production Mode to allow it to be used in all guilds.

## Changes to commands
Commands now have a single Attribute to set the command name, description and permissions.
You should also set a parent command for the class, this would be the "Root" command. For example
For all your "Games" commands you would set the Class to have the command `games`, then each method in the class would have it's own sub command.
Eg: `/games poker {arg 1} {arg 2}`

```
    [Command("examples"), Description("Example Commands"), RequirePermissions(botPermissions: [], userPermissions: [DiscordPermission.UseApplicationCommands])]
    class ExampleCommands
    {
        [
            Command("example"),
            Description("An Example Command"),
            RequirePermissions(botPermissions: [], userPermissions:
                [DiscordPermission.UseApplicationCommands]),
        ]
        
        public async Task RunExampleCommand(
            CommandContext ctx,
            [Parameter("dayofweek")]
            [Description("Day Of Week")]
            [SlashChoiceProvider<DaysOfWeekProvider>]
            int day)
        {
            _ = ctx.DeferResponseAsync();
            
            await ctx.EditResponseAsync($"You Selected {day}");

        }
    }
```

### Slash Command Choices

Slash Command Choices are now handled by a `ChoiceProvider`

The choices available should be within an Enumerable List of type `DiscordApplicationCommandOptionChoice`
For example: 

```
internal class DaysOfWeekProvider : IChoiceProvider
{
    private readonly IEnumerable<DiscordApplicationCommandOptionChoice> _commandOptions = new List<DiscordApplicationCommandOptionChoice>
    {
        new("Monday", "1"),
        new("Tuesday", "2"),
        new("Wednesday", "3"),
        new("Thursday", "4"),
        new("Friday", "5"),
        new("Saturday", "6"),
        new("Sunday", "7")
    };
    ValueTask<IEnumerable<DiscordApplicationCommandOptionChoice>> IChoiceProvider.ProvideAsync(CommandParameter parameter)
    {
        return ValueTask.FromResult(_commandOptions);
    }
}
```

This page will be updated as new changes to the codebase are applied.