> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

This page walks through setting up a bro project by hand. If you'd rather skip the manual setup, [Using the broforce-tools Script](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#custom-bro-projects) creates a working project and sets up the build system for you.

## Create a Visual Studio Project

In Visual Studio 2022, [create a new project](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce#creating-a-visual-studio-project).

Choose the Class Library (.NET Framework) template. **Make sure you don't choose the Visual Basic class library which has the same name**

# Adding Required References
Next you'll need to [add the required references](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce#adding-required-references) needed to compile the bro.

Finally, you'll need to add `BroMakerLib.dll`, which is in the [UMM\Mods\BroMaker-BroMaker\BroMakerLib\ folder of your r2modman profile](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder#whats-inside).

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

The namespace and class name can be set to whatever you'd like. The first argument to `HeroPreset` registers this class as a custom preset under that name. The name [[can't contain a colon|Creating-Custom-Abilities#writing-an-ability]]. Your bro's JSON file (shown below) [[names that preset|Creating-a-Bro-Via-a-JSON-File#explanation-of-the-keys]] in its `characterPreset` field, which is what links the two. The `HeroType.Rambro` argument picks the vanilla bro your bro [[starts from|Variables]]. I use Rambro for almost all my bros.

You can also leave out the `HeroType` and write `[HeroPreset( "Bro Template" )]`. In that case your bro starts from the vanilla bro of the nearest base class with a `[HeroPreset]`. That's Rambro if your class derives from `CustomHero` or `CustomAbilityHero`, and Blade if it derives from `SwordHero` or `SwordAbilityHero`. If it derives from a [[vanilla bro wrapper|Abilities-on-Programmed-Bros#vanilla-bro-wrappers]], it starts from the same bro as the wrapper, like Bro Lee for `BroLeeM`.

You should add that code to your class and build the solution.

## Setting up your JSON Files

Next you'll want to create a folder in the [UMM\BroMaker_Storage\ folder of your r2modman profile](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder#whats-inside) for your bro, which can be named whatever you want, but it should probably match your bro's name.

Then you should create a [[bro JSON file|Creating-a-Bro-Via-a-JSON-File]] such as this. See that page for a breakdown of each key.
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

Note that you'll need all the .png files that are specified above. If you haven't drawn these yet, then you could use [these placeholders](https://github.com/Broforce-Modding/Broforce-Templates/tree/master/Bro%20Template/Bro%20Template/_ModContent), or you can just delete the lines that are setting them.

You also need a [[mod file|Creating-a-Mod-File]] to load your assembly, which should look like this:
```json
{
  "Version": "1.0.0",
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

After you've created these files, you can copy your bro's compiled `.dll`, which should be at `Your Repo\Your Bro's Name\Your Bro's Name\bin\Debug\Your Bro's Name.dll`, to the folder you created in the `UMM\BroMaker_Storage\` folder of your r2modman profile.

If you'd rather not copy the `.dll` by hand on every build, a project that [`bt create`](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#custom-bro-projects) makes uses the [build system](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System), which installs the bro into `BroMaker_Storage` every time you build it.

Then you should be able to start up the game and see your bro in the BroMaker menu. If you start a level, you can then switch to your bro by clicking on them and pressing "Switch to Bro". 

With only this code, your bro will basically behave the same as Rambro.