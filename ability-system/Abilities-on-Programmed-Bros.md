> This page describes BroMaker 2.7.0, which isn't released yet.

A programmed bro can use the same specials, melees and passives as a JSON bro. Its abilities can come from the blocks in its JSON or from its own code. Either way, your bro's class has to derive from a class that hosts abilities.

## Choosing a base class

There are two kinds of base classes that host abilities. The first kind is `CustomAbilityHero`, which you use in place of `CustomHero`, and `SwordAbilityHero`, which you use in place of `SwordHero`. Your bro keeps every `CustomHero` member and feature.

Your class still needs its own `[HeroPreset]`, the same as the bro on [[Manual Setup|Manual-Setup]], because the attribute isn't inherited. The class declaration looks like this:

```csharp
using BroMakerLib;
using BroMakerLib.CustomObjects.Bros;

namespace My_Bro
{
    [HeroPreset( "My Bro", HeroType.Rambro )]
    public class MyBro : CustomAbilityHero
    {
    }
}
```

The `HeroType` argument picks the vanilla bro your bro starts from. You can [[leave it out|Manual-Setup#setting-up-your-bros-class]], and then your bro starts from the base class's vanilla bro.

Plain `CustomHero` and `SwordHero` don't host abilities. If your bro uses one of those and its JSON has `special`, `melee` or `passives` blocks, BroMaker ignores the blocks and logs a Warning that names `CustomAbilityHero` and `SwordAbilityHero`.

You can also use `CustomAbilityHero` or `SwordAbilityHero` as the [[character preset|Vanilla-Bro-Presets#ability-hosts]] of a JSON-only bro.

### Vanilla bro wrappers

The second kind is a wrapper class. Use one if your bro needs a vanilla bro's own class, with its gun, special and melee code. The wrappers are in the `BroMakerLib.Vanilla.Bros` namespace, and each one is named with the game's class name for that bro plus `M`, so the one for Bro Lee is `BroLeeM`.

Your class derives from the wrapper. It needs its own `[HeroPreset]` with its own name, because the attribute isn't inherited, and you set `characterPreset` in your JSON to that name. If you [[leave out the HeroType|Manual-Setup#setting-up-your-bros-class]], your bro starts from the same vanilla bro as the wrapper.

The ability pages describe behavior specific to a vanilla bro's class as applying to a bro whose `characterPreset` is that bro's name. That also applies to your bro when its class derives from that bro's wrapper, whatever your own preset is named.

Here's an example of a bro with Bro Lee as its base:

```csharp
using BroMakerLib;
using BroMakerLib.Vanilla.Bros;
using UnityEngine;

namespace My_Bro
{
    [HeroPreset( "My Bro" )]
    public class MyBro : BroLeeM
    {
        public override void AfterPrefabSetup()
        {
            soundHolder.attackSounds = new AudioClip[] { ResourcesController.GetAudioClip( SoundPath, "kick.wav" ) };
        }
    }
}
```

The wrapper gives your class the same BroMaker methods you'd override on a `CustomHero` bro, and BroMaker calls them the same way it does on `CustomHero`:

- `HarmonyPatches(Harmony harmony)`: for applying [[Harmony patches|Glossary-of-Important-Methods#public-override-void-harmonypatchesharmony-harmony]].
- `RegisterCustomTriggers()`: registers your [RocketLib custom triggers](https://github.com/alexneargarder/BroforceMods/wiki/RocketLib-Custom-Triggers#registering-the-trigger).
- `PreloadAssets()`: for [[preloading sprites and sounds|Glossary-of-Important-Methods#public-override-void-preloadassets]].
- `UIOptions()`: you add [[options|Glossary-of-Important-Methods#public-override-void-uioptions]] here, and they're shown under your bro's name in the Custom Bros tab.
- `BeforePrefabSetup()` and `AfterPrefabSetup()`: run while BroMaker [[sets up your bro's prefab|Glossary-of-Important-Methods#public-override-void-beforeprefabsetup]].
- `SetupAdditionalSprites()`: runs each time your bro spawns, once its sprite and gun sprite are set. It's for any other sprite your bro shows from the moment it spawns.
- `DirectoryPath`, `SoundPath` and `ProjectilePath` properties: the folder your bro's JSON file is in, its `sounds` folder, and its `projectiles` folder.

At startup BroMaker calls `HarmonyPatches` and `RegisterCustomTriggers` for each bro class defined in your mod's DLL, wrapper-based ones included. `PreloadAssets` is also called then, for each of those classes that a bro's `characterPreset` names.

`BeforePrefabSetup` runs after the vanilla bro's fields are copied onto your bro, and before its sound holders are copied. If you want to start from another vanilla bro's sounds, assign that bro's `soundHolder` or `soundHolderVoice` there.

`AfterPrefabSetup` runs at the end of prefab setup. By then your bro has its own copies of `soundHolder`, `soundHolderVoice` and `soundHolderFootSteps`, `DirectoryPath` is set, and its saved settings are loaded. Sounds you assign to those copies only change your bro, so the vanilla bro and other bros using the same preset keep their sounds. A sound holder the vanilla bro doesn't have stays null. Some vanilla bros don't have a `soundHolderVoice`, so null-check it before you assign to it.

One difference from `CustomHero` is that on a wrapper, `AfterPrefabSetup` runs before BroMaker applies the JSON [[parameters|Parameters]] and before it sets `maxHealth` to 1. BroMaker does both of those each time your bro spawns. So a field a parameter sets, like one of the animation fields `BetterAnimation` turns on, isn't set yet in your `AfterPrefabSetup`, and if you give that field a value there, the parameter replaces it. On `CustomHero` those are already applied when `AfterPrefabSetup` runs.

BroMaker loads and saves [[settings|FAQ-&-Common-Issues#how-do-i-save-settings-between-game-sessions]] at the same points as for a `CustomHero` bro, but there are two differences in how you write them. The attribute is `CustomHero`'s, so you mark each static member `[CustomHero.SaveableSetting]`. To save from your own code, like when an option in `UIOptions` changes, you call `CustomHero.SaveSettings<MyBro>()` where a `CustomHero` bro would call `this.SaveSettings()`. To load the settings from your own code, call `CustomHero.LoadSettings<MyBro>()`.

A wrapper-based bro doesn't get `GetVariant`, `deduplicateVariants`, `SwitchVariant`, `SoundHolderHeroType`, `SoundHolderVoiceType`, death and tint tracking, or `useCustomMelee` from `CustomHero`. If you want those along with abilities, use `CustomAbilityHero`. A wrapper-based bro with more than one variant gets a random variant each time it spawns.

## Attaching abilities

### From JSON

The `special`, `melee` and `passives` blocks in your bro's JSON work exactly the same as they do on a JSON bro. They use the same [[JSON format|Specials-&-Melees#json-configuration]], with preset names from [[Special Presets]], [[Melee Presets]] and [[Passive Presets]] or from [[a mod|Specials-&-Melees#presets-from-mods]], and their abilities are created when your bro spawns.

### From code

Your bro's class has these public methods for attaching abilities:

- `SetSpecialAbility(SpecialAbility)`
- `SetMeleeAbility(MeleeAbility)`
- `AddPassive(PassiveAbility)`
- `RemovePassive<T>()`
- `ClearPassives()`

`SetSpecialAbility` and `SetMeleeAbility` replace the slot's current ability, including one from the JSON. Passing null removes the slot's ability. `SetMeleeAbility` also sets your bro's `meleeType` to that melee's.

`AddPassive` adds the passive after the ones already attached. It skips a passive that's [[redundant|Passive-Presets#redundancy]] because your bro already has it natively, but unlike the JSON `passives` list, it doesn't check for duplicates or [[conflicts|Passive-Presets#conflicts]]. `RemovePassive<T>()` removes every attached passive of class `T`, and `ClearPassives()` removes all attached passives.

To create an ability from a preset name, use `AbilityFactory.CreateSpecial(string preset, BroBase owner)`, `AbilityFactory.CreateMelee(...)` or `AbilityFactory.CreatePassive(...)`, which all take the same parameters. They're in the `BroMakerLib.Abilities` namespace. `preset` is a name from the preset tables or [[a mod's preset name|Creating-Custom-Abilities#using-your-abilities-from-code]], and `owner` is your bro (`this`).

These return the ability constructed but not initialized. The attach method initializes it, so in between your code can set the ability's fields. Those are the same fields the JSON overrides, from [[Common Ability Options|Common-Ability-Options]] and the preset's own page. If the name doesn't match a preset, the method returns null and logs a [[Warning|Debugging]]. Passing null to `SetSpecialAbility` or `SetMeleeAbility` would remove the slot's ability, so check for null before attaching it:

```csharp
// using BroMakerLib.Abilities;
protected override void Awake()
{
    base.Awake();

    SpecialAbility special = AbilityFactory.CreateSpecial( "BroMax", this );
    if ( special != null )
    {
        special.triggerFrame = 3;
        SetSpecialAbility( special );
    }
}
```

## When to attach from code

Attach abilities on the spawned bro, in `Awake` after `base.Awake()` returns or any time after that. Never attach one from inside an attached ability's hooks.

Abilities attached on the prefab, in `BeforePrefabSetup` or `AfterPrefabSetup`, are lost when BroMaker instantiates your bro. Abilities attached before `base.Awake()` are replaced when `base.Awake()` creates abilities from the JSON blocks. That happens even if your JSON has no blocks, and then the slot ends up empty.

When you swap one ability for another, the outgoing ability's cleanup runs and the incoming one is initialized.

## Overrides and base calls

Your bro's class derives from the host, so it's above the host's code. That means if you override one of your [[bro's methods|Glossary-of-Important-Methods]], an attached ability's hooks for that method only run if your override calls `base`. An override that doesn't call `base` replaces that method's hooks along with the method.

The special slot runs through `PressSpecial` and `AnimateSpecial`. If you override either one without calling `base`, the attached special doesn't start or doesn't run. An attached special also replaces your own `UseSpecial`, since `AnimateSpecial` runs the ability's `UseSpecial` and your override isn't called.

The melee slot runs through `PressHighFiveMelee`, `StartMelee`, `StartKnifeMelee`, `StartPunch`, `StartCustomMelee`, `AnimateMelee`, `RunMelee`, `SetMeleeType`, `CancelMelee`, `CanStartNewMelee` and `IsLockedInMelee`. Overriding one of these without `base` has the same effect on an attached melee.

An attached melee takes a melee started from the melee button, and the button press runs through `PressHighFiveMelee`. For that melee, the ability's code replaces the game's melee code in `StartKnifeMelee`, `StartPunch`, `StartCustomMelee`, `AnimateMelee` and `RunMelee`, but code you wrote around your `base` call still runs. By default a melee your code starts some other way runs your bro's own melee, unless you claim it with `AbilityOwner.ClaimMelee()` and start it with `meleeAbility.StartMelee()`.

A passive only runs through hooks. Every attached ability can also hook the methods in this table:

| Area | Methods |
|------|---------|
| Frame | `Update`, `LateUpdate`, `FixedUpdate`, `SetDeltaTime`, `SetHighFiveBoostDeltaTime`, `OnDestroy` |
| Input | `CheckInput`, `CopyInput`, `MustIgnoreHighFiveMeleePress`, `ReleaseSpecial`, `PressDashButton` |
| Movement | `CalculateMovement`, `RunMovement`, `Jump`, `AirJump`, `ApplyNormalGravity`, `ApplyFallingGravity`, `RunFalling`, `AddSpeedLeft`, `AddSpeedRight`, `Knock` |
| Collision and terrain | `ConstrainToFloor`, `ConstrainToCeiling`, `ConstrainToWalls`, `ClampWallDragYI`, the `WallDrag` property's setter, `HitCeiling`, `HitLeftWall`, `HitRightWall`, `Land`, `RollOnLand`, `GetGroundLayer`, `CheckForQuicksand`, `CheckForTraps`, `CanBeImpaledByGroundSpikes` |
| Ladders and hanging | `IsOverLadder`, `RunHanging`, `CanCheckClimbAlongCeiling`, `CheckClimbAlongCeiling`, `LedgeGrapple` |
| Air dash | `CanAirDash`, `AirDashDown`, `AirDashUp`, `AirDashLeft`, `AirDashRight`, `RunDownwardDash`, `RunLeftAirDash`, `RunRightAirDash`, `RunUpwardDash`, `AnimateAirdash`, `PlayAidDashSound`, `PlayAirDashChargeUpSound` |
| Firing | `StartFiring`, `UseFire`, `FireWeapon`, `RunGun`, `RunFiring`, `RunAvatarFiring`, `ActivateGun`, `SetGunPosition` |
| Melee | `RunIndependentMeleeFrames`, `ResetMeleeValues`, `ThrowBackMook`, `FindNearbyMook`, `SetupThrownMookVelocity` |
| Animation | `ChangeFrame`, `IncreaseFrame`, `AnimateJumping`, `AnimateActualJumpingFrames`, `AnimateActualJumpingDuckingFrames`, `AnimateIdle`, `AnimateActualIdleFrames`, `AnimateActualNewRunningFrames`, `AnimateWallAnticipation`, `AnimateWallClimb` |
| Damage and death | `Damage`, `Stop`, `Death`, `Gib`, `CanReduceLives`, `ReduceLives`, `IsAlive`, `Revive`, `ReceiveHeroKillReport`, `CheckNotifyDeathType` |
| Special ammo | `UseSteroids`, `PerformanceEnhancedGrunt`, `ResetSpecialAmmo`, `IsAmmoFull` |
| Other | `IsInStealthMode`, `AlertNearbyMooks`, `CanInseminate`, `GetFollowPosition`, `RecallBro`, `AttachToHeli`, `StartPilotingUnit`, `DischargePilotingUnit`, `DestroyUnit` |

`PressSpecial`, `PressHighFiveMelee`, `StartMelee`, `StartKnifeMelee`, `StartPunch`, `StartCustomMelee`, `CanStartNewMelee` and `IsLockedInMelee` also run every ability's hooks.

If you override any of the methods above without calling `base`, any attached ability that hooks it loses that part. So if you want an attached ability to work, call `base` in your overrides. Whether you call `base` before or after your own code is up to you.

## Bros that set useCustomMelee

A bro that sets `useCustomMelee` codes its own melee. If its JSON has a `melee` block, or its code attached a melee before `Start`, that melee is dropped at the bro's `Start` and BroMaker logs a Warning. The bro's own melee runs instead.

Set `useCustomMelee` in `Awake` or before `base.Start()`, the same as on a bro without abilities, which is covered in the [[melee methods|Glossary-of-Important-Methods#melee-methods]] section. Passives and the special aren't affected.

## AbilityOwner

The host class has a `protected IAbilityOwner AbilityOwner`, which is the bro itself as an `IAbilityOwner` (the interface the abilities act through). You can use it to reach the host's ability state without a cast. These are the members your code would use:

- `UsingSpecial`: true while the attached special runs. Your class's own `usingSpecial` field is the game's, for your bro's own special.
- `SpeedState`: holds the multipliers attached abilities put on your bro's `speed`. Its `Sync()` takes a `speed` your code wrote as the bro's unmultiplied speed and reapplies the multipliers. The host calls it once a frame, before movement.
- `MeleeFromButton`: true while the melee button's press is handled, so a melee that starts then came from the button and not from your code.
- `ClaimMelee()`: marks a melee as the attached melee ability's, so your bro animates and moves it through the ability. Call it, then call the attached `meleeAbility.StartMelee()`, which starts the melee. A melee started through your bro's own `StartMelee()` drops the claim. By default the ability refuses a melee the melee button didn't start.
- `GetPassive<T>()`: the first attached passive of class `T`, or null.
- `CreateFaderTrailInstance()`: creates one after-image from your bro's `faderSpritePrefab`, and does nothing if your bro doesn't have one.
- `TryMeleeTerrain(int offset, int damage)`: runs the attached melee's terrain hit, or your bro's own if it has no melee ability.

The interface's other members mirror game fields and methods your class can reach directly.

## Rebuilding after a BroMaker update

Rebuild an ability-hosting bro after you update BroMaker. A later BroMaker can add hooks on a method your bro overrides, and your bro's compiled `base` calls are bound at build time. A bro built against an older version still loads and plays, but it skips those hooks until you rebuild it.
