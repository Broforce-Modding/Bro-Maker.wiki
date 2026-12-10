> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Double Bro Seven
- **Preset for JSON:** `"DoubleBroSeven"`

## JSON

The minimum configuration, with all the fields left at default:

```json
{
  "special": {
    "preset": "DoubleBroSeven"
  }
}
```

With several of the fields overridden:

```json
{
  "special": {
    "preset": "DoubleBroSeven",
    "balaclavaTimeDuration": 8,
    "jetPackFuelDuration": 1.2,
    "overflowMode": "Clamp",
    "martiniGrenade": {
      "damage": 30
    },
    "tearGasGrenade": {
      "count": 2,
      "spread": 20
    }
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] are supported except `instantUse`, `attackSounds` and `specialAttackSounds`, which have no effect on this preset. The tear gas gadget plays the standard special animation, so `animationRow`, `animationColumn`, `animationFrameCount`, `triggerFrame` and `deactivateGun` apply to it. The other gadgets use their own row, column, frame count and trigger frame fields below and always hide the gun. Everything unique to this preset is in the table below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `forceSpecialType` | DoubleBroSevenSpecialType | `None` | Makes every special press use this gadget instead of the one `SpecialAmmo` picks. Values: `None`, `Balaclava`, `LaserWristWatch`, `Jetpack`, `Martini`, `TearGas`, `BalaclavaRemoval`. `BalaclavaRemoval` just plays the balaclava animation backwards, with no effect and no ammo spent. Leave it at `None` to pick the gadget the usual way, through `overflowMode`. |
| `overflowMode` | SpecialOverflowMode | `Skip` | Picks the gadget for a press when `SpecialAmmo` is outside the 1-5 gadget range. Values: `Wrap`, `Clamp`, `Fallback`, `Skip`. |
| `overflowSpecialType` | string | `"TearGas"` | Gadget used for any ammo above 5 when `overflowMode` is `Fallback`. A name that doesn't parse falls back to `TearGas`. |
| `balaclavaTimeDuration` | float | 5 | How long the balaclava stealth mode lasts in seconds, counted from the special press. |
| `jetPackFuelDuration` | float | 0.8 | Seconds of fuel the jetpack has, counted from the special press. |
| `startLaserAngle` | float | 265 | Angle in degrees where the laser wristwatch sweep begins, mirrored to the side the bro faces. |
| `endLaserAngle` | float | 120 | Angle in degrees where the laser sweep stops and the gadget ends. |
| `laserStepM` | float | 0.33 | Degrees the laser turns between raycasts while it sweeps. |
| `minSquareLaserDist` | float | 5 | Squared distance the beam's hit point must move before the beam creates another laser particle and adds damage. |
| `laserAngleSpeed` | float | 120 | Starting sweep speed of the laser, in degrees per second. |
| `laserAngleAcceleration` | float | 80 | Degrees per second added to the laser's sweep speed each second while it sweeps. |
| `laserVolume` | float | 0.25 | Volume of the looping laser hum while the beam sweeps. The hum fades out from this volume afterwards. |
| `laserActivationVolume` | float | 0.5 | Volume of the sound played when the laser wristwatch gadget is activated. |
| `martiniGrenade` | [[GrenadeConfig\|Grenade-Config]] | see below | Grenade thrown by the martini gadget. |
| `tearGasGrenade` | [[GrenadeConfig\|Grenade-Config]] | see below | Grenade thrown by the tear gas gadget. |
| `martiniRow` | int | 7 | Sprite sheet row for the martini-drinking animation. |
| `jetpackRow` | int | 8 | Sprite sheet row for the jetpack liftoff animation. |
| `laserRow` | int | 8 | Sprite sheet row for the laser wristwatch animation. |
| `balaclavaRow` | int | 8 | Sprite sheet row for the balaclava equip animation. |
| `balaclavaRemoveRow` | int | 8 | Sprite sheet row for the balaclava removal animation, which plays the frames from `balaclavaColumn` backwards. |
| `martiniColumn` | int | 0 | Starting sprite sheet column for the martini-drinking animation. |
| `jetpackSpriteColumn` | int | 14 | Starting sprite sheet column for the jetpack liftoff animation. |
| `laserColumn` | int | 0 | Starting sprite sheet column for the laser wristwatch animation. |
| `balaclavaColumn` | int | 26 | Starting sprite sheet column for the balaclava equip and removal animations. |
| `martiniFrameCount` | int | 11 | Number of frames in the martini-drinking animation. |
| `jetpackFrameCount` | int | 7 | Number of frames in the jetpack liftoff animation. |
| `laserFrameCount` | int | 13 | Number of frames in the laser wristwatch animation. |
| `balaclavaFrameCount` | int | 6 | Number of frames in the balaclava equip/removal animation, played in both directions. |
| `drunkIdleRow` | int | 7 | Sprite sheet row for the drunken idle animation. |
| `drunkIdleStartColumn` | int | 25 | Starting sprite sheet column for the drunken idle animation. |
| `drunkIdleFrameCount` | int | 7 | Number of frames in the drunken idle animation. |
| `drunkIdleFrameRate` | float | 0.0333 | Seconds per animation tick of the drunken idle animation. Each sprite frame is held for `drunkIdleFrameDivisor` ticks. |
| `martiniSipFrameRate` | float | 0.25 | Seconds the martini sip frame is held. |
| `martiniSipFrame` | int | 5 | Martini animation frame on which the bro sips and the martini count rises. |
| `martiniTriggerFrame` | int | 10 | Martini animation frame on which the glass is thrown. |
| `martiniEndFrame` | int | 11 | Martini animation frame on which the gadget ends. |
| `jetpackTriggerFrame` | int | 5 | Jetpack animation frame on which the jetpack launches the bro. Usually its thrust starts and gravity stops one frame earlier. |
| `laserTriggerFrame` | int | 9 | Laser wristwatch animation frame on which the laser starts firing. |
| `balaclavaTriggerFrame` | int | 5 | Balaclava animation frame on which enemies forget the bro and the balaclava sheet goes on. |
| `balaclavaRemoveEndFrame` | int | 5 | Balaclava removal animation frame on which the removal ends. |
| `drunkIdleFrameDivisor` | int | 4 | Animation ticks each drunken idle sprite frame is held. |
| `drunkIdleThreshold` | int | 2 | The drunken idle animation replaces the normal one once the bro has drunk more martinis than this. |
| `special3Sounds` | string[] | sourced from bro | Sounds played when activating the jetpack gadget. |
| `special2Sounds` | string[] | sourced from bro | Sounds played when activating the laser wristwatch gadget. |
| `attack3Sounds` | string[] | sourced from bro | Sounds played when the jetpack fires its liftoff blast. |
| `attack2Sounds` | string[] | sourced from bro | Sounds played during the martini-drinking animation. |
| `attack4Sounds` | string[] | sourced from bro | The first clip plays at the special press that starts the balaclava gadget, and the second when stealth mode ends and the removal animation starts. Clips after the second never play. |
| `balaclavaMaterial` | Material | sourced from bro | Body sheet shown in place of your bro's own from `balaclavaTriggerFrame` until the balaclava removal reaches `balaclavaRemoveEndFrame`. It uses the same frame layout as your `Sprite` sheet. |

When `startLaserAngle`, `endLaserAngle`, `laserStepM`, `minSquareLaserDist`, `laserAngleSpeed`, `laserAngleAcceleration` or `laserVolume` is left at its default, the preset uses Double Bro Seven's own value from the game instead. On a bro whose `characterPreset` is `"DoubleBroSeven"` that means the bro's own value, so a value set in its `beforeAwake`, `afterAwake`, `beforeStart` or `afterStart` section is the one used.

If you leave out `balaclavaMaterial`, your bro uses the vanilla Double Bro Seven's balaclava sheet, unless it's a Double Bro Seven bro with its own `balaclavaMaterial` set in its `beforeAwake`, `afterAwake`, `beforeStart` or `afterStart` section. The laser beam material comes from the vanilla Double Bro Seven and can't be set.

On a bro whose `characterPreset` is `"MrAnderbro"` or `"IndianaBrones"`, [[the game switches the bro back to its own body sheet|Specials-&-Melees#character-preset]]. So the balaclava sheet never shows on a `"MrAnderbro"` bro, and on an `"IndianaBrones"` bro it stays off from the first switch back for the rest of the balaclava stealth mode.

### Grenade defaults

`martiniGrenade` and `tearGasGrenade` each carry a full grenade config, and you set them independently:

| Field | `martiniGrenade` | `tearGasGrenade` |
|-------|------------------|------------------|
| `name` | `"MartiniGlass"` | `"TearGas"` |
| `offsetX` | 6 | 6 |
| `offsetY` | 10 | 10 |
| `throwForceX` | 100 | 200 |
| `throwForceY` | 110 | 150 |

Neither gadget has a ducking throw, so `duckOffsetX`, `duckOffsetY`, `duckThrowForceX`, and `duckThrowForceY` have no effect on either grenade config.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `frameRate` | 0.0334 |

`triggerFrame` isn't set, so it uses the [[common default|Common-Ability-Options#special-options]].

`animationRow`, `animationColumn`, `animationFrameCount` and `triggerFrame` only apply to the tear gas gadget and to a press that picks no gadget. With `overflowMode` at `Skip`, that's any ammo above 5 except 100. That press spends one special ammo on `triggerFrame` and does nothing else. At exactly 100 ammo the press plays the balaclava removal, the same as `forceSpecialType` `BalaclavaRemoval`. Every other gadget uses its own row, column and frame count fields (`martiniRow`, `martiniColumn`, `martiniFrameCount`, and so on) instead. `frameRate` sets how long each frame is held in every gadget's animation, apart from the martini sip frame.
