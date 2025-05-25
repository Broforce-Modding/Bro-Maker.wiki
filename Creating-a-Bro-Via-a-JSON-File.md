# Create the File

There are 2 ways to create the file
1. Create a file inside `Broforce\BroMaker_Storage\nameofyourbro` then change the extension to `.json`. Insert The following text inside
```json
{
  "name": "ExampleName",
  "characterPreset": "CustomHero",
  "parameters": {},
  "cutscene": {},
  "abilities": {},
  "beforeAwake": {},
  "afterAwake": {},
  "beforeStart": {},
  "afterStart": {}
}
```
2. Launch the game, inside of the BroMaker GUI, go to `Create New Object` tab, give a name to the file then click Create.

# Explanation of the Keys

Inside the JSON there are multiple keys and values. Each has its purpose.
* `"name"` is the name of the bro as it appears in BroMaker's menus
* `"characterPreset"` is the "base" of the character. It can be the name of a [vanilla bro](https://github.com/Gorzontrok/Bro-Maker/wiki/Vanilla-Bro-Presets) or a custom preset that you've created via programming.
* `"parameters"` have variables that can be set to control various aspects about the character's avatar, special icons, etc. See [Parameters](https://github.com/Gorzontrok/Bro-Maker/wiki/Parameters)
* `"cutscene"` contains variables that control the cutscene that is played when you unlock the character. See [Cutscenes](https://github.com/Gorzontrok/Bro-Maker/wiki/Cutscenes)
* `"abilities"`: contains abilities to call at a certain moment.
Example:
```json
{
  [...]
  "abilities": {
    "GrenadeThrow": ["UseSpecial"]
  },
  [...]
}
```
The grenade throw ability is going to be called when the player presses the special key/button.

* `"beforeAwake" "afterAwake" "beforeStart" "afterStart"` are called before or after the methods [Start](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html) or [Awake](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html).  
Inside them, you put the variable name and the value you want to assign to it.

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

To see what variables you can assign values to, you can take a look at [this page](https://github.com/Gorzon38/Bro-Maker/wiki/Variables) which has most of the variables.  
To find more you can use [DnSpy](https://github.com/dnSpy/dnSpy) or [RuntimeUnityEditor](https://github.com/ManlyMarco/RuntimeUnityEditor)

## Handled Types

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

# Change a Value of a Variable Class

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