DSharpPlus Version 5 will include many breaking changes to your bots, As will Version 5 of Scaffolding.

For the DSharpPlus Changes, visit: https://dsharpplus.github.io/DSharpPlus/articles/migration/4x_to_5x.html 

Here is what is changing in Scaffolding:

 - Rewrite of plugin system to now use [natemcmaster/DotNetCorePlugins](https://github.com/natemcmaster/DotNetCorePlugins)
 - Removed DSharpPlus.CommandsNext and DSharpPlus.SlashCommands as these have been deprecated for DSharpPlus.Commands 
 - Removed support for dotnet6 in favour of dotnet9 (This is required for DSharpPlus
 - With the change to how Commands are handled within DSharpPlus, the way to add commands (Regardless of Slash to Text commands) is now to add the commands to bot.CommandsList (See Example Below):

```
var exampleCommands = CommandBuilder.From(typeof(ExampleCommands));
bot.CommandsList.Add(exampleCommands);
```

This page will be updated as new changes to the codebase are applied.