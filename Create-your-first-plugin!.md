As a standard, it is recommended to you a standard naming convention when creating a plugin.

The suggested name is `MyPlugin.Module` (Where MyPlugin is name of the module you are creating)

Once you create your Project you will need to edit the csproj file and add the following below `<TargetFramework>net6.0</TargetFramework>`

```xml
<CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
<AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
```

Lastly, Create 3 Directories.

* Classes (This is were you will put any supporting classes such as Database actions)
* Commands (This is where you will create your Command based classes)
* ApplicationCommands (This is where you will create you Slash Command Specific Classes)


Lets start by creating a class called `MyPlugin` and a class called `Options` 

Now, depending on if you are using Sharding or not there are a few differences

For One-Off Bots We will have the MyPlugin class extend `IPlugin` and for a bot that will be in multiple servers and require sharding we need to extend `IShardPlugin`

You should now have something that looks like this:

```cs
namespace MyPlugin.Module
{
    public class MyPlugin : IShardPlugin
    {
    }
}
```
Next we need to add some methods.

First we'll start with `Name` and `Description `. This is the name of your plugin as well as a description of what it does.
Additionally we need to set a plugin version. 

```cs
public string Name => "My Plugin";
public string Description => "This Is My First Plugin";
public int Version => '1';
```

Finally we need to create our `ILogger` which will handle logging for us.

```cs
public static ILogger<Logger> Logger;
```

Now we can create our `InitPlugin` method that the worker service will call to load this plugin
(Note, this will either use `IBot` or `IShardBot` depending on the mode you are using as mentioned earlier.

```cs
public void InitPlugin(IShardBot bot, ILogger<Logger> logger, DiscordConfiguration discordConfiguration, IConfigurationRoot applicationConfig)
{
    Logger = logger;
    LoadConfig(applicationConfig);
    RegisterCommands(bot);
}
```
Here we are loading in our Main Logger from the worker, loading any special config from the `appsettings.json` and registering our commands.

Lets start with `LoadConfig`, in this function we will load any values from out settings file, such as SQL Connection Details etc.

```cs
private void LoadConfig(IConfigurationRoot applicationConfig)
{
    Options.MySqlHost = applicationConfig.GetValue<string>("SQL:Host");
    Options.MySqlPort = applicationConfig.GetValue<int>("SQL:Port");
    Options.MySqlUsername = applicationConfig.GetValue<string>("SQL:Username");
    Options.MySqlPassword = applicationConfig.GetValue<string>("SQL:Password");
    Options.MySqlDatabase = applicationConfig.GetValue<string>("SQL:Database");
}
```

Next We will Register out commands passing in the `bot` object in InitPlugin.

We wont go over how to make commands / SlashCommands as this is better Documented in the DSharpPlus Documentation

```cs
private void RegisterCommands(IShardBot bot)
{
    bot.SlashCommandsExt.RegisterCommands<ExampleSlashCommands>();
    bot.Commands.RegisterCommands<ExampleCommands>();
    Logger.LogInformation($"{Name}: Registered {nameof(ExampleCommands)}!");
}
```
And that is it. You should be good to go. 