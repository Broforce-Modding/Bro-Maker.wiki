# Create the file

You have 2 possibilities to create the file
1. Create a file and change the extension to `.json`. Insert The following text inside
```json
{
  "name": "ExampleName",
  "cutscenePath": null,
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
* `"cutscenePath"` is unused at the moment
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
* `Grenade` : value is string ; it's the name of the grenade names below
```
Grenade
Default
Martini
TearGas
FlameWave
AirStrike
FlashBang
Hologram
Cluster
Sticky
GrenadeTollBroad
SummonTank
Molotove
HolyWater
Freeze
MechDrop
AlienPheromones
EvilSmall
EvilBig
EvilBigShortLife
```
* `Grenade` : value is string ; it's the name of the grenade names below

The material are the sprite of the bro, its avatar and the ammo material.

Override the method bm_SetupBro.

Before calling the base method of bm_SetupBro, assign the material of the character, gun, avatar and ammo.

```csharp
public override void bm_SetupBro(Player player)
{
      this.bm_DefaultMaterial = BroMaker.CreateMaterialFromFile("Path of the body file ");
      this.bm_DefaultGunMaterial = BroMaker.CreateMaterialFromFile("Path of the gun file ");

      this.bm_avatarMaterial = BroMaker.CreateMaterialFromFile("Path of the avatar file ");
      this.bm_ammoMaterial = BroMaker.CreateMaterialFromFile("Path of the ammo file ");

      base.bm_SetupBro(player);
}
```

You can also use a custom shader if you want for the material.

```csharp
BroMaker.CreateMaterialFromFile(Path of the file , shader)
```

If you want to use the material from an existing character, you can use the HeroController.GetHeroPrefab method to get it. (explain later)

If you don't have a material for something, leave the variable empty BroMaker will add a "Pink Rambro" material for the bro.

# Assign projectile and special grenade

Great, we did half of the job ! Now we need to give our new bro a projectile and a grenade and do some little fix.

Now, we override the method Awake. Before the call of the base method, we assign the number of ammo we have and the fire rate..

```csharp
protected override void Awake()
{
    originalSpecialAmmo = 3; // between 0 and 6
    fireRate = 0.10f; // interval time between shots
    base.Awake();
}
```

For the grenade and the projectile, we need to do this in the Start method. Override it, and add after or before the base method the grenade and the projectile.

```csharp
protected override void Start()
{
    base.Start();
    Rambro rambro = HeroController.GetHeroPrefab(HeroType.Rambro) as Rambro;
    BrodellWalker brodellWalker = HeroController.GetHeroPrefab(HeroType.BrodellWalker) as BrodellWalker;

    Projectile projectileRambro = Projectile.Instantiate(rambro.projectile, rambro.projectile.transform); // Don't forget to do this or you will get bugs

    projectile = projectileRambro;
    specialGrenade = brodellWalker.specialGrenade;
}
```

The HeroController.GetHeroPrefab method, like it said, get the hero/bro prefab. With this you can access everything from a specefic Bro.

# Give the bro to BroMaker 

We finish our Custom Bro !
But we need to tell BroMaker we have a custom bro. In the load method of Main class of your mod, add the following line

```csharp
new NewBroInfo(typeof(class of the bro), Name of the bro);
```
