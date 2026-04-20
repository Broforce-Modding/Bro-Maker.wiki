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

<br>
These messages will appear in the Unity Mod Manager log, which you view by opening the Unity Mod Manager window in game and going to the Logs tab.
You can also view the log by opening `Core\Log.txt` inside [[your r2modman profile's UMM folder|Finding-the-Mods-Folder]].

This file actively updates as the game is running, so if you open it in an editor that supports actively reloading the file, such as Visual Studio Code, you can watch the log from there.


## Runtime Unity Editor
This tool is incredibly powerful for understanding what's happening in the game without having to use tons of debug logging. You can [download it here](https://github.com/ManlyMarco/RuntimeUnityEditor/releases), you'll want the UMM version, and you can install it the [same way you install any other Broforce Mod.](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447)

Once you have it installed, you can open it in game by pressing F12 by default. I'd recommend changing this to F11, since F12 is the default screenshot button for Steam. You can change it via its options menu in the in-game Unity Mod Manager window.

When you open it, you should see something like this:
![image](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/rue-initial-window.png)

Most of these windows you can just close out of, but you'll definitely want to keep the object browser on the right open. 

### Object Browser

With the object browser, you can view all the GameObject in the scene, and their components. The way I usually use this tool, is by middle-clicking on an object in-game, like my bro for example, which will show this (if you don't see this, you might need to middle-click multiple times to cycle through the objects your mouse cursor is over):

![image](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/rue-object-browser.png)

The items in this list (Transform, MeshFilter, MeshRenderer, SpriteSM, Rambro, etc) are all the components that are attached to your bro's GameObject. The main one relevant to us is Rambro, which is the main component that controls all the logic for your bro. For custom bros, this will be whatever you named your bro's class.

### Inspector

If we click on this Rambro component, we can pull up the component in the inspector:
![image](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/rue-component-inspector.png)
From here you can look through all the variables / functions your bro has, and actively change them or call them.

So let's say I want to try adjusting my bro's fire rate, but I don't want to have to close and reopen the game every time I make a change. I can simply filter for it at the top, or scroll through until I find it, and then set my own value:
![image](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/rue-inspector-filter.png)

### Time Control

The other way I frequently use this tool is for controlling the game speed. You can do this via the controls on the bottom bar:
![image](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/rue-time-controls.png)

The > and || buttons are for resuming and pausing the game. The 1.00, controls the game speed, so if you have it set to 0.5, the game will run at half speed, or if it's set to 2.00, it will run at double speed.

These options are useful for debugging quick moving objects, such as any of the projectiles in the game, or for slowing down the playback of an animation to get a better idea of how it looks and make sure all the frames are playing.

The pause function is also very useful for when you want to examine an object in the inspector or change its values. You can pause the game, middle-click on a projectile, and set whatever values you want to test, before resuming and seeing how they affect it.


## RocketLib Draw Utilities

RocketLib provides a `DrawDebug` class that lets you draw debug lines and shapes in the game world. This can be useful for visualizing hitboxes, ranges, or positions while you're testing your bro.

To use it, you'll need to add a reference to `RocketLib.dll` in your project if you don't already have one. You can do this the same way you [[added your other references|Manual Setup#adding-required-references]].

Then add the using statement at the top of your file:
```csharp
using RocketLib.Utils;
```

<br>

**DrawLine** - Draws a line from one point to another:
```csharp
// 0.3f = line width
DrawDebug.DrawLine( "myLine", startPosition, endPosition, Color.red, 0.3f );
```

**DrawRectangle** - Draws a rectangle outline using two opposite corners:
```csharp
// 0.3f = line width
DrawDebug.DrawRectangle( "myRect", corner1, corner2, Color.green, 0.3f );
```

**DrawCrosshair** - Draws a crosshair at a position:
```csharp
// 10f = crosshair length, 0.3f = line width
DrawDebug.DrawCrosshair( "myCrosshair", center, 10f, Color.yellow, 0.3f );
```

The first parameter is an ID string. If you use the same ID, it will update the existing line/shape rather than creating a new one. This makes it easy to have a constantly updating visualization by calling these methods every frame with the same ID.


## UIOptions for Runtime Debugging

The [[UIOptions()|Glossary-of-Important-Methods#public-override-void-uioptions]] method can be a useful debugging tool. Since the options you create are displayed in the BroMaker menu while the game is running, you can use them to add toggles and settings that help you test your bro without having to recompile.

For example, you could add a slider to adjust a value like damage, speed, or position in real-time, or a toggle for enabling / disabling whatever. Combined with the [[[SaveableSetting]|FAQ-&-Common-Issues#how-do-i-save-settings-between-game-sessions]] attribute, you can have these settings persist between restarts.

**Example:**
```csharp
// From Drunken Broster
public override void UIOptions()
{
    GUILayout.Space( 5 );

    bool previousEnableState = enableCameraTilt;
    enableCameraTilt = GUILayout.Toggle( enableCameraTilt, "Enable Camera Tilt" );

    GUILayout.Space( 5 );

    bool previousLowIntensityState = lowIntensityMode;
    if ( enableCameraTilt )
    {
        lowIntensityMode = GUILayout.Toggle( lowIntensityMode, "Low Intensity Mode" );
    }

    if ( previousEnableState != enableCameraTilt || previousLowIntensityState != lowIntensityMode )
    {
        DrunkenCameraManager.OnSettingsChanged();
    }
}
```

You can see [this page](https://github.com/newman55/unity-mod-manager/wiki/How-to-render-mod-options) for information on the different GUI methods you have available, and see the [[Glossary|Glossary-of-Important-Methods#public-override-void-uioptions]] for more details on UIOptions().

 