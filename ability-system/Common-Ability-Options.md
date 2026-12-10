> This page describes BroMaker 2.7.0, which isn't released yet.

You can set the fields below on an ability in the matching slot of [[your bro's JSON|Specials-&-Melees#json-configuration]], and each section says which abilities it applies to. The per-ability pages ([[Special Presets]], [[Melee Presets]], [[Passive Presets]]) only cover the fields unique to each ability. JSON is case-sensitive, so match the field names exactly.

## Animation (all abilities)

Every ability has these fields. Most abilities set their own defaults for them, matched to the source bro's sprite sheet, and you can override those when you point an ability at your own sprite.

| Field | Type | Default (passive) | Default (special) | Default (melee) | Purpose |
|-------|------|-------------------|-------------------|-----------------|---------|
| `animationRow` | int | 1 | 5 | 1 | Row of the primary animation. |
| `animationColumn` | int | 25 | 17 | 25 | Starting column of the primary animation. |
| `animationFrameCount` | int | 7 | 8 | 7 | Number of frames. |
| `frameRate` | float | 0.025 | 0.0334 | 0.025 | Seconds each frame is held. |

The values above apply when an ability doesn't set its own, and an ability page's "Animation defaults" section gives the default that ability actually uses. Abilities with more than one animation have extra row and column fields for each one, documented on each ability's page.

## Special options

These fields exist on every special ability.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `triggerFrame` | int | 4 on most specials | Animation frame at which the special fires. |
| `instantUse` | bool | false | Fire on press without playing the animation. Specials that handle the press in their own way ignore it. |
| `blockMovement` | bool | false | Lock movement during the animation. |
| `deactivateGun` | bool | true | Hide the gun sprite during the animation. |
| `throwSounds` | string[] | sourced from bro | Sounds for the throw. Not every special plays them, and on one that does, setting them replaces the bro's own throw grunt. `Xebro` always plays them and plays no grunt. |
| `attackSounds` | string[] | sourced from bro | Attack sounds. Not every special plays them. |
| `specialAttackSounds` | string[] | sourced from bro | Special attack sounds. Not every special plays them. |

The special's source bro sets whether your bro can turn around while the special runs. Setting `turnAroundWhhileUsingSpecials` in the bro's JSON overrides that.

There's no shared spawn offset field. A special that fires a projectile or throws a grenade takes its offsets from its `projectile` or `grenade` object, documented on [[Projectile Config]] and [[Grenade Config]].

### Grenade-throw shared fields

These fields apply to the grenade-throw specials:

`Rambro`, `BaBroracus`, `BrodellWalker`, `Broffy`, `BroHard`, `DemolitionBro`, `DirtyBrory`, `TankBro`, `TollBroad`, `TrentBroser`

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `grenade` | [[GrenadeConfig\|Grenade-Config]] | [[standard defaults\|Grenade-Config#fields]] | Grenade thrown by the special, and how it is thrown. Each ability sets its own `grenade.name`. |
| `triggerSpecialEvent` | bool | true | Fire the game's perk event for a special use, so perks that act on a special react to the throw. |
| `throwSoundVolume` | float | 0.4 | Volume of the sound played when the grenade is thrown. |

The grenade-throw specials never play `attackSounds` or `specialAttackSounds` when they throw, and `TankBro` [[doesn't play a throw sound either|TankBro-Special#fields]]. `Broffy` [[sets its own default for one of these fields|Broffy-Special#preset-defaults]].

#### Grenade-throw animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `triggerFrame` | 4 |

### Shockwave shared fields

These fields apply to both shockwave specials, `BroCeasar` and `Bronan`. The defaults below are Bronan's, and `BroCeasar` [[sets its own for some of them|BroCeasar-Special#preset-defaults]]. `triggerFrame` is the frame the leap's animation loops back from until the bro lands and the shockwave fires. `animationFrameCount` only caps the sprite column, since the special ends at `endFrame`.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `createWavesInAir` | bool | true | When true, the shockwave keeps going where there is no ground under it. When false, it stops at a gap in the ground wider than two blocks. Either way, it damages the enemies it reaches. |
| `shockwaveRange` | float | 144 | Distance the shockwave travels along the ground in the bro's facing direction. |
| `groundDamageRange` | float | 16 | Diameter of the area where ground and damageable objects take damage on takeoff. |
| `groundDamage` | int | 20 | Damage dealt to the ground and damageable objects on takeoff. `Bronan` scales it by the game's bro damage modifier and `BroCeasar` doesn't. |
| `jumpForceNormal` | float | 210 | Upward launch force applied when activating without a dash. |
| `jumpForceDashing` | float | 280 | Upward launch force applied when activating while dashing. |
| `blastForceNormal` | float | 90 | Horizontal blast force added when activating without a dash. `BroCeasar` sets it as the bro's whole blast speed instead. |
| `blastForceDashing` | float | 200 | Horizontal blast force added when activating while dashing. |
| `pressSpecialSoundVolume` | float | 0.5 | Volume for the sound played when the special is pressed. |
| `useSpecialSoundVolume` | float | 0.4 | Volume for the shockwave impact sound. |
| `stampDelay` | float | 0.4 | Seconds after landing during which fire, special, down, left, right and high-five input is ignored, or less if the animation reaches `endFrame` first. On `BroCeasar`, left and right are forced toward the facing direction instead. |
| `slamGravityMultiplier` | float | 0.5 | Gravity multiplier from the press until the animation first reaches `triggerFrame`, while the bro leaps, and again after the landing. Lower values make the leap go higher. The fall between them uses normal gravity. |
| `windUpFrameRate` | float | 0.18 | Seconds the first animation frame is held. The bro leaps on the press, so it's already rising during this frame. |
| `slamFrameRate` | float | 0.034 | Seconds each animation frame after the first is held, except `slowFrame`. |
| `slowFrame` | int | -1 | Animation frame played at `slowFrameRate` instead of `slamFrameRate`. A value of 0 or below plays every frame after the first at `slamFrameRate`. |
| `slowFrameRate` | float | 0.1 | Seconds the `slowFrame` frame is held. |
| `loopFrameCount` | int | 2 | Number of frames the animation steps back each time it reaches `triggerFrame` before the bro lands, so the leap loops over that many frames ending at `triggerFrame`. |
| `triggerFrameCounterDelay` | float | 0.06 | Extra time on `triggerFrame` when the animation doesn't loop back from it. |
| `hangFrame` | int | 8 | Animation frame held `hangFrameCounterDelay` longer at the end of the slam. |
| `hangFrameCounterDelay` | float | 0.15 | Extra time subtracted from the frame counter on `hangFrame`. |
| `endFrame` | int | 10 | Animation frame at which the special ends and the gun comes back out. |
| `special3Sounds` | string[] | sourced from bro | Sound played on shockwave impact. |

#### Shockwave animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 8 |
| `animationColumn` | 0 |
| `animationFrameCount` | 9 |
| `triggerFrame` | 2 |

## Melee options

These fields exist on every melee ability.

### Timing

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `hitFrame` | int | 3 | Frame at which the swing connects. |
| `restartFrame` | int | 3 | A combo restart is allowed only on frames after this one. |
| `endFrame` | int | 6 | Frame at which the animation ends. |
| `hitFrameCounterDelay` | float | 0.066 | Extra pause on the hit frame. |
| `attackOnFollowUpFrames` | bool | true | Keep trying to hit on frames after `hitFrame` until something connects. |

### Hit detection

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `damage` | int | 4 | Damage dealt to units. |
| `damageType` | string | `"Knifed"` | Type of damage dealt to hit units. |
| `knockbackX` | float | 200 | Horizontal knockback. |
| `knockbackY` | float | 500 | Vertical knockback. |
| `hitRangeX` | float | 14 | Horizontal extent of the hit box. |
| `hitRangeY` | float | 24 | Vertical extent of the hit box. |
| `hitOffsetX` | float | 8 | X offset of the hit box from the bro. |
| `hitOffsetY` | float | 8 | Y offset of the hit box from the bro. |
| `hitTerrain` | bool | true | Damage terrain blocks. Doors are kicked either way. |
| `terrainDamage` | int | 2 | Damage dealt to terrain blocks. |

### Jumping animation

When the bro is airborne, the melee animation uses a separate row and column.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `jumpingAnimationRow` | int | 6 | Row for jumping and dashing melee. |
| `jumpingAnimationColumn` | int | 17 | Starting column for jumping and dashing melee. |

### Sounds

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `meleeHitSounds` | string[] | sourced from bro | Hit-connect sounds. |
| `missSounds` | string[] | sourced from bro | Miss sounds. |
| `meleeHitTerrainSounds` | string[] | sourced from bro | Terrain-hit sounds for knife-type melees. |
| `alternateMeleeHitSounds` | string[] | sourced from bro | Alternate hit sounds for non-knife melees. |

### Smash shared fields

These fields apply to the three smash melees, `Brominator`, `Bronan` and `TankBro`. The defaults below are Brominator's and Bronan's, and `TankBro` [[sets its own for some of them|TankBro-Melee#preset-defaults]]. The smash melees never read `jumpingAnimationRow`, `jumpingAnimationColumn`, `meleeHitSounds` or `meleeHitTerrainSounds`, and support every other common ability option. `damage`, `damageType`, `knockbackX` and `knockbackY` only apply to the aerial smash, and `animationRow`, `hitFrame`, `attackOnFollowUpFrames`, `hitRangeX`, `hitRangeY`, `hitOffsetX` and `hitOffsetY` only to the ground uppercut. The uppercut uses `upperCutDamage`, `upperCutXI` and `upperCutYI` in place of `damage`, `knockbackX` and `knockbackY`, and always deals `Melee` damage. The `hitFrameCounterDelay` pause happens on `counterFrame`.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `upperCutDamage` | int | 4 | Damage dealt by the ground uppercut. |
| `upperCutXI` | float | 10 | Horizontal speed of the uppercut's hit, added to the bro's own. The hit has no knockback, so it moves most units only when the uppercut kills them. |
| `upperCutYI` | float | 750 | Vertical speed of the uppercut's hit, added to the bro's own. The hit has no knockback, so it moves most units only when the uppercut kills them, though a hit speed above 200 also throws a surviving mook into a back somersault or tumble. |
| `smashExplodeRange` | float | 64 | Radius of the landing blast, inside which enemies beyond `smashExplodeKillRange` are only knocked back. |
| `smashExplodeKillRange` | float | 20 | Radius within which the landing blast damages enemies, up to `smashExplodeRange`. |
| `smashExplodeForce` | float | 300 | Speed pushing enemies away from the landing blast's center. An enemy inside `smashExplodeKillRange` gets it as the blast's hit speed instead, which moves most enemies only when the blast kills them. The blast also knocks back other players' bros and other friendly units in range, but never your bro. |
| `smashExplodeYI` | float | 240 | Upward speed added to the landing blast's push. |
| `smashGroundDamageRange` | float | 25 | Diameter of the ground the landing blast damages, in world units. |
| `smashGroundWaveSize` | float | 80 | Distance the ground wave travels along the ground to each side of the landing point. |
| `smashHitRangeX` | float | 8 | Horizontal range of the aerial smash hit detection box. |
| `smashHitRangeY` | float | 16 | Vertical range of the aerial smash hit detection box. |
| `smashHitOffsetX` | float | 8 | Horizontal offset of the aerial smash hit detection box from the bro, in the facing direction. |
| `smashHitOffsetY` | float | 8 | Vertical offset of the aerial smash hit detection box from the bro. |
| `counterFrame` | int | 4 | Frame on which the punch animation resets the frame counter. |
| `hitEndFrame` | int | 6 | End of the punch hit-detection window, exclusive. |
| `smashHitFrame` | int | 4 | Frame on which the aerial smash lands its hit. |
| `smashCounterDelay` | float | 0.3 | Time subtracted from the frame counter on `smashHitFrame` during the aerial smash. |
| `smashAnimationRow` | int | 11 | Sprite sheet row used for the aerial smash animation. |
| `alternateMeleeMissSounds` | string[] | sourced from bro | Played on the aerial smash's hit frame if no miss sound has played yet in the swing. `Bronan` and `TankBro` play `missSounds` at the start of every swing, and that counts, so on those two this rarely plays. |
| `special3Sounds` | string[] | sourced from bro | Played with the blast when the aerial smash lands. |

The landing blast goes off once per landing at most, whatever the `frameRate`. Another blast needs another melee press in the air, or melee held down. Over ground that the blast breaks, holding melee at a slow `frameRate` makes the bro blast at each landing for as long as you hold the button.

#### Smash animation defaults

These are the common-field defaults of the three smash melees, and `Brominator` [[sets its own for one of them|Brominator-Melee#animation-defaults]].

| Field | Default |
|-------|---------|
| `animationRow` | 9 |
| `animationColumn` | 24 |
| `animationFrameCount` | 9 |
| `hitFrame` | 3 |
| `restartFrame` | 4 |
| `endFrame` | 7 |
| `hitFrameCounterDelay` | 0.066 |
| `attackOnFollowUpFrames` | true |
| `damage` | 10 |
| `damageType` | `"Crush"` |
| `terrainDamage` | 2 |
| `hitRangeX` | 6 |
| `hitRangeY` | 6 |
| `hitOffsetX` | 8 |
| `hitOffsetY` | 8 |
| `knockbackX` | 20 |
| `knockbackY` | 50 |

## Passive options

Passives have no shared JSON fields beyond the animation fields, and the fields a passive adds are documented on its own page.

## Sound sourcing and overrides

Each ability takes its default sound clips from a fixed source bro, like The Brocketeer for the Brocketeer special or Rambro for the Rambro special. You can override any sound array in JSON with an array of file names:

```json
{
  "special": {
    "preset": "Rambro",
    "throwSounds": ["myThrow1.wav", "myThrow2.wav"]
  }
}
```

The file names are relative to the folder your bro's JSON file is in. If you don't set a sound array, the ability loads its source bro's clips when the bro spawns.
