These are variables that can be set in the `beforeStart`, `afterStart`, `beforeAwake`, and `afterAwake` sections of a bro's json file. They are shown with their default value.  
Some variables don't have an impact, because they are for enemies.

Textures variables should be set in the `afterStart` section to avoid problems.  
The value of a texture variable should be set to the name of the image file. Don't forget to put the image in the same folder as the JSON file.

# Variables
## Global

```csharp
// Acid
canBeCoveredInAcid = true;
meltDuration = 0.7f;
// Air Dash
canAirdash = false;
airdashMaxTime = 0.5f;
defaultAirdashDelay = 0.15f
// Animation
canDoIndependentMeleeAnimation = false;
doRollOnLand = false;
useDashFrames = false;
useNewFrames = false;
useNewKnifingFrames = false;
useNewLedgeGrappleFrames = false;
useNewThrowingFrames = false;
useNewPushingFrames = false; 
useNewHighFivingFrames = false;
hasNewAirFlexFrames = false;
useNewKnifeClimbingFrames = false;
useNewLadderClimbingFrames = false;
useLadderClimbingTransition = false;
useDuckingFrames = true;
useNewDuckingFrames = false;
// Boost
highFiveBoostTime = 3.7f;
highFiveBoostM = 1.4f;
// Cheat
immuneToOutOfBounds = false;
// Dash
canDash = true;
dashSpeedM = 1f;
// Death
canGib = true;
bloodColor = BloodColor.Red;
bloodCountAmount = 80;
deathSoundVolume = 0.4f;
willComeBackToLife = false;
reviveZombieTime = 2f;
canDisembowel = false;
// Physics
JUMP_TIME = 0.123f; 
speed = 110.0f; 
maxFallSpeed = -400f;
_jumpForce = 260f;
quicksandChokeCounter = 2f;
// Sound
bypassNewVoicesOnThisBro = false;
pitchShiftAmount = 1f;
// Specials
originalSpecialAmmo = 3;
turnAroundWhileUsingSpecials = true;
specialAttackYIBoost = 0f;
specialAttackXIBoost = 0f;
// Weapon
rumbleAmountPerShot = 0.3f;
fireRate = 0.0334f;
fireDelay = 0f;
breakDoorsOpen = false;
// Other
canWallClimb = true;
canPushBlocks = true;
canLedgeGrapple = false;
canUnFreeze = false;
canBeStrungUp = false;
maxHealth = 1
canCeilingHang = true;
hangGraceTime = 0.3f;
cancelMeleeOnChangeDirection = false;
BroBase.MeleeType meleeType = BroBase.MeleeType.Knife;
knifeClimbStabHeight = 18f;
maxWallClimbYI = 100f;
usePrimaryAvatar = true;
```

### Textures
```
disarmedGunMaterial
gunSprite
sprite
```
Special Icon and Avatar textures can be set in parameters.

# Grenade Names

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

# Projectile Names
```
Default
Bullet
Rambro
Rocket
DrunkRocket
ShotgunAdjusted
ThrowingKnife
ShockWave
Turkey
SachelPack
NoisyCricket
BroboCop
RocketRemote
BulletSeeking
IndianaBrones
Shotgun
Machete
MacheteSpray
Plasma
TimeBro
BroniversalSoldier
KnifeSpray
GrenadeSticky
Sniper
ShotgunFlame
Boomerang
Silence
PredabroCanon
SpearCharged
Spear
Vomit
Sword
RocketBig
Arrow
Stake
SachelPackSmall
DemolitionBomb
Huge
MookMiniGun
RocketHuge
ShellHeavy
BabyDog
SlimeVomit
Airstrike
RocketSeeking
RocketSeekingBig
FireBall
FireBallBombardment
WarlockPortalGuided
ShellMedium
ShellHeavyEvil
```

# Bro-Specific Variables

## Ash Brolliams
```csharp
// Textures
bloodyAvatar
```
## Bro Ceasar
```csharp
miniGunFireDelay = 1.25f;
pushBackForceM = 1f;
```
## Brochete
```csharp
knifeSpeed = 270f;
knifeSpraySpeed = 320f;
knifeSprayCount = 12;
test6Frames = false;
```
## Broden
```csharp
sliceVolume = 0.3f;
maxElectricShocks = 4;
upperCutAnimationRow = 7;
lightningRange = 50;
chainLightningRange = 40;
zapperXOffset = -16f;
zapperYOffset = -12f;
```
## Bro Dredd
```csharp
remoteProjectileSpeed = 90f;
```
## Bro Gummer
```csharp
remoteProjectileSpeed = 800f;
extraFireDelay = 0.3f;
scanningRange = 10f;
specialCooldownDelay = 0.13f
```
## Brominator
```csharp
miniGunFireDelay = 1.25f;
pushBackForceM = 1f;

// Textures
metalBrominator
humanBrominator
metalGunBrominator
humanGunBrominator
brominatorHumanAvatar
brominatorRobotAvatar
```
## Bromando
```csharp
barageCount = 4;
## Bronnar Jensen
```csharp
shootGrenadeSpeedY = 60f;
shootGrenadeSpeedX = 300f;
```
## Brove Heart
```csharp
groundSwordDamage = 10;
enemySwordDamage = 8;
sliceVolume = 0.7f;
wallHitVolume = 0.6f;
```

## Robocop
```csharp
scanningRange = 10f;
chargeTimePerBulletFired = 0.075f;
specialCooldownDelay = 0.13f;
```

## Seth Brondle
```csharp
checkCeilingForHangRadius = 6;

// Textures
teleportInAnimation
teleportOutAnimation
coveredInBloodMaterial
openMouthMaterial
openMouthBloodyMaterial
```