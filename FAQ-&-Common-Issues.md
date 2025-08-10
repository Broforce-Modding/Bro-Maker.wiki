## General

### How do I save settings between game sessions?
BroMaker provides the `[SaveableSetting]` attribute which you can set on any serializable static variable in a class that inherits from CustomHero. Variables with this attribute will automatically be loaded when the mod starts up, and automatically saved when you press "Save" in the Unity Mod Manager window or when the game shutdowns. If you force close the game the settings may not be saved however.

If you want to display these options and allow users to change them, you can use the [[UIOptions() method|Glossary-of-Important-Methods#public-override-void-uioptions]]

**Example:**
```csharp
[SaveableSetting]
public static bool doubleTapSwitch = true;
```

<br>

### How do I get Visual Studio IntelliSense to show the description of members?
Visual Studio has the ability to show descriptions of methods when you're hovering over them or typing them out and looking at them in autocomplete:

![image](https://github.com/user-attachments/assets/52be1ba2-3ed1-47b3-8184-99e6eb18e0db)

In order for these to show up, you'll need to make sure that you have the .xml files for whichever assembly contains the given member. So for methods provided by BroMaker, you'll need the BroMakerLib.xml file, which you can find [here](https://github.com/Gorzontrok/Bro-Maker/blob/main/BroMakerLib.UnityMod/_Mod/BroMakerLib.xml).

You'll want to download that file and place it next to your BroMakerLib.dll. You need to make sure that it's the same .dll that you [[added to your solution's references|Manual Setup#adding-required-references]] though, as you may have some of these .dlls in multiple locations.

I'd recommend making sure you have all of the following .xml files [from here](https://github.com/alexneargarder/BroforceMods/tree/master/libs), as well as [BroMakerLib.xml](https://github.com/Gorzontrok/Bro-Maker/blob/main/BroMakerLib.UnityMod/_Mod/BroMakerLib.xml), and [RocketLib.xml](https://github.com/Gorzontrok/Mods-Broforce/blob/main/RocketLib/src/RocketLibUMM/_Mod/RocketLib.xml)

<br>

### How do I check if my bro is attached to a helicopter?

You can check the `isOnHelicopter` variable to see if your bro is attached to a helicopter. It's a good idea to check this if you have some continuous visual / audio effect that you need to cancel when your bro gets on a helicopter.

**Example:**

```csharp
// Stop proton gun when getting on helicopter
if ( this.isOnHelicopter )
{
    this.StopProtonGun();
    this.protonAudio.enabled = false;
}
```

## Sprites

### How do I change my bro's avatar or special icons

### how do I have multiple variants of my bro?

## Audio

### How do I play an audio clip continuously?



## Projectiles