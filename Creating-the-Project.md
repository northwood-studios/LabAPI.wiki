# ❔ Creating the Project

To create a LabAPI plugin, you will need the following:

- [.NET 10 SDK](https://dot.net) (.NET 8 or newer)
- [SCP: Secret Laboratory Dedicated Server](#dedicated-server)
- An IDE, code editor or text editor

Choose the section below for your IDE or tool:

- [JetBrains Rider](#jetbrains-rider)
- [Visual Studio](#visual-studio)
- [.NET CLI](#net-cli) 

Once the project is ready, you can begin [[writing your plugin | Writing-Your-First-Plugin]].

> [!TIP]
> See also: [why this SDK?](#sdk)

# Dedicated Server

You'll need to reference the server's assemblies for development.

Install the SCP: Secret Laboratory Dedicated server:

- via [SteamCMD](https://techwiki.scpslgame.com/books/server-guides/page/1-how-to-create-a-dedicated-server)
- or directly from Steam:<br>![Steam.png](Images/Project/Steam.png)

Navigate to the server's directory. You will need the path later.

If you've installed the server through Steam, right-click the tool, select `Manage`, then `Browse local files`

![Files.png](Images/Project/Browse.png)

Most projects need to reference the following assemblies from the `SCPSL_Data/Managed` directory:

- `Assembly-CSharp.dll`
- `Assembly-CSharp-firstpass.dll`
- `CommandSystem.Core.dll`
- `Mirror.dll`
- `UnityEngine.CoreModule.dll`

# JetBrains Rider

<details>
<summary>1. New Solution</summary>

Click the `New Solution` button on the welcome screen.

![Create Solution](Images/Project/Rider/Create-Solution.png)

</details>

<details>
<summary>2. Create a Class Library Project</summary>

Choose the `Class Library` project type, with `Target Framework` set to `net10.0` (`net8.0` or newer).

Give a name to your solution (and project), then click `Create`

![Project Setup](Images/Project/Rider/Project-Setup.png)

</details>

<details>
<summary>3. Edit the csproj</summary>

We'll have to configure some project settings.

Right-click the csproj (green), go to `Edit` -> `Edit LabApiPlugin.csproj` (you'll see your project's name)

![Edit Project](Images/Project/Rider/Edit-Project.png)

</details>

<details>
<summary>4. Change Target Framework to net48</summary>

Set the `TargetFramework` property to `net48` (no period there).

Add a `LangVersion` property with value `latest` (or a specific one like `14`).

![Properties](Images/Project/Rider/Properties-Diff.png)

See also: [why these properties?](#project-properties)

</details>

<details>
<summary>5. Open the NuGet Tool</summary>

Right-click the project, then click `Manage NuGet Packages`

![Open NuGet Tool](Images/Project/Rider/Open-NuGet.png)

</details>

<details>
<summary>6. Add LabAPI</summary>

Install the `Northwood.LabAPI` NuGet package.

![Add LabAPI](Images/Project/Rider/Add-LabAPI.png)

</details>

<details>
<summary>7. Add SCP:SL References</summary>

To interact with the game, you'll need to reference the game's assemblies.

Open the project dropdown (green), right-click `Dependencies`, then click `Reference...`, then `Add From...`, and select the assemblies.

![Add Reference](Images/Project/Rider/Add-Reference.png)

![Add From](Images/Project/Rider/Add-From.png)

</details>

<details>
<summary>8. Select Assemblies</summary>

**See the [dedicated server](#dedicated-server) section to locate assemblies.**

Select the references you need, and click OK. If you're missing something, Rider will let you know.

![Select References](Images/Project/Rider/Select-References.png)

**See the 5th step of [this section](#net-cli) to clean up your csproj a bit** (e.g. for collaboration).

</details>

<details>
<summary>9. Write Your Plugin</summary>

**Check out [[this article | Writing-Your-First-Plugin]] on writing your first plugin.**

</details>

# Visual Studio

<details>
<summary>1. Create a Project</summary>

Click `Create a new project` on the home screen.

![Create](Images/Project/VS/Create.png)

</details>

<details>
<summary>2. Class Library Template</summary>

Choose the `Class Library` template (.NET), then click `Next`

![Class Library](Images/Project/VS/Class-Library.png)

</details>

<details>
<summary>3. Name the Project</summary>

Give a name to your project, and select where to save it.

![Name](Images/Project/VS/Name.png)

</details>

<details>
<summary>4. Select Framework</summary>

For now, choose the `.NET 10.0` (`.NET 8.0` or later) option. Click `Create`

![Framework](Images/Project/VS/Frameowrk.png)

</details>

<details>
<summary>5. Edit the csproj</summary>

Double-click the csproj (green) to edit it.

![Edit Project](Images/Project/VS/Edit-Project.png)

</details>

<details>
<summary>6. Change Target Framework to net48</summary>

Set the `TargetFramework` property to `net48` (no period there).

Add a `LangVersion` property with value `latest` (or a specific one like `14`).

![Properties](Images/Project/VS/Properties.png)

See also: [why these properties?](#project-properties)

</details>

<details>
<summary>7. Open the NuGet Tool</summary>

Right-click the project (green), then click `Manage NuGet Packages...`

![Open NuGet](Images/Project/VS/Open-NuGet.png)

</details>

<details>
<summary>8. Search for Northwood.LabAPI</summary>

Navigate to the `Browse` tab.

Type `Northwood.LabAPI` into the search bar.

Select the package, click `Install`, then `Apply`

![Search NuGet](Images/Project/VS/Search-NuGet.png)

![Install NuGet](Images/Project/VS/Install-NuGet.png)

</details>

<details>
<summary>9. Add SCP:SL References</summary>

Right-click the project (green), then click `Add Assembly Reference...`

![Add Reference](Images/Project/VS/Add-Reference.png)

</details>

<details>
<summary>10. Select Assemblies</summary>

**See the [dedicated server](#dedicated-server) section to locate assemblies.**

Select the references you need, click `Add`, then OK.

![Select References](Images/Project/VS/Select-References.png)

![Pick-References.png](Images/Project/VS/Pick-References.png)

**See the 5th step of [this section](#net-cli) to clean up your csproj a bit** (e.g. for collaboration).

</details>

<details>
<summary>11. Write Your Plugin</summary>

**Check out [[this article | Writing-Your-First-Plugin]] on writing your first plugin.**

</details>

# .NET CLI

<details>
<summary>0. Create a Solution</summary>

**This step is optional.**

Create a new solution.

```shell
mkdir $PluginName # replace with your plugin's name
cd $PluginName
dotnet new sln
```

</details>

<details>
<summary>1. Create a Project</summary>

Create a project with the `classlib` template.
If you've created a solution, add the project to it.
cd into the plugin's directory.

```shell
dotnet new classlib -o $PluginName # replace with your plugin's name
dotnet sln add $PluginName # if you've created a solution file
cd $PluginName
```

</details>

<details>
<summary>2. Add LabAPI</summary>

Install the `Northwood.LabAPI` package from NuGet.

.NET SDK 10 or later:

```shell
dotnet package add Northwood.LabAPI
```

.NET SDK 9 or earlier:

```shell
dotnet add package Northwood.LabAPI
```

</details>

<details>
<summary>3. Edit the csproj</summary>

Open the csproj in a text editor.

```shell
nvim $PluginName.csproj
```

</details>

<details>
<summary>4. Change Target Framework to net48</summary>

Set the `TargetFramework` property to `net48` (no period there).

Add a `LangVersion` property with value `latest` (or a specific one, e.g. `14`).

![Properties](Images/Project/Rider/Properties-Diff.png)

See also: [why these properties?](#project-properties)

</details>

<details>
<summary>5. Add References</summary>

**See the [dedicated server](#dedicated-server) section to locate assemblies.**

Create an `<ItemGroup>` and add `<Reference>` items to it.

You can copy-paste the following:

```xml
<ItemGroup>
    <Reference Include="Assembly-CSharp" HintPath="$(SL_REFERENCES)/Assembly-CSharp.dll" />
</ItemGroup>
```

Here, we used an environment variable to point to the server's `SCPSL_Data/Managed` directory.
This makes the project file a bit cleaner, and helps collaboration if you're working with others.

![References-Diff.png](Images/Project/Rider/References-Diff.png)

</details>

<details>
<summary>6. Write Your Plugin</summary>

**Check out [[this article | Writing-Your-First-Plugin]] on writing your first plugin.**

</details>

# FAQ

## Project Properties

Currently, the Unity version (that SCP:SL uses) supports .NET Framework 4.8 (with a bunch of quirks).

Most new language features (e.g. file-scoped namespaces, extension members) can be used since many of them are just syntactic sugar.

## SDK

Building for .NET Framework 4.8 is supported by the .NET SDK 8 and above, even on Linux.

Unity (currently) uses Mono, which is an open-source implementation of .NET Framework.
.NET Framework is not cross-platform, and is only available on Windows.
.NET 8 and newer SDKs include build (but not runtime) support for .NET Framework.

> [!NOTE]
> Arch Linux distributions (and derivatives) may require extra setup.
> Try [dotnet-install-scripts](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-install-script) if the installation doesn't work.

## To NuGet or Not To NuGet?

The `LabApi.dll` file can be found in the server's assemblies.
However, we encourage you to use the version from NuGet as it includes XML documentation.
Use your IDE to show details about LabAPI classes, properties etc.