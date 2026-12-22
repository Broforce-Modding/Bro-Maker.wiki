> This page describes BroMaker 2.7.0, which isn't released yet.

You can write your own specials, melees and passives in C#. They're compiled into your mod's DLL, and any bro whose JSON names one can use it, whether that bro is in your mod or in another mod, the same way bros use BroMaker's [[Special Presets]], [[Melee Presets]] and [[Passive Presets]]. An ability only works on a bro whose character preset [[hosts abilities|Specials-&-Melees#character-preset]].

To build them you need a [development environment](https://github.com/alexneargarder/BroforceMods/wiki/Setting-Up-a-Development-Environment) set up.

## Starting from the template

Running `bt create -t ability -n "<Name>" -a "<Author>"` creates a project from the `Ability Template` in [Broforce-Templates](https://github.com/Broforce-Modding/Broforce-Templates). The project has an example special, which is shown under [[Specials|Creating-Custom-Abilities#specials]] further down this page. It also has a mod file that lists the DLL and no bros, and a `shockwave.wav` file that the special loads.

The example special's preset name is the `<Name>` you gave, and the mod file's `Name` is that same `<Name>`. So if you name the project `Shockwave`, the qualified name a bro uses for it is `Shockwave:Shockwave`.

`make build` builds the project and installs it into your profile's `UMM/BroMaker_Storage/<Name>/` folder, the same as for a bro. The project builds against BroMakerLib 2.7.0 or later. There are [other bt commands](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script) too, including the ones for packaging the mod.

If you're not using bt, set up a class library the same way as for a bro in [[Manual Setup|Manual-Setup]], with the same references but without the bro's class and JSON.

## Writing an ability

Each ability is one class derived from `SpecialAbility`, `MeleeAbility` or `PassiveAbility`, which are in the `BroMakerLib.Abilities` namespace. You register it by putting `[SpecialPreset("<name>")]`, `[MeleePreset("<name>")]` or `[PassivePreset("<name>")]` on the class. Those attributes are in `BroMakerLib.Attributes`. A bro uses the ability by putting that name in its `preset`.

A preset name can't contain a colon. If it does, BroMaker ignores the class and logs a [[Warning|Debugging]]. If two classes of the same kind in your mod have the same name, the first one is registered and the second is ignored with a Warning. Your names can be the same as BroMaker's preset names or other mods' preset names. How a bro tells them apart is under [[Using your abilities from a bro|Creating-Custom-Abilities#using-your-abilities-from-a-bro]].

BroMaker calls these methods on each ability:
- `Initialize(BroBase owner)` runs once, when the ability is attached to a bro. For an ability from the bro's JSON that's when the bro spawns, after the JSON values are set on the ability. If you override it, call `base.Initialize(owner)` first.
- `Update()` runs every frame, after the bro's own update.
- `Cleanup()` runs when the ability is taken off the bro, whether it's replaced, removed, or rejected after `Initialize`.

In your class, `owner` is the bro as a `BroBase`, and `hero` is the bro as the ability system's `IAbilityOwner`, which has state such as `UsingSpecial`, `DoingMelee` and `MeleeHasHit`. You can also use `X`, `Y`, `Direction` (1 when the bro is facing right, -1 when it's facing left), `PlayerNum` and `ModPath`. `ModPath` is covered under [[Loading your own files|Creating-Custom-Abilities#loading-your-own-files]].

Any ability can override `AbilityBase`'s `Handle` methods. There's one for each bro method in the table under [[Overrides and base calls|Abilities-on-Programmed-Bros#overrides-and-base-calls]]. They're named `Handle` or `HandleAfter` plus the method's name, like `HandleJump`, `HandleDamage` and `HandleAfterLand`. The only exception is `AnimateActualNewRunningFrames`, whose hook is `HandleAfterAnimateNewRunningFrames`. Most hooks that return a `bool` run before the bro's method. If the hook returns `true` the method runs, and if it returns `false` the method is skipped. The `HandleAfter` hooks and `HandleLateUpdate` run after the method.

To change the bro's speed you can call `ChangeOwnerSpeed(multiplier)`, which multiplies its `speed`, and `RestoreOwnerSpeed()` removes your multiplier. If several abilities change the speed their multipliers combine, and when an ability is taken off the bro its multiplier is removed too.

For specials and melees, the sound arrays are taken from a vanilla bro when the bro's JSON doesn't set them. That vanilla bro is Rambro unless you override `SourceBroType`, which is a `HeroType`. For specials, the bro named in `SourceBroType` also decides whether your bro can turn around while the special is running.

### Specials

Override `ActivateSpecial()` with the special's effect. It runs after one special ammo is used up. If the bro is out of ammo, the ammo flashes on the HUD instead.

When you press special, the special plays the animation from `animationRow` and `animationColumn`, `animationFrameCount` frames long, at `frameRate`, and `ActivateSpecial` runs on `triggerFrame`. With `instantUse` set it runs on the press with no animation. These fields come from [[Common Ability Options|Common-Ability-Options]], and your class sets its own defaults for them as described under [[Fields a bro can set|Creating-Custom-Abilities#fields-a-bro-can-set]]. For more control you can override `PressSpecial()`, `AnimateSpecial()` or `UseSpecial()`.

The template's example special creates a shock wave at the bro with a range of `range`, and plays `shockwave.wav`, which it loads from its mod's folder:

```csharp
using BroMakerLib;
using BroMakerLib.Abilities;
using BroMakerLib.Attributes;
using UnityEngine;

namespace Ability_Template
{
    [SpecialPreset( "Ability Template" )]
    public class AbilityTemplate : SpecialAbility
    {
        public float range = 128f;

        private AudioClip shockwaveSound;

        public override void Initialize( BroBase owner )
        {
            base.Initialize( owner );
            shockwaveSound = ResourcesController.GetAudioClip( ModPath, "shockwave.wav" );
        }

        public override void ActivateSpecial()
        {
            ExplosionGroundWave wave = EffectsController.CreateShockWave( X, Y + owner.headHeight, range );
            wave.playerNum = PlayerNum;
            wave.avoidObject = owner;
            wave.origins = owner;
            Sound.GetInstance().PlaySoundEffectAt( shockwaveSound, 0.6f, owner.transform.position );
        }
    }
}
```

### Melees

When you press melee, `StartMelee()` starts the animation and `AnimateMelee()` runs each frame after that. `AnimateMelee` draws the frames from `animationRow` and `animationColumn` (`jumpingAnimationRow` and `jumpingAnimationColumn` for a jumping or dashing melee), calls `PerformMeleeAttack` on `hitFrame`, and ends the melee at `endFrame`.

`PerformMeleeAttack` hits the closest unit in the box given by `hitRangeX`, `hitRangeY`, `hitOffsetX` and `hitOffsetY`, using `damage`, `damageType`, `knockbackX` and `knockbackY`. With `hitTerrain` on it also damages terrain by `terrainDamage`. A hit sets `hero.MeleeHasHit`, and with `attackOnFollowUpFrames` it runs again on the following frames until it hits.

Override `CancelMelee()` to undo whatever your melee changed on the bro, like its speed or gravity. It runs when the melee finishes, when it's canceled, and when it gives way to another melee. It also runs when the game cancels with no melee running, which the game does when the bro dies, so it has to be safe to run more than once. It doesn't run for [[endings that skip it|Glossary-of-Important-Methods#protected-virtual-void-cancelmelee]], where the game ends the melee without canceling it. Don't call `hero.CancelMelee()` from it.

In this example the constructor sets defaults for the inherited fields, and `shakeAmount` is the class's own field. `PerformMeleeAttack` calls `SortOfFollow.Shake` to shake the camera once the attack has hit something:

```csharp
using BroMakerLib.Abilities;
using BroMakerLib.Attributes;

namespace My_Abilities
{
    [MeleePreset( "Heavy Punch" )]
    public class HeavyPunchMelee : MeleeAbility
    {
        public float shakeAmount = 0.5f;

        public HeavyPunchMelee()
        {
            damage = 8;
            knockbackX = 400f;
            hitRangeX = 18f;
        }

        protected override void PerformMeleeAttack( bool shouldTryHitTerrain, bool playMissSound )
        {
            base.PerformMeleeAttack( shouldTryHitTerrain, playMissSound );
            if ( hero.MeleeHasHit )
            {
                SortOfFollow.Shake( shakeAmount );
            }
        }
    }
}
```

### Passives

A passive has no button. It works only through hooks and `Update()`.

Override `IsOwnerRedundant(BroBase owner)` to return `true` when the bro's own class already has the passive's behavior, and BroMaker [[skips|Passive-Presets#redundancy]] the passive. BroMaker also calls it on a new instance that's never initialized, to check for conflicts with the bro's built-in abilities. So it has to depend only on `owner`, and your constructor and field initializers shouldn't change anything outside the ability.

This example multiplies the bro's speed by `speedMultiplier` on the first frame. It returns `true` from `HandleUpdate` so the bro's own update still runs, and the multiplier is removed when the passive is taken off the bro:

```csharp
using BroMakerLib.Abilities;
using BroMakerLib.Attributes;

namespace My_Abilities
{
    [PassivePreset( "Sprinter" )]
    public class SprinterPassive : PassiveAbility
    {
        public float speedMultiplier = 1.5f;

        private bool applied;

        public override bool HandleUpdate()
        {
            if ( !applied )
            {
                applied = true;
                ChangeOwnerSpeed( speedMultiplier );
            }
            return true;
        }
    }
}
```

## Fields a bro can set

A bro's JSON can set fields on your ability by name, next to `preset`, the same way bros [[override|Specials-&-Melees#overriding-ability-fields]] fields on BroMaker's presets. BroMaker sets any field with that name that your class declares or inherits, public or private, but never a property.

Your own fields get their defaults from their initializers, like `range = 128f` in the template. For inherited fields such as `animationRow`, `triggerFrame` and `damage`, set the defaults in your constructor the way Heavy Punch does.

BroMaker creates the ability, sets the values from the bro's JSON, and then calls `Initialize`. So a value you set in `Initialize` replaces the bro's value.

For a `ProjectileConfig` or `GrenadeConfig` field, a bro can set a nested object under the field's name. Its fields are listed on [[Projectile Config|Projectile-Config]] and [[Grenade Config|Grenade-Config]]. You set its defaults in the initializer:

```csharp
public ProjectileConfig projectile = new ProjectileConfig { name = "Rocket", sprite = "rocket.png", speed = 250f, offsetX = 8f, offsetY = 10f };
```

In `Initialize`, after `base.Initialize(owner)`, call the config's `Initialize(this)`, then spawn from its `Prefab`. `GetSpawnVector` for a projectile and `GetThrowVector` for a grenade spread `count` shots across `spread`. If you pass a prefab as the second argument to `Initialize`, it's used when `name` isn't set.

`ProjectileConfig.MinCount` is the lowest `count` your ability accepts, and it's 1 unless you set it. A lower `count` is raised to it with a Warning. You can set it to 0 to let bros set `count` to 0.

## Loading your own files

`ModPath` is the folder your mod file is in, whichever bro has the ability. You can load the ability's own sounds and images from it with `ResourcesController`'s [[loaders|Loading-Custom-Sprites-&-Custom-Audio#resourcescontrollercs]], like the template does with `ResourcesController.GetAudioClip(ModPath, "shockwave.wav")`.

A file that a bro's JSON names for your ability, in a sound or image field for example, is looked up in the bro's folder. The exception is the `sprite` of a [[projectile config|Projectile-Config#fields]] or [[grenade config|Grenade-Config#fields]], whose lookup order is in the `sprite` row of those tables. Your ability can default `sprite` to an image in your mod's folder, like `rocket.png` in the `ProjectileConfig` example above, and a bro can replace it. If the file isn't in either folder, BroMaker logs a Warning naming both folders and the projectile or grenade keeps its own sprite.

## Passive conflicts

To declare passives that shouldn't run together, put `[ConflictsWithPreset("<name>", ...)]` on the passive class with one or more names. What happens on a bro that has both, and what `allowConflict` does, is on [[Passive Presets|Passive-Presets#conflicts]].

You can repeat the attribute to give names different `Scope`s. These are the values of `ConflictScope`:
- `All` is the default. It's checked between the passives a bro lists, and against the bro's built-in abilities in both directions.
- `ListedOnly` is checked only between the passives a bro lists.
- `NativeOnly` only skips your passive when the bro has the named one built in.

A name resolves [[the same way|Specials-&-Melees#presets-from-mods]] as it does in the JSON of a bro in your mod. A name that resolves to nothing, or to more than one mod's passive, is ignored with no warning, so use a qualified name where two mods might share a name. A declaration inherited from a base class counts for your class too, and its names resolve for your mod.

Conflicts are only checked when BroMaker builds the `passives` list from the bro's JSON, not when you call `AddPassive` from code.

```csharp
[PassivePreset( "Rocket Boots" )]
[ConflictsWithPreset( "Brocketeer", "SethBrondle" )]
[ConflictsWithPreset( "Sprinter", Scope = ConflictScope.ListedOnly )]
public class RocketBootsPassive : PassiveAbility
{
}
```

With these declarations, a bro that lists Rocket Boots and the Brocketeer or Seth Brondle passive only gets whichever one it lists first. Rocket Boots is also skipped on a bro whose character preset is Brocketeer or Seth Brondle. For Sprinter only the listed check applies, so whichever of the two is listed later gets skipped.

## Your mod file

A mod can hold only abilities, or abilities and bros. Your [[mod file|Creating-a-Mod-File]] lists your DLL in `Assemblies`:

```json
{
    "Name": "My Abilities",
    "Version": "1.0.0",
    "Author": "Me",
    "Assemblies": [
        "My Abilities.dll"
    ]
}
```

Changing the mod file's `Name` after you've released the mod breaks the names other mods' bros use for your presets.

In the Custom Bros tab of the BroMaker menu, a mod with presets and no bros gets a row with its name, author, version and BroMaker version. Clicking the row lists its presets by their qualified names, under Characters for its `[HeroPreset]` classes, then Specials, Melees and Passives. Neither the row nor its list has spawn controls. A mod with no bros and no presets doesn't get a row.

## Using your abilities from a bro

A bro names your ability in its `preset`, either by the qualified name `<mod Name>:<preset>`, like `My Abilities:Sprinter`, or by the bare preset name. How a bare name resolves, and what happens when two mods use the same name, is under [[Presets from mods|Specials-&-Melees#presets-from-mods]].

A bro in another mod should use the qualified name, since that always means your mod's preset. If your mod isn't installed, BroMaker logs this Warning for that bro's JSON:

```text
Special preset 'Shockwave:Shockwave' doesn't exist, so it was skipped. If it comes from another mod, that mod isn't installed or wasn't loaded.
```

The bro then keeps its character preset's own special or melee, and a passive is just left out. So the other bro's mod needs yours as a [Thunderstore dependency](https://github.com/alexneargarder/BroforceMods/wiki/Releasing-on-Thunderstore#dependencies).

Mods share abilities by name only, so don't reference another mod's DLL from yours. Mods load in the order BroMaker finds their mod files, and a mod that loads before a mod whose DLL it references is refused.

## Using your abilities from code

A programmed bro whose class [[hosts abilities|Abilities-on-Programmed-Bros]] can attach your abilities [[from code|Abilities-on-Programmed-Bros#from-code]], creating them by name with `AbilityFactory.CreateSpecial`, `CreateMelee` or `CreatePassive`. A bare name resolves for the mod whose code makes the call, in [[the same order|Specials-&-Melees#presets-from-mods]] as in a bro's JSON. For another mod's preset, use the qualified name. The `special`, `melee` and `passives` blocks in the bro's JSON resolve names for the bro's mod, the same as on a JSON bro.

In this example your bro adds your mod's Sprinter passive in `Awake`:

```csharp
// using BroMakerLib.Abilities;
protected override void Awake()
{
    base.Awake();

    PassiveAbility sprinter = AbilityFactory.CreatePassive( "Sprinter", this );
    if ( sprinter != null )
    {
        AddPassive( sprinter );
    }
}
```
