Requirements:
1. Visual Studio Code: https://code.visualstudio.com/download
2. DotNetCore: https://dotnet.microsoft.com/download/linux-package-manager/ubuntu18-04/sdk-2.1.701
3. The latest version of mono-devel: https://www.mono-project.com/download/stable/#download-lin
4. C# Extension for Visual Studio Code: You may install this within Visual Studio Code by pressing Ctrl+Shift+X and searching C# to download and install the extension.

Make sure to update to the latest mono-devel before trying to open the project, even though DotNetCore has a lot of features, we'll be relying heavily on mono (an open source reimplementation of the DotNetFramework) to actually build the project.

[CSProj]  
CSproj files are very specific, requiring hardcoded locations for certain files that could possibly be located in other places for different systems. Using user profiles and conditions, we can get around this by letting users define their own paths in a separate file not synced with the repository.
* In the same directory as the TwitchPlaysAssembly.csproj file, create a new file named TwitchPlaysAssembly.csproj.user
* Look for your steam directory and where Keep Talking and Nobody Explodes is located. Typically, this would be in ~/.local/share/Steam or in ~/.Steam

Here is an example of how the final file should look like:
  
`<?xml version="1.0" encoding="utf-8"?>`

`<Project ToolsVersion="15.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">`

  `<PropertyGroup>`

    <GameFolder>~\.steam\steamapps\common\Keep Talking and Nobody Explodes</GameFolder>

    <Copy>cp</Copy>

  `</PropertyGroup>`

`</Project>`

If you get errors with using ~, try using /home/[username] instead.

[API]
Mono comes equipped with version 2.0 and 4.0, but the version of .NET we use with KTaNE is .NET 3.5, which doesn't appear to load properly when trying to load the framework through DotNetCore. We'll be making some links to files stored in the 2.0 (or 2.0-api) folder so that we can call an override for version 3.5 using 2.0 files.

By using sudo ln -s or similar in other linux distributions, you can create symbolic links to mscorlib.dll, System.Core.dll, System.dll, and System.Xml.dll from the 2.0 folder into the 3.5 folder. Once these files are present, we should be able to override the framework and get TP to build.

When building the project, you will run into this error:  
```OmniSharp.MSBuild.ProjectLoader```  
```The reference assemblies for framework ".NETFramework,Version=v3.5,Profile=Unity Full v3.5" were not found. To resolve this, install the SDK or Targeting Pack for this framework version or retarget your application to a version of the framework for which you have the SDK or Targeting Pack installed. Note that assemblies will be resolved from the Global Assembly Cache (GAC) and will be used in place of reference assemblies. Therefore your assembly may not be correctly targeted for the framework you intend.```

The only known way around this error is by typing `export FrameworkPathOverride=/usr/lib/mono/2.0-api` in the Terminal of Visual Studio Code every time the program is run. This only needs to be run once if VSC was opened. It does not need to be run before every build. We aren't able to use the 4.0-api due to the fact TP is built on 3.5, and some features of 4.0 work differently than the ones in 3.5.

For Unity building, you can find a Linux-compatible version of Unity here: https://download.unity3d.com/download_unity/eb4bc6fa7f1d/LinuxEditorInstaller/Unity.tar.xz (Version 2017.4.22)
You can also download the Unity Hub here, for Linux: https://forum.unity.com/forums/unity-hub.142/
More details on building the Unity side of TP will be available in the future.