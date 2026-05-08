## Command Types

There are 3 different base command types you can use:

* `ClientCommandHandler` - Commands that clients can run in their console, prefixed with a dot.
* `RemoteAdminCommandHandler` - Commands that players with access to the RA can run.
* `GameConsoleCommandHandler` - Commands that only the server can run in its console.

## Individual commands

To create an individual command, you may follow the next example:

Commands need to inherit `ICommand` and have an attribute of the desired typ&#x65;**.**

```csharp
[CommandHandler(typeof(ClientCommandHandler))]
[CommandHandler(typeof(RemoteAdminCommandHandler))]
[CommandHandler(typeof(GameConsoleCommandHandler))]
public class TestCommand : ICommand
{
    public string Command { get; } = "Test"; // The command used in the console.
    public string[] Aliases { get; } = Array.Empty<string>(); // The desired aliases.
    public string Description { get; } = "Test command"; // A small description.

    public bool Execute(ArraySegment<string> arguments, ICommandSender sender, out string response)
    {
        response = "This was a test."; // You need to return a response
        return true; // Return true if the command was executed or false if not (missing permissions...).
    }
}
```

## Parent Commands

You can group different Individual Commands inside a parent command, this will make the commands behave like this: `parent child` being `parent` the parent command and `child` one of the child commands. You can have any amount of child commands you would like to have.

```csharp
[CommandHandler(typeof(RemoteAdminCommandHandler))]
public class TestParentCommand : ParentCommand
{
    public override string Command { get; } = "parent";
    public override string[] Aliases { get; } = Array.Empty<string>();
    public override string Description { get; } = "Test parent command.";

    protected override bool ExecuteParent(ArraySegment<string> arguments, ICommandSender sender, out string response)
    {
        // In the case that child commands weren't found this will run.
        // It is a great moment to display the available subcommands.
        response = "Subcommands: test, test2, test3.";
        return false; // Indicates failure (e.g. red text in RA).
    }
}
```

Child commands are normal commands, but with their `CommandHandler` attribute set to their parent's command type.

```csharp
[CommandHandler(typeof(TestParentCommand))]
public class TestChildCommand : ICommand
{
    public string Command { get; } = "test";
    public string[] Aliases { get; } = Array.Empty<string>();
    public string Description { get; } = "Test command";

    public bool Execute(ArraySegment<string> arguments, ICommandSender sender, out string response)
    {
        response = "This was a test.";
        return true;
    }
}
```

And like that you can easily create commands. Any commands in your module assembly will be registered automatically by LabAPI.
