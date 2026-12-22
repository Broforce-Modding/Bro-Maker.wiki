> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

# Create the File

Inside your [BroMaker_Storage](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder#whats-inside) folder, create a subfolder for your bro named after it, then create a file inside that subfolder with a `.json` extension. Insert the following text inside:
```json
{
  "name": "ExampleName",
  "characterPreset": "Rambro",
  "parameters": {},
  "cutscene": {},
  "special": {},
  "melee": {},
  "passives": [],
  "unlockConfig": {},
  "beforeAwake": {},
  "afterAwake": {},
  "beforeStart": {},
  "afterStart": {}
}
```

Any `.png` files referenced by this JSON (sprite, gun sprite, avatar, cutscene sprite, etc.) must be in the same folder as the JSON file.

# Loading the Bro

A bro JSON file isn't loaded on its own. BroMaker finds bros through a `.mod.json` file that lists them. See [[Creating a Mod File]] for how to set that up.

# Explanation of the Keys

Inside the JSON there are multiple keys and values. Each has its purpose.
* `"name"` is the name of the bro as it appears in BroMaker's menus
* `"characterPreset"` is the "base" of the character. It can be the name of a [[vanilla bro|Vanilla Bro Presets]] or a custom preset you've created via programming. For a custom preset, use the first argument of your bro class's `[HeroPreset(...)]` attribute, either by itself or as `<mod Name>:<preset>`. Both forms resolve [[the same way an ability's preset name does|Specials-&-Melees#presets-from-mods]]. If two or more other mods have a preset by that bare name, use one of their qualified names. The bro's Issues tab entry lists them.
* `"parameters"` have variables that can be set to control various aspects about the character's avatar, special icons, etc. To give your bro its own avatar, set `Avatar` in [[parameters|Parameters]].
* `"cutscene"` contains variables that control the cutscene that is played when you unlock the character. See [[Cutscenes]]
* `"special"`, `"melee"`, and `"passives"` give your bro a vanilla ability preset or [[one from another mod|Specials-&-Melees#presets-from-mods]]. Each one takes a `"preset"` name and any fields you want to override. The JSON format is on [[Specials & Melees]], and the presets you can pick from are on [[Special Presets]], [[Melee Presets]], and [[Passive Presets]]. These [[only work on a character preset that hosts abilities|Specials-&-Melees#character-preset]].
* `"unlockConfig"` controls how the bro is unlocked. By default bros are always available, but you can require rescuing bros or completing a custom level. See [[Unlock Configuration]]
* `"beforeAwake" "afterAwake" "beforeStart" "afterStart"` are called before or after the methods [Start](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Start.html) or [Awake](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Awake.html).  
Inside them, you put the variable name and the value you want to assign to it.

e.g.
```json
{
  "beforeAwake": {
    "speed": 200
  }
}
```

# Variables

To see what variables you can assign values to, you can take a look at [[this page|Variables]] which has most of the variables.  
To find more you can use [dnSpy](https://github.com/dnSpy/dnSpy) or [RuntimeUnityEditor](https://github.com/ManlyMarco/RuntimeUnityEditor)

## Handled Types

* `bool` : true or false
* `int` : a number (e.g. 123)
* `float` : a floating number (e.g. 12.345)
* `Enum Type` : a string or an int (e.g. from BloodColor | Red or 0)
* `SpriteSM` or `Material` or `Texture` or `Texture2D` : value is string which is the name of the file with the extension. The image should be located in the same folder as the JSON file.
* `Grenade` or subclass of `Grenade` : value is string ; it's the [[name of the grenade.|Grenade-Names]]
* `Projectile` or subclass of `Projectile` : value is string ; it's the [[name of the projectile.|Projectile-Names]]
* `Vector2`, `Vector3` or `Color` : value is an array of numbers or an object naming components. `Vector2` takes `[x, y]`, `Vector3` takes `[x, y, z]` and `Color` takes `[r, g, b]` or `[r, g, b, a]`, with alpha 1 when it's left out. An object uses lowercase `x`/`y`/`z` for vectors or `r`/`g`/`b`/`a` for colors, and can name only some of them. The components you leave out keep the field's current value, so `{ "y": -200 }` changes only `y`. A wrong number of values, a value that isn't a number or an unknown name logs a warning and leaves the field unchanged.

## Example
```json
{
  "parameters": {
    "Sprite": "Bronobi_anim.png", // Main character sprite
    "GunSprite": "Bronobi_gun.png" // Gun sprite
  },
  "beforeAwake": {
    "speed": 150, // float
    "originalSpecialAmmo": 2, // int
    "canChimneyFlip": true, // bool
    "projectile": "Sniper", // Projectile
    "specialGrenade": "HolyWater" // Grenade
  }
}
```

# Change a Value of a Variable Class

Let's say you want to change the damage of a projectile, how do you do it ?  
To navigate through variables, you need to place a `.` between the variable  
e.g.
```json
{
  "afterAwake": {
    "projectile.damage": 50
  }
}
```