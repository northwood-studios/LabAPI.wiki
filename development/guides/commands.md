---
description: You can create commands inside your plugins for users to interact with.
---

# ❗ Commands

## Command Types

There are 3 different base command types you can use:

* `ClientCommandHandler` - Commands that clients can run on their console, prefixed with a dot.
* `RemoteAdminCommandHandler` - Commands that players with access to the RA can run.
* `GameConsoleCommandHandler` - Commands that only the server can run on its console.

## Individual commands

To create an individual command, you may follow the next example:

{% hint style="warning" %}
Commands need to inherit `ICommand` and have an attribute of the desired typ&#x65;**.**
{% endhint %}

```csharp
[CommandHandler(typeof(ClientCommandHandler))]
[CommandHandler(typeof(RemoteAdminCommandHandler))]
[CommandHandler(typeof(GameConsoleCommandHandler))]
public class TestCommand : ICommand
{
    public bool Execute(ArraySegment<string> arguments, ICommandSender sender, out string response)
    {
        response = "This was a test."; // You need to return a response
        return true; // Return true if the command was executed or false if not (missing permissions...).
    }

    public string Command { get; } = "Test"; // The command used in the console.
    public string[] Aliases { get; } = Array.Empty<string>(); // The desired aliases.
    public string Description { get; } = "Test command"; // A small description.
}
```

## Parent Commands

You can group different Individual Commands inside a parent command, this will make the commands behave like this: `.parent child` being `parent` the parent command and `child` one of the child commands. You can have any amount of child commands you would like to have.

<pre class="language-csharp"><code class="lang-csharp">[CommandHandler(typeof(RemoteAdminCommandHandler))]
<strong>public class TestParentCommand : ParentCommand
</strong>{
<strong>    protected override bool ExecuteParent(ArraySegment&#x3C;string> arguments, ICommandSender sender, out string response)
</strong><strong>    {
</strong><strong>        // In the case that child commands weren't found this will run.
</strong><strong>        // It is a great moment to display the available subcommands.
</strong><strong>        response = "Subcommands: test, test2, test3.";
</strong><strong>        return false; // We are returning false because we are not handling any logic here.
</strong><strong>    }
</strong>
    public override string Command { get; } = "parent";
    public override string[] Aliases { get; } = Array.Empty&#x3C;string>();
    public override string Description { get; } = "Test parent command.";
}
</code></pre>

Child commands are normal commands, but with their `CommandHandler` attribute set to their parent's command type.

<pre class="language-csharp"><code class="lang-csharp"><strong>[CommandHandler(typeof(TestParentCommand))]
</strong>public class TestChildCommand : ICommand
{
    public bool Execute(ArraySegment&#x3C;string> arguments, ICommandSender sender, out string response)
    {
        response = "This was a test.";
        return true;
    }

    public string Command { get; } = "test";
    public string[] Aliases { get; } = Array.Empty&#x3C;string>();
    public string Description { get; } = "Test command";
}
</code></pre>

And like that you can easily create commands. Any commands in your module assembly will be registered automatically by LabAPI.

<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption><p>Example of a RemoteAdmin command.</p></figcaption></figure>
