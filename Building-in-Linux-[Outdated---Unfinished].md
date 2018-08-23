**Due to something recently updating - likely Visual Studio Code itself - this method of building Twitch Plays no longer works. I'll leave these instructions in case they still work for someone or as a backbone to getting this to work properly, but until another workaround is found or TP is set to build on DotNetCore rather than Unity Full v3.5, TP and other additional assemblies will not be buildable in Linux.**

Requirements:
1. Visual Studio Code: https://code.visualstudio.com/download
2. DotNetCore: https://www.microsoft.com/net/learn/get-started/linux/rhel
3. The latest version of mono-devel: https://www.mono-project.com/download/stable/#download-lin
4. C# Extension for Visual Studio Code: You may install this within Visual Studio Code by pressing Ctrl+Shift+X and searching C# to download and install the extension.

When running the project, you will run into this error:  
```OmniSharp.MSBuild.ProjectLoader```  
```The reference assemblies for framework ".NETFramework,Version=v3.5,Profile=Unity Full v3.5" were not found. To resolve this, install the SDK or Targeting Pack for this framework version or retarget your application to a version of the framework for which you have the SDK or Targeting Pack installed. Note that assemblies will be resolved from the Global Assembly Cache (GAC) and will be used in place of reference assemblies. Therefore your assembly may not be correctly targeted for the framework you intend.```

The only known way around this error is by typing `export FrameworkPathOverride=/usr/lib/mono/2.0` in the Terminal of Visual Studio Code every time the program is run. This only needs to be run once if VSC was opened. It does not need to be run before every build.

[Temp: CSProj]  
CSproj files are very specific, requiring hardcoded locations for certain files that could possibly be located in other places for different systems. There are plans to make these dynamic- possibly using self created symlinks/environment variables, but until then, these locations will need to be changed manually. To find these files needed for building, locate your Steam directory, then go to steamapps\common\Keep Talking and Nobody Explodes\ktane_Data\Managed\  
The files you will need:  
* Assembly-CSharp.dll
* UnityEngine.dll
* UnityEngine.UI.dll

Change the files in TwitchPlaysAssembly.csproj for those three files, as well as at the bottom of the file, decide if you want to copy the build or not to the Twitch Plays folder. If so, swap copy with cp and change that directory accordingly.  


For Unity building, you can find a Linux-compatible version of Unity here: http://beta.unity3d.com/download/f4fc8fd4067d/public_download.html  
More details on building the Unity side of TP will be available in the future.