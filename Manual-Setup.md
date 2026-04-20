This page walks through setting up a bro project by hand. If you'd rather skip the manual setup, [[Using the broforce-tools Script|Using-the-broforce‐tools-Script]] creates a working project and sets up the build system for you.

## Create a Visual Studio Project

In Visual Studio 2022, click Create a new project.
![tutorial1](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-create-new-project.png)

Choose the Class Library (.NET Framework) template. **Make sure you don't choose the Visual Basic class library which has the same name**
![tutorial2](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-class-library-template.png)

Name your bro whatever you want. Choose .NET Framework 3.5. If you don't see it listed, make sure you [download and install it.](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks)
![image](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-framework-version-bro.png)

# Adding Required References
Now you should have your project open in Visual Studio.

Next you'll need to add the required references needed to compile the bro.

Download the dlls in [this folder on my repo](https://github.com/alexneargarder/BroforceMods/tree/master/libs) and place them in your repo.

Next you'll need to right-click on References, Click Add Reference...

![image](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-add-reference.png)

Click Browse..., navigate to the `.dll`s you downloaded, and select the following files:

* `0Harmony.dll`
* `Assembly-CSharp.dll`
* `UnityEngine.dll`
* `UnityEngine.CoreModule.dll`
* `UnityEngine.IMGUIModule.dll`
* `UnityEngine.TextRenderingModule.dll`
* `UnityEngine.UI.dll`
* `UnityModManager.dll`
* `Newtonsoft.Json.dll`, which is required because your bro depends on BroMakerLib.

![image](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-select-lib-dlls.png)

The rest of the files in `libs/` (the extra `UnityEngine.*` modules, `Rewired_Core.dll`, `BitCode.dll`, `mcs.dll`) are for mods that need them. Most bros don't, so you can ignore them unless you find you need one.

Finally, you'll need to add `BroMakerLib.dll`, which is in the [[`Mods\BroMaker-BroMaker\BroMaker\` folder of your r2modman profile|Finding-the-Mods-Folder]].

## Setting up your Bro's Class

The minimum code you need to actually create a bro is simply this
```csharp
using BroMakerLib;
using BroMakerLib.CustomObjects.Bros;

namespace Bro_Template
{
    [HeroPreset( "Bro Template", HeroType.Rambro )]
    public class BroTemplate : CustomHero
    {
    }
}
```

The namespace, and class name can be set to whatever you'd like. `HeroPreset` can be set to anything as well, but you'll want to make sure it matches the `characterPreset` variable in your bro's JSON file, which is explained below. The `HeroType.Rambro` variable will control which bro BroMaker loads all the default values for your character from, but these values can all be changed, so it doesn't really matter what you pick. I use Rambro for almost all my bros.

You should add that code to your class and build the solution.

## Setting up your JSON Files

Next you'll want to create a folder in [[`BroMaker_Storage`|Finding-the-Mods-Folder]] for your bro, which can be named whatever you want, but it should probably match your bro's name.

Then you should [create a JSON file](https://github.com/Gorzontrok/Bro-Maker/wiki/Creating-a-Bro-Via-a-JSON-File) such as this:
```json
{
  "name": "Bro Template",
  "characterPreset": "Bro Template",
  "parameters": {
    "BetterAnimation": true,
    "Sprite": "sprite.png",
    "GunSprite": "gunSprite.png",
    "SpecialIcons": "special.png",
    "Avatar": "avatar.png"
  },
  "cutscene": {
    "heading": "Bro Template",
    "subtitle1": "Joins the Battle!",
    "headingScale": 0.14,
    "spriteRect":
    {
     "x": 0,
     "y": 256,
     "width": 256,
     "height": 256
    },
    "spritePath": "cutscene.png",
    "anim": "Intro_Bro_Rambro",
    "playCutsceneOnFirstSpawn": true
  },
  "beforeAwake": {
    "speed": 130,
    "fireRate": 0.1,
    "canChimneyFlip": true,
    "originalSpecialAmmo": 1
  },
  "afterAwake": {},
  "beforeStart": {},
  "afterStart": {}
}
```
This JSON file can also be named anything, but it needs to have the .json extension, and you need to update the `CustomBros` variable in your mod file to point to it, which is explained below.

Note that you'll need all the .png files that are specified above. If you haven't drawn these yet, then you could use [these placeholders](https://github.com/alexneargarder/Broforce-Templates/tree/master/Scripts/Bro%20Template), or you can just delete the lines that are setting them.

You also need a [mod file](https://github.com/Gorzontrok/Bro-Maker/wiki/Creating-a-Mod-File) to load your assembly, which should look like this:
```json
{
  "Version": "1.0.0",
  "BroMakerVersion": "2.6.0",
  "Name": "Bro Template",
  "Author": "yourname",
  "CustomBros":[
    "Bro Template.json"
  ],
  "Assemblies": [
    "Bro Template.dll"
  ]
}
```
Make sure this file has the .mod.json file extension.

<br>

After you've created these files, you can copy your bro's compiled `.dll`, which should be at `Your Repo\Your Bro's Name\Your Bro's Name\bin\Debug\Your Bro's Name.dll`, to the folder you created in `BroMaker_Storage`.

If you'd rather not copy the `.dll` by hand on every build, [[Using the broforce-tools Script|Using-the-broforce‐tools-Script]] covers the build system that automates this step.

Then you should be able to start up the game and see your bro in the BroMaker menu. If you start a level, you can then switch to your bro by clicking on them and pressing "Switch to Bro". 

With only this code, your bro will basically behave the same as Rambro.