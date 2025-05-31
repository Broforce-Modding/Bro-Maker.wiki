There are a few different tools you can use to debug your bros.

## BroMaker Log
You can write to the BroMaker log like so:
```csharp
BroMakerLib.Loggers.BMLogger.Log( "Hello World!" );
```
You can shorten this by adding a using statement at the top of your class:
```csharp
using BroMakerLib.Loggers;
// Rest of your code
BMLogger.Log( "Hello World!" );
```

<br><br>

These messages will appear in the Unity Mod Manager log, which you view by opening the Unity Mod Manager window in game and going to the Logs tab.
You can also view the log by opening the Log.txt file, which gets written here:
```text
C:\Program Files (x86)\Steam\steamapps\common\Broforce\Broforce_beta_Data\Managed\UnityModManager\Log.txt
```
This file actively updates as the game is running, so if you open it in an editor that supports actively reloading the file, such as Visual Studio Code, you can watch the log from there.


## Runtime Unity Editor
This tool is incredibly powerful for understanding what's happening in the game without having to use tons of debug logging. You can [download it here](https://github.com/ManlyMarco/RuntimeUnityEditor/releases), you'll want the UMM version, and you can install it the [same way you install any other Broforce Mod.](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447)

Once you have it installed, you can open it in game by pressing F12 by default. I'd recommend changing this to F11, since F12 is the default screenshot button for Steam. You can change it via its options menu in the in-game Unity Mod Manager window.

When you open it, you should see something like this:
![](https://i.imgur.com/oh1Lkjw.png)

Most of these windows you can just close out of, but you'll definitely want to keep the object browser on the right open. With this tool, you can view all the GameObject in the scene, and their components. The way I usually use this tool, is by middle-clicking on an object in-game, like my bro for example:





 