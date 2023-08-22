# Create the file

You have 2 possibilities to create the file
1. Create a file inside `Broforce\Mods\Bromaker\Storage\Bros` then change the extension to `.json`. Insert The following text inside
```json
{
  "name": "ExampleName",
  "characterPreset": "CustomHero",
  "parameters": {},
  "beforeAwake": {},
  "afterAwake": {},
  "beforeStart": {},
  "afterStart": {}
}
```
2. Launch the game, inside on BroMaker GUI go to `Create New Object` tab, give a name to the file then click Create.

# Little explication of the keys

inside the JSON you can find multiple keys, each key has a purpose.
* `"name"` is the name of the bro
* `"characterPreset"` is the "base" of the character. It can be a name of a vanilla bro or a custom preset such as "CustomHero" or "SwordHero"
* `"parameters"` can have some keys that BroMaker will load to make some parts easier. See [Parameters](https://github.com/Gorzon38/Bro-Maker/wiki/Parameters)

Then you have before and after Awake/Start. They are called before or after, depending on what's in the name, the method [Start](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html) or [Awake](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html).  
Inside them, you put the variable name and the value you desired to assign to it.  
e.g.
```json
{
  [...]
  "beforeAwake": {
    "speed": 200
  },
  [...]
}
```

# Variables

To see what variable you can assign value, you can take a look at [this page](https://github.com/Gorzon38/Bro-Maker/wiki/Variables) which have most of the variable.  
To find more you can use [DnSpy](https://github.com/dnSpy/dnSpy) or [RuntimeUnityEditor](https://github.com/ManlyMarco/RuntimeUnityEditor)

## Handled types

* `bool` : true or false
* `int` : a number (e.g. 123)
* `float` : a floating number (e.g. 12.345)
* `Enum Type` : a string or an int (e.g. from BloodColor | Red or 0)
* `SpriteSM` or `Material` or `Texture` or `Texture2D` : value is string which is the name of the file with the extension. The image should be located in the same folder as the JSON file.
* `Grenade` or subclass of `Grenade` : value is string ; it's the name of the grenade. [Names](https://github.com/Gorzon38/Bro-Maker/wiki/Variables#grenade-names)
* `Projectile` or subclass of `Projectile` : value is string ; it's the name of the projectile. [Names](https://github.com/Gorzon38/Bro-Maker/wiki/Variables#projectiles-names)

## Example
```json
{
  [...]
  "beforeAwake": {
    "speed": 150, // float
    "originalSpecialAmmo": 2, // int
    "canChimneyFlip": true, // bool
    "projectile": "Sniper", // Projectile
    "specialGrenade": "HolyWater" // Grenade
  },
  [...]
  "afterStart": {
    "sprite": "Bronobi_anim.png" // Texture
  }
}
```

# Change a value of a variable class

Let's say you want to change the damage of a projectile, how do you do it ?  
To navigate through variables, you need to place a `.` between the variable  
e.g.
```json
{
  [...]
  "afterAwake": {
    "projectile.damage": 50
  },
  [...]
}
```
So if you want to change the avatar sprite
```json
{
  [...]
  "afterStart": {
    "player.hud.avatar": "MyCoolAvatar.png"
  }
}
```