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

These messages will appear in the [Unity Mod Manager log](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs#the-umm-log).


## Runtime Unity Editor
[Runtime Unity Editor](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs#runtime-unity-editor) is incredibly powerful for understanding what's happening in the game without having to use tons of debug logging.


## RocketLib Draw Utilities

RocketLib provides a [`DrawDebug`](https://github.com/alexneargarder/BroforceMods/wiki/RocketLib-Debug-Tools#drawing-lines-and-shapes) class that lets you draw debug lines and shapes in the game world.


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

 