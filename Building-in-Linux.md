Requirements:
1. Visual Studio Code: https://code.visualstudio.com/download
2. DotNetCore: https://dotnet.microsoft.com/download/linux-package-manager/ubuntu18-04/sdk-2.1.603
3. The latest version of mono-devel: https://www.mono-project.com/download/stable/#download-lin
4. C# Extension for Visual Studio Code: You may install this within Visual Studio Code by pressing Ctrl+Shift+X and searching C# to download and install the extension.

When running the project, you will run into this error:  
```OmniSharp.MSBuild.ProjectLoader```  
```The reference assemblies for framework ".NETFramework,Version=v3.5,Profile=Unity Full v3.5" were not found. To resolve this, install the SDK or Targeting Pack for this framework version or retarget your application to a version of the framework for which you have the SDK or Targeting Pack installed. Note that assemblies will be resolved from the Global Assembly Cache (GAC) and will be used in place of reference assemblies. Therefore your assembly may not be correctly targeted for the framework you intend.```

The only known way around this error is by typing `export FrameworkPathOverride=/usr/lib/mono/4.0-api` (2.0-api also works, since 3.5 is a mix of 2.0 with 4.0 features) in the Terminal of Visual Studio Code every time the program is run. This only needs to be run once if VSC was opened. It does not need to be run before every build.

[CSProj]  
CSproj files are very specific, requiring hardcoded locations for certain files that could possibly be located in other places for different systems. Using user profiles and conditions, we can get around this by letting users define their own paths in a separate file not synced with the repository.
* In the same directory as the TwitchPlaysAssembly.csproj file, create a new file named TwitchPlaysAssembly.csproj.user
* Look for your steam directory and where Keep Talking and Nobody Explodes is located. Typically, this would be in ~/.local/share/Steam or in ~/.Steam

Here is an example of how the final file should look like:
  
<?xml version="1.0" encoding="utf-8"?>

<Project ToolsVersion="15.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">

  <PropertyGroup>

    <GameFolder>~\.steam\steamapps\common\Keep Talking and Nobody Explodes</GameFolder>

    <Copy>cp</Copy>

  </PropertyGroup>

</Project>

If you get errors with using ~, try using /home/[username] instead.

For Unity building, you can find a Linux-compatible version of Unity here: https://download.unity3d.com/download_unity/9cba1c3a94f1/LinuxEditorInstaller/Unity.tar.xz (Version 2017.4.25f1)
If anyone can find 2017.4.22f2 on Linux, please let me know, as the Unity Hub only always links the latest version, rather than letting you choose any version.
You can also download the Unity Hub here, for Linux: https://forum.unity.com/forums/unity-hub.142/
More details on building the Unity side of TP will be available in the future.