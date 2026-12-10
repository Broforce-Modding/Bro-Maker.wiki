> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

These are variables that can be set in the `beforeStart`, `afterStart`, `beforeAwake`, and `afterAwake` sections of a bro's JSON file. Any variable your JSON and your bro's code leave unset keeps the value from the vanilla bro your `characterPreset` is based on (Rambro for `CustomHero`, Blade for `SwordHero`, though `SwordHero` keeps `meleeType` as `Knife` and `groundSwordDamage` at 3), so the values below are just examples.  
Some variables don't have an impact, because they are for enemies.

Note: Sprite and texture variables like `sprite`, `gunSprite`, `Avatar`, and `SpecialIcons` should be set in the `parameters` section instead. See [[Parameters]] for details.

Note: The top-level `special`, `melee`, and `passives` fields attach [[vanilla ability presets|Specials-&-Melees]], and some of the variables below still matter with an ability attached. `originalSpecialAmmo` [[sets the starting special ammo|Specials-&-Melees#starting-ammo]], because the game copies it into `SpecialAmmo` at start and an attached special spends `SpecialAmmo`. `specialGrenade` is only used when no special preset is attached. With a grenade throw preset like `Rambro`, the grenade comes from that preset's [[grenade config|Grenade-Config]] and `specialGrenade` is ignored.

# Variables
## Global

```json
{
  // Acid
  "canBeCoveredInAcid": true,
  "meltDuration": 0.7,
  // Air Dash
  "canAirdash": false,
  "airdashMaxTime": 0.5,
  "defaultAirdashDelay": 0.15,
  // Animation
  "canDoIndependentMeleeAnimation": false,
  "doRollOnLand": false,
  "useDashFrames": false,
  "useNewFrames": false,
  "useNewKnifingFrames": false,
  "useNewLedgeGrappleFrames": false,
  "useNewThrowingFrames": false,
  "useNewPushingFrames": false,
  "useNewHighFivingFrames": false,
  "hasNewAirFlexFrames": false,
  "useNewKnifeClimbingFrames": false,
  "useNewLadderClimbingFrames": false,
  "useLadderClimbingTransition": false,
  "useDuckingFrames": true,
  "useNewDuckingFrames": false,
  // Boost
  "highFiveBoostTime": 0.0, // Time left on a high five boost, which sets it to 3.7.
  "highFiveBoostM": 1.4,
  // Cheat
  "immuneToOutOfBounds": false,
  // Dash
  "canDash": true,
  "dashSpeedM": 1.0,
  // Death
  "canGib": true,
  "bloodColor": "Red",
  "bloodCountAmount": 80,
  "deathSoundVolume": 0.4,
  "willComeBackToLife": false,
  "reviveZombieTime": 2.0,
  "canDisembowel": false,
  // Physics
  "JUMP_TIME": 0.123,
  "speed": 110.0,
  "maxFallSpeed": -400.0,
  "_jumpForce": 260.0,
  "quicksandChokeCounter": 2.0,
  // Sound
  "bypassNewVoicesOnThisBro": false,
  "pitchShiftAmount": 0.0,
  // Specials
  "specialGrenade": "GRENADENAME_SEEBELOW",
  "originalSpecialAmmo": 3,
  "turnAroundWhhileUsingSpecials": true,
  "specialAttackYIBoost": 0.0,
  "specialAttackXIBoost": 0.0,
  // Weapon
  "projectile": "PROJECTILENAME_SEEBELOW",
  "rumbleAmountPerShot": 0.3,
  "fireRate": 0.0334,
  "fireDelay": 0.0,
  "breakDoorsOpen": false,
  // Other
  "canWallClimb": true,
  "canDuck": true,
  "canPushBlocks": true,
  "canLedgeGrapple": false,
  "canUnFreeze": false,
  "canBeStrungUp": false,
  "maxHealth": 1, // Forced to 1 while "Max health always at 1" is on in the BroMaker menu's Settings tab, which it is by default.
  "canCeilingHang": true,
  "hangGraceTime": 0.3,
  "cancelMeleeOnChangeDirection": false,
  "meleeType": "Knife",
  "knifeClimbStabHeight": 18.0,
  "maxWallClimbYI": 100.0,
  "usePrimaryAvatar": true
}
```

### Textures
```json
{
  "disarmedGunMaterial": "filename.png"
}
```
Note: `sprite`, `gunSprite`, `SpecialIcons`, and `Avatar` textures should be set in the `parameters` section. See [[Parameters]] for details. For an overview of every sprite a bro can use and where each is configured, see [[Spritesheets|Spritesheets#where-to-set-each-sprite]].

# Grenade Names

`specialGrenade` takes the names listed on [[Grenade Names]].

# Projectile Names

The `projectile` variable takes the names listed on [[Projectile Names]].

# Bro-Specific Variables

These fields belong to the vanilla bro class behind your `characterPreset`, so they only change that bro's built-in behavior. An ability preset you attach, even one from the same source bro, replaces that behavior and reads its own fields, so a `coveredInBloodMaterial` you set on a Seth Brondle bro isn't used once you attach the [[Seth Brondle special|SethBrondle-Special]]. For the [[Ash Brolliams|AshBrolliams-Special]], [[Brominator|Brominator-Special]], [[Brodator|Brodator-Special]], [[Double Bro Seven|DoubleBroSeven-Special]], [[Seth Brondle|SethBrondle-Special]], [[Snake Broskin|SnakeBroskin-Special]] and [[Boondock Bros|BoondockBros-Special]] specials, you set their sheets in the special config. Some of those specials also use sheets from the vanilla bro that can't be set, and their pages name them. Projectile and grenade settings for an attached ability go in its [[projectile config|Projectile-Config]] or [[grenade config|Grenade-Config]].

If you leave a texture field below unset, it shows the vanilla bro's sheet, except for the few whose comments name your `Sprite`, `GunSprite` or `Avatar`, which use that one instead if you've set it. An effect sheet (`disembowelmentViscera`, `teleportInAnimation`, `teleportOutAnimation`) has to be the same size as the game's, with its frames in the same places.

## Ash Brolliams
```json
{
  // Textures
  "bloodyAvatar": "filename.png" // HUD avatar after enough chainsaw hits.
}
```
## Bro Ceasar
```json
{
  "miniGunFireDelay": 1.25,
  "pushBackForceM": 1.0
}
```
## Brochete
```json
{
  "knifeSpeed": 270.0,
  "knifeSpraySpeed": 320.0,
  "knifeSprayCount": 12,
  "test6Frames": false,
  // Textures
  "disembowelmentViscera": "filename.png" // Sheet for the gore effect when the melee disembowels an enemy.
}
```
## Broden
```json
{
  "sliceVolume": 0.3,
  "maxElectricShocks": 4,
  "upperCutAnimationRow": 7,
  "lightningRange": 50,
  "chainLightningRange": 40,
  "zapperXOffset": -16.0,
  "zapperYOffset": -12.0
}
```
## Brodator
```json
{
  // Textures
  "stealthMaterial": "filename.png", // Body sheet during the special.
  "stealthGunMaterial": "filename.png" // Gun sheet during the special.
}
```
## Bro Dredd
```json
{
  "remoteProjectileSpeed": 90.0
}
```
## Burt Brommer
```json
{
  "remoteProjectileSpeed": 800.0,
  "extraFireDelay": 0.3,
  "scanningRange": 10.0,
  "specialCooldownDelay": 0.13
}
```
## Brominator
```json
{
  "miniGunFireDelay": 1.25,
  "pushBackForceM": 1.0,
  // Textures
  "metalBrominator": "filename.png", // Body sheet during the special.
  "humanBrominator": "filename.png", // Body sheet once the special ends. Uses your Sprite if left unset.
  "metalGunBrominator": "filename.png", // Gun sheet during the special.
  "humanGunBrominator": "filename.png", // Gun sheet once the special ends. Uses your GunSprite if left unset.
  "brominatorHumanAvatar": "filename.png", // HUD avatar once the special ends. Uses your Avatar if left unset.
  "brominatorRobotAvatar": "filename.png" // HUD avatar during the special.
}
```
## Bromando
```json
{
  "barageCount": 4
}
```
## Bronnar Jensen
```json
{
  "shootGrenadeSpeedY": 60.0,
  "shootGrenadeSpeedX": 300.0
}
```
## Brove Heart
```json
{
  "groundSwordDamage": 10,
  "enemySwordDamage": 8,
  "sliceVolume": 0.7,
  "wallHitVolume": 0.6,
  // Textures
  "disarmedGunMaterial": "filename.png" // Gun sheet after the sword throw, with 32 px frames (the normal gun sheet uses 48 px).
}
```
If the [[BroHeart melee|BroHeart-Melee]] preset is attached to another bro, its `disarmedGunMaterial` option applies instead.
## Colonel James Broddock
```json
{
  // Textures
  "gunCookingMaterial": "filename.png" // Gun sheet while cooking a grenade.
}
```
## Double Bro Seven
```json
{
  // Textures
  "balaclavaMaterial": "filename.png" // Body sheet during the balaclava gadget.
}
```
## Indiana Brones
```json
{
  // Textures
  "materialArmless": "filename.png" // Body sheet while the whip is out and during the melee.
}
```
If the [[IndianaBrones melee|IndianaBrones-Melee]] preset is attached to another bro, its `armlessMaterial` option applies instead.
## Mr. Anderbro
```json
{
  // Textures
  "materialArmless": "filename.png" // Body sheet shown while he fires.
}
```
## Brobocop
```json
{
  "scanningRange": 10.0,
  "chargeTimePerBulletFired": 0.075,
  "specialCooldownDelay": 0.13,
  // Textures
  "gunMaterialOneLight": "filename.png", // Gun sheets while charging.
  "gunMaterialOtherLight": "filename.png",
  "gunMaterialBothLights": "filename.png" // Flashes with the normal gun sheet when fully charged.
}
```
## Scorpion Bro
```json
{
  // Textures
  "scorpionModeMaterial": "filename.png" // Body sheet in scorpion mode.
}
```
## Seth Brondle
```json
{
  "checkCeilingForHangRadius": 6,
  // Textures
  "teleportInAnimation": "filename.png", // Sheet for the teleport-in effect.
  "teleportOutAnimation": "filename.png", // Sheet for the teleport-out effect.
  "coveredInBloodMaterial": "filename.png", // Body sheet after a telefrag.
  "openMouthMaterial": "filename.png", // Body sheets for a fraction of a second on each shot.
  "openMouthBloodyMaterial": "filename.png"
}
```
## Snake Broskin
```json
{
  // Textures
  "hologramMaterial": "filename.png" // The after-image left by the teleport special.
}
```