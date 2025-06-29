# Glossary of Important Methods

This page provides an overview of commonly overridden methods when creating custom bros, organized by functionality.

## General

### Initialization Methods

#### [`protected override void Awake()`](https://github.com/alexneargarder/Broforce-Docs/wiki/BroBase#unity-lifecycle--setup-methods-awake)

This method is called once when the Bro is created, before Start(). You can use this method for initializing any variables / custom projectiles your bro uses, but generally I prefer to keep most of my initialization in the Start() method.

**Note that your bro's sprite / gunsprite / avatar materials won't be loaded by BroMaker yet when Awake() is called. If you want to store those, in case you wanted to swap to different materials, then you'll want to place that in Start() instead.**

<br>

#### `Start()`
**Unity Lifecycle:** Called once before the first frame update, after all Awake() methods have run. Only called if GameObject is active.

**Purpose:** Initialization that depends on other objects being awake, or setup that needs to happen right before gameplay begins.

**Common Uses:**
- Initializing audio sources and sound systems
- Setting up initial weapon states or randomizing loadouts
- Counting instances of the same bro type for special mechanics
- Setting initial materials and sprites
- Establishing connections to other game objects

**Call Order:** Awake() → Start() → Update()

---

### Update Methods

<br>

#### `Update()`
**Unity Lifecycle:** Called every frame during gameplay.

**Purpose:** Main game loop logic for the bro.

**Common Uses:**
- Managing state transitions and transformations
- Handling special ability states and cooldowns
- Managing held objects or grabbed units
- Checking for input or state changes
- Updating visual effects and particle systems
- Tracking timers and durations

**Performance Note:** Keep Update() lightweight as it runs every frame.


<br>
<br>

#### `LateUpdate()`
**Unity Lifecycle:** Called every frame after all Update() methods have completed.

**Purpose:** Updates that need to happen after all other objects have moved/updated.

**Common Uses:**
- Updating positions of attached or following objects
- Ensuring visual elements stay synchronized with physics
- Applying camera-dependent effects

---

### Cleanup Methods


<br>
<br>

#### `OnDestroy()`
**Unity Lifecycle:** Called when the GameObject is being destroyed.

**Purpose:** Clean up references and persistent effects.

**Common Uses:**
- Updating global counters or shared state
- Destroying spawned objects or summons
- Releasing held units or object references
- Cleaning up visual effects
- Unsubscribing from events


<br>
<br>

#### `RecallBro()`
**Purpose:** Called when the bro is despawned but not destroyed (e.g., switching bros in campaign).

**Common Uses:**
- Similar cleanup to OnDestroy() but for temporary removal
- Releasing units without destroying them

---

### BroMaker Methods


<br>
<br>

#### `PreloadAssets()`
**Purpose:** Load custom sprites and sounds before they're needed.

**When Called:** During mod initialization.

**Common Uses:**
- Loading sprite sheets into arrays
- Loading sound effects
- Preparing custom assets

**Example Pattern:**
```csharp
public static void PreloadAssets()
{
    broSprites = new Sprite[8];
    broSprites[0] = Mod.LoadSprite("sprite1.png");
    // etc...
}
```


<br>
<br>

#### `PrefabSetup()`
**Purpose:** Set up prefab-specific resources after the bro prefab is created.

**Common Uses:**
- Getting audio clip references from vanilla bros
- Setting up component references


<br>
<br>

#### `HarmonyPatches()`
**Purpose:** Apply Harmony patches for this specific bro.

**Common Uses:**
- Patching game methods to add custom behavior
- Modifying vanilla game logic for this bro


<br>
<br>

#### `UIOptions()`
**Purpose:** Create custom UI options for the bro in the mod menu.

**Return Value:** String array of option descriptions, or empty array for no options.

**Common Uses:**
- Toggle options for alternate modes or behaviors
- Custom keybinding options
- Debug options for testing
- Difficulty or gameplay modifiers

---

## Primary Fire

---

### Core Firing Methods

The primary fire system follows this call hierarchy:
1. Player presses fire button → `StartFiring()` called once
2. While holding fire → `RunFiring()` called every frame
3. Player releases fire → `StopFiring()` called once
4. `RunFiring()` typically calls → `UseFire()` when ready to shoot
5. `UseFire()` typically calls → `FireWeapon()` to create projectile


<br>
<br>

#### `StartFiring()`
**Called:** Once when fire button is first pressed.

**Purpose:** Initialize firing state or begin charging.

**Common Patterns:**
- Start charging weapons
- Begin continuous beam or stream effects
- Play startup sounds
- Set firing animation states
- Initialize burst fire counters

**Example:**
```csharp
protected override void StartFiring()
{
    // Quick-fire weapon starts immediately
    this.gunFrame = 1;
    this.gunSprite = 1;
}
```


<br>
<br>

#### `RunFiring()`
**Called:** Every frame while fire button is held.

**Purpose:** Handle continuous firing logic.

**Common Patterns:**
- Charge weapons over time
- Manage burst fire timing and intervals
- Apply continuous damage for beam weapons
- Check if ready to call UseFire()
- Update charging visual effects

**Calls:** Usually calls `UseFire()` when ready to shoot.


<br>
<br>

#### `StopFiring()`
**Called:** Once when fire button is released.

**Purpose:** Clean up firing state.

**Common Uses:**
- Stop continuous effects and beams
- Reset charge states and counters
- Play shutdown or cooldown sounds
- Clean up visual effects


<br>
<br>

#### `ReleaseFire()`
**Called:** When fire button is released (before StopFiring).

**Purpose:** Mark that fire has been released, used by some charging weapons.

**Note:** Used for weapons that need to track button release separately from StopFiring().


<br>
<br>

#### `UseFire()`
**Called By:** `RunFiring()` when ready to shoot.

**Purpose:** Trigger a single shot.

**Default Behavior:** Cancels melee and calls `FireWeapon()`.

**Common Overrides:**
- Check special conditions before firing
- Implement alternate fire modes
- Handle weapon-specific logic


<br>
<br>

#### `FireWeapon(float x, float y, float xSpeed, float ySpeed)`
**Called By:** `UseFire()` to actually create projectiles.

**Parameters:**
- `x, y`: World position to spawn projectile
- `xSpeed, ySpeed`: Initial velocity of projectile

**Purpose:** Create the actual projectile or attack effect.

**Common Patterns:**
- Spawn custom projectiles
- Create special effects and particles
- Trigger alternate attacks instead of projectiles
- Apply recoil or knockback to the bro

---

### Gun Animation and Positioning


<br>
<br>

#### `RunGun()`
**Called:** Every frame to update gun animations.

**Purpose:** Animate the gun sprite during various states.

**Common Uses:**
- Animate muzzle flash
- Show charging animations
- Handle weapon switching animations
- Coordinate with firing states
- Display reload animations


<br>
<br>

#### `SetGunPosition(float xOffset, float yOffset)`
**Called:** To adjust gun sprite position.

**Purpose:** Position the gun sprite relative to the bro.

**Common Patterns:**
- Adjust for different weapon types
- Compensate for animation frames
- Special positioning for unique weapons


<br>
<br>

#### `SetGunSprite(int spriteFrame, int spriteId)`
**Called:** To change the gun's visual appearance.

**Parameters:**
- `spriteFrame`: Frame of animation
- `spriteId`: Which sprite set to use

**Note:** Not commonly overridden; usually gunSprite is set directly.

#### `ActivateGun()` / `DeactivateGun()`
**Purpose:** Show/hide the gun sprite.

**Common Uses:**
- Toggle gun visibility for melee weapons
- Hide gun during special animations
- Switch between weapon and tool sprites

---

## Melee Methods


<br>
<br>

#### `StartCustomMelee()`
**Called:** When melee button is pressed.

**Purpose:** Initialize melee attack based on current state.

**Common Patterns:**
- Check if holding special items to throw
- Different melees based on current form or state
- Set melee type and damage values
- Initialize melee movement and range

**Example:**
```csharp
protected override void StartCustomMelee()
{
    if (holdingSpecialWeapon) {
        // Special weapon melee
        meleeType = MeleeType.Dash;
    } else {
        // Default ranged melee
        meleeType = MeleeType.ThrowingKnife;
    }
}
```


<br>
<br>

#### `SetMeleeType()`
**Called:** Before starting melee to determine type.

**Purpose:** Set the melee type based on current state (standing, jumping, etc.).

**Note:** Override to enable special melee types in different states.


<br>
<br>

#### `AnimateCustomMelee()`
**Called:** Every frame during melee to handle animation.

**Purpose:** Update melee animation frames and trigger damage.

**Common Patterns:**
- Progress through animation frames
- Call PerformCustomMeleeAttack() at damage frame
- Handle different animations for different melee types
- Create visual effects


<br>
<br>

#### `RunCustomMeleeMovement()`
**Called:** Every frame during melee to handle movement.

**Purpose:** Apply movement during melee attacks.

**Common Uses:**
- Dash forward during attacks
- Limit or stop movement
- Apply special physics


<br>
<br>

#### `CancelMelee()`
**Called:** When melee is interrupted.

**Purpose:** Clean up melee state.

**Common Uses:**
- Stop ongoing sound effects
- Reset held units or objects
- Clear melee flags and states
- Cancel visual effects


<br>
<br>

#### `ThrowBackMook()`
**Called:** When throwing enemies.

**Purpose:** Handle special logic when throwing mooks.

**Example Use:** Attach special effects or objects to thrown enemies.

---

## Special Ability Methods

The special ability system typically follows this pattern:
1. Player presses special → `PressSpecial()` called
2. If charging specials → player holds button, releases → `ReleaseSpecial()`
3. When ready → `UseSpecial()` called to consume ammo and trigger effect
4. `AnimateSpecial()` handles the animation


<br>
<br>

#### `PressSpecial()`
**Called:** When special button is first pressed.

**Purpose:** Begin special ability or charging.

**Common Patterns:**
- Set charging flags for held abilities
- Trigger immediate transformation abilities
- Check if special can be used
- Start charging visual effects


<br>
<br>

#### `UseSpecial()`
**Called:** To actually use the special ability.

**Purpose:** Consume special ammo and trigger the effect.

**Common Patterns:**
- Spawn special objects (grenades, traps, vehicles)
- Toggle alternate modes or transformations
- Apply temporary buffs or status effects
- Summon companions or helpers

**Default:** Throws a grenade.


<br>
<br>

#### `AnimateSpecial()`
**Called:** During special ability use for animation.

**Purpose:** Handle special ability animations.

**Common Uses:**
- Throwing animations
- Transformation animations
- Charging effects


<br>
<br>

#### `ReleaseSpecial()`
**Called:** When special button is released (for charging specials).

**Purpose:** Handle release of charged specials.

**Note:** Used for abilities that charge while holding the special button.

#### `SpecialAmmo` (property)
**Type:** Property (get/set)

**Purpose:** Track special ability ammunition.

**Usage:** Override to implement custom ammo systems or infinite specials.

---

## Movement and Physics Methods

---

### Jumping and Air Movement


<br>
<br>

#### `Jump(bool wallJump)`
**Called:** When jump is initiated.

**Parameter:** `wallJump` - true if jumping from a wall.

**Purpose:** Apply jump force and effects.

**Common Overrides:**
- Modify jump force or height
- Cancel other states when jumping
- Add special effects or sounds
- Enable multi-jumps


<br>
<br>

#### `AirJump()`
**Called:** For double jumps or air jumps.

**Purpose:** Handle mid-air jump abilities.

**Note:** Override to add special abilities during air jumps.

#### `AirDashLeft()` / `AirDashRight()`
**Called:** When air dashing in a direction.

**Purpose:** Initialize air dash state.

**Example Use:** Trigger special dash attacks with invulnerability.


<br>
<br>

#### `RunAirDashing()`
**Called:** Every frame during air dash.

**Purpose:** Continue air dash logic.

#### `RunLeftAirDash()` / `RunRightAirDash()`
**Called:** During directional air dashes.

**Purpose:** Apply dash movement and damage.

**Example Use:** Apply damage and effects during directional dashes.


<br>
<br>

#### `ApplyFallingGravity()`
**Called:** Every frame when falling.

**Purpose:** Apply gravity to the bro.

**Common Overrides:**
- Disable gravity for grappling or hanging mechanics
- Modify fall speed for gliding or floating
- Apply special physics during abilities

---

### Ground Movement


<br>
<br>

#### `CalculateMovement()`
**Called:** Every frame to calculate movement.

**Purpose:** Determine movement velocity based on input.

**Common Overrides:**
- Modify movement when in special states
- Limit movement during abilities


<br>
<br>

#### `RunMovement()`
**Called:** Every frame to update position.

**Purpose:** Apply calculated movement and handle physics.

**Common Uses:**
- Update grapple hook positions
- Apply special movement logic

#### `AddSpeedLeft()` / `AddSpeedRight()`
**Called:** To add directional velocity.

**Purpose:** Modify bro's horizontal speed.

**Example Use:** Limit or boost speed during special moves.


<br>
<br>

#### `Land()`
**Called:** When bro touches ground after falling.

**Purpose:** Handle landing effects and state changes.

**Common Overrides:**
- Play landing effects or particles
- Silent landings for stealth mechanics
- Different landing animations for alternate forms
- Reset air abilities on landing

---

## Animation Methods


<br>
<br>

#### `ChangeFrame()`
**Called:** When animation frame needs to update.

**Purpose:** Handle frame-by-frame animation logic.

**Common Uses:**
- Cancel abilities during certain animations
- Update visual elements and sprites
- Prevent animation conflicts
- Sync audio with animation frames


<br>
<br>

#### `SetGestureAnimation(GestureElement gestureElement)`
**Called:** When bro performs gestures (flexing, etc.).

**Purpose:** Handle gesture animations and their side effects.

**Common Overrides:**
- Cancel abilities during gestures
- Release held items or weapons
- Play special gesture animations


<br>
<br>

#### `AnimateInseminationFrames()`
**Called:** For special victory animations.

**Purpose:** Special animation after boss defeats.

**Note:** Rarely overridden, used for special victory animations.


<br>
<br>

#### `AnimateFakeDeath()`
**Called:** For fake death animations.

**Purpose:** Play death animation without actually dying.

**Note:** Used for transformation sequences without actual death.


<br>
<br>

#### `AnimateWallAnticipation()`
**Called:** Before grabbing walls.

**Purpose:** Prepare for wall grab animations.

**Common Use:** Cancel abilities before wall grab.


<br>
<br>

#### `AnimateWallDrag()`
**Called:** While sliding down walls.

**Purpose:** Handle wall sliding animations.

**Note:** Override to enable special actions while wall sliding.


<br>
<br>

#### `CanCheckClimbAlongCeiling()`
**Called:** To check if bro can grab ceilings.

**Purpose:** Enable/disable ceiling climbing.

**Note:** Override to enable ceiling climbing mechanics.


<br>
<br>

#### `AttachToZipline(float x, float y)`
**Called:** When grabbing ziplines.

**Parameters:** Zipline position.

**Purpose:** Handle zipline attachment.

**Common Use:** Cancel abilities, finish animations.


<br>
<br>

#### `StartPilotingUnit()`
**Called:** When entering vehicles.

**Purpose:** Handle vehicle entry.

**Note:** Override to handle special cleanup when entering vehicles.

---

## Damage and Health Methods


<br>
<br>

#### `Damage(int damage, DamageType damageType, float xI, float yI, int direction, MonoBehaviour damageSender, float hitX, float hitY)`
**Called:** When bro takes damage.

**Parameters:**
- `damage`: Amount of damage
- `damageType`: Type of damage 
- `xI, yI`: Knockback force
- `direction`: Direction of damage (-1 or 1)
- `damageSender`: What caused the damage
- `hitX, hitY`: Impact position

**Purpose:** Handle taking damage.

**Common Overrides:**
- Trigger transformations based on damage
- Use held objects as shields
- Apply damage resistance or immunity
- Special reactions to damage types


<br>
<br>

#### `Death(float xI, float yI, DamageObject damage)`
**Called:** When bro dies.

**Parameters:**
- `xI, yI`: Death knockback
- `damage`: What killed the bro

**Purpose:** Handle death and cleanup.

**Common Uses:**
- Special death animations or effects
- Release held objects and references
- Transform instead of dying
- Spawn items on death


<br>
<br>

#### `Gib()`
**Called:** When bro is gibbed (exploded).

**Purpose:** Handle violent death.

**Note:** Override for special gibbing effects or alternate forms.

---

## Input and Control Methods


<br>
<br>

#### `CheckInput()`
**Called:** To process player input.

**Purpose:** Handle custom input processing.

**Example Use:** Detect special input patterns like double-taps.


<br>
<br>

#### `CheckFacingDirection()`
**Called:** To update which direction bro faces.

**Purpose:** Control facing direction.

**Example Use:** Lock facing direction during special moves.


<br>
<br>

#### `PressHighFiveMelee()`
**Called:** When high-five or melee button pressed.

**Purpose:** Handle high-five interactions.

**Common Overrides:**
- Trigger air dash abilities
- Detach from surfaces or grapples
- Special melee interactions

---

## Misc Methods


<br>
<br>

#### `AlertNearbyMooks()`
**Called:** When making noise that alerts enemies.

**Purpose:** Alert enemies to bro's presence.

**Example Use:** Disable alerts during stealth or quiet abilities.

---

*This documentation reflects the methods commonly used in custom bro development. Always refer to the base game's implementation for default behavior.*