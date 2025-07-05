# Glossary of Important Methods

This page provides an overview of commonly overridden methods when creating custom bros, organized by functionality.

## Table of Contents
- [General](#general)
  - [Unity Methods](#unity-methods)
  - [BroMaker Methods](#bromaker-methods)
- [Primary Methods](#primary-methods)
  - [Core Firing Methods](#core-firing-methods)
  - [Gun Animation and Positioning](#gun-animation-and-positioning)
- [Melee Methods](#melee-methods)
- [Special Methods](#special-methods)
- [Movement and Physics Methods](#movement-and-physics-methods)
  - [Jumping and Air Movement](#jumping-and-air-movement)
  - [Ground Movement](#ground-movement)
- [Animation Methods](#animation-methods)
- [Damage and Health Methods](#damage-and-health-methods)
- [Input and Control Methods](#input-and-control-methods)
- [Misc Methods](#misc-methods)

---

## General

### Unity Methods

#### [`protected override void Awake()`](https://github.com/alexneargarder/Broforce-Docs/wiki/BroBase#unity-lifecycle--setup-methods-awake)

`Awake()` is called once when the Bro is created, before `Start()`. You can use this method for initializing any variables / custom projectiles your bro uses, but generally I prefer to keep most of my initialization in the Start() method.

**Note that your bro's sprite / gunsprite / avatar materials won't be loaded by BroMaker yet when `Awake()` is called. If you want to store those, in case you wanted to swap to different materials, then you'll want to place that in `Start()` instead.**

<br>

#### [`protected override void Start()`](https://github.com/alexneargarder/Broforce-Docs/wiki/BroBase#unity-lifecycle--setup-methods-start)

`Start()` is called once when the Bro is created, after `Awake()`. You can use this method to set up any additional sprites that your bro uses, [[custom projectile prefabs|Creating Custom Projectiles]], your bro's meleeType (needed if you want to have custom melee methods called), or any other variables that need initializing. 

If you want to store your bro's original sprite materials (in case you'd like to swap them later) you should make sure you call base.Start() first, to allow BroMaker to load your sprites.

<br>

#### [`protected override void Update()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#unity-lifecycle--setup-methods-update)

`Update()` runs every frame during gameplay. You can use this method to handle ongoing logic, timers, and any mechanics that need constant updating.

**Examples:**

You might use it to track if a custom keybinding you have set is pressed:
```csharp
// Switch Weapon Pressed
if ( playerNum >= 0 && playerNum < 4 && switchWeaponKey.IsDown( playerNum ) )
{
    StartSwitchingWeapon();
}
```

Or you can use it to countdown any cooldowns / timers you have set:
```csharp
// Count down to becoming sober
if ( this.drunk )
{
    this.drunkCounter -= this.t;
    // If drunk counter has run out, try to start becoming sober animation
    if ( this.drunkCounter <= 0 )
    {
        this.TryToBecomeSober();
    }
}
```

<br>

#### [`protected override void OnDestroy()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#unity-lifecycle--setup-methods-ondestroy)

`OnDestroy()` is called when your bro's GameObject is being destroyed. Override this if you want to clean up any spawned objects that you don't want to remain after your bro's death. 

---

### BroMaker Methods

#### `public override void PreloadAssets()`

`PreloadAssets()` is a BroMaker method that runs when the game starts up and the mod is being loaded. Use this to load custom sprites and sounds to avoid lag spikes when spawning in custom bros later.

**Note:** 

The sprite, gunSprite, SpecialIcons, Avatar, cutscene sprites, and cutscene sounds that you have set in your bro's JSON file are automatically loaded, so you don't need to load them here. But they are cached, so it won't really be a problem if you do.

**Example:**

```csharp
public override void PreloadAssets()
{
    string directoryPath = Path.GetDirectoryName( Assembly.GetExecutingAssembly().Location );
    CustomHero.PreloadSprites( directoryPath, new List<string> { "spriteStealth.png", "gunSpriteStealth.png", "avatar.png", "avatarStealth.png" } );
    CustomHero.PreloadSprites( Path.Combine( directoryPath, "projectiles" ), new List<string> { "TranqDart.png", "Explosive.png", "ExplosiveGum.png" } );

    directoryPath = Path.Combine( directoryPath, "sounds" );
    CustomHero.PreloadSounds( directoryPath, new List<string> { "gun1.wav", "gun2.wav", "gun3.wav", "gun4.wav", "gun5.wav", "gun6.wav", "gun7.wav", "Click_Metal1.wav", "Click_Metal2.wav", "Click_Metal3.wav", "Click_Metal5.wav", "Click_Metal6.wav" } );
}
```

<br>

#### `public override void PrefabSetup()`

`PrefabSetup()` is called when BroMaker creates your bro's prefab. This is only called once when your bro spawns for the first time, but after that BroMaker will use the cached prefab instead. So you can use this method to load assets once so you don't have to load them every time your bro spawns.

**Example:**

```csharp
public override void PrefabSetup()
{
    // Make sure you include this
    base.PrefabSetup();

    // Load Audio
    string soundPath = Path.Combine( directoryPath, "sounds" );
    this.crossbowSounds = new AudioClip[4];
    this.crossbowSounds[0] = ResourcesController.GetAudioClip( soundPath, "crossbowShot1.wav" );
    this.crossbowSounds[1] = ResourcesController.GetAudioClip( soundPath, "crossbowShot2.wav" );
    this.crossbowSounds[2] = ResourcesController.GetAudioClip( soundPath, "crossbowShot3.wav" );
    this.crossbowSounds[3] = ResourcesController.GetAudioClip( soundPath, "crossbowShot4.wav" );
}
```

**Important Notes:**

You need to make sure to include a call to `base.PrefabSetup()`, because this method handles some initialization as well. 

The base method also stores the path to your bro's directory in the `this.directoryPath` variable, so you can use it for loading assets.

Any assets that you load here need to be assigned to public variables, otherwise Unity will ignore them when instantiating GameObjects using the prefab, which means they'll be null when your bro actually spawns. Another option to get around this is to use the [`SerializeField`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/SerializeField.html) attribute.

<br>

#### `public override void HarmonyPatches(Harmony harmony)`

`HarmonyPatches()` lets you apply harmony patches to your bro. Most bro's probably won't need to use any harmony patches, but if you want to create an effect that modifies the behavior of enemies then it can be useful. For example, Brostbuster's ghost trap and Furibrosa's grab both use them.

**Parameters:**
- `harmony` - Harmony instance

**Example:**
```csharp
public override void HarmonyPatches( Harmony harmony )
{
    Assembly assembly = Assembly.GetExecutingAssembly();
    harmony.PatchAll( assembly );
}
```

<br>

#### `public override void UIOptions()`

`UIOptions()` allows you to add custom options to the BroMaker menu for your bro. You can see [this page](https://github.com/newman55/unity-mod-manager/wiki/How-to-render-mod-options) for information on the different methods you have available.

**Example:**
```csharp
public override void UIOptions()
{
    GUILayout.Space( 10 );
    // Only display tooltip if it's currently unset (otherwise we'll display BroMaker's tooltips
    switchWeaponKey.OnGUI( out _, (GUI.tooltip == string.Empty) );
    GUILayout.Space( 10 );

    if ( doubleTapSwitch != ( doubleTapSwitch = GUILayout.Toggle( doubleTapSwitch, "Double Tap Down to Switch Weapons" ) ) )
    {
        // Settings changed, update json
        this.SaveSettings();
    }
}
```

**Note:**

A new instance of your bro is created to dispay these options, so it will be a different object from your actual bro in-game. Therefore you'll need to use static variables to have the variables set by your menu options available to your actual bro in-game.

If you'd like to have the options in this menu saved between game sessions, you can use the [[[SaveableSetting]|FAQ-&-Common-Issues#how-do-i-save-settings-between-game-sessions]] attribute.

---

## Primary Methods

### Core Firing Methods

The primary fire system follows this call hierarchy:
1. Player presses fire button → `StartFiring()` called once. Sets `fireCounter` to `fireRate` if `fireRate` < 0.3f
2. `Update()` → calls `RunFiring()` which checks if you're holding fire, and if so, increments `fireCounter`
3. `RunFiring()` calls → `UseFire()` when `fireCounter >= fireRate`
4. `UseFire()` calls → `FireWeapon()` to spawn a projectile or deal damage
5. Player releases fire → `StopFiring()` and `ReleaseFire()` are called

Additionally:
- `RunGun()` runs every `Update()` to handle gun sprite animations
- `RunGun()` calls → `SetGunSprite()` to change the gun sprite frame
- `SetGunPosition()` is usually called each frame to position the gun sprite

<br>

#### [`protected override void StartFiring()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#combat--damage-methods-startfiring)

`StartFiring()` is called once when the fire button is first pressed. It sets `fireCounter` to `fireRate` if `fireRate` < 0.3f, otherwise sets it to 0. This basically means that if the fireRate is fairly quick, you'll instantly fire as soon as you press fire, but if it's longer then it'll have to charge up before you get your first shot. You can override this to reset any additional firing variables you've created or start playing a continuous sound effect.

<br>

#### [`protected virtual void RunFiring()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#combat--damage-methods-runfiring)

`RunFiring()` is called every update while the fire button is held. It increments `fireCounter` by `this.t`, which is the amount of time that has passed between the last update and the current one, and calls `UseFire()` when `fireCounter >= fireRate`. You can override this if you want to have your own custom logic for the firing timing, or if you wanted to have a continuous fire effect.

<br>

#### [`protected virtual void StopFiring()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#combat--damage-methods-stopfiring)

`StopFiring()` is called when the fire button is released. You can override this to stop continuous firing effects, release charged shots, or clean up firing states.

<br>

#### [`protected virtual void ReleaseFire()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#input--control-methods-releasefire)

`ReleaseFire()` is called when the fire button is released. The only difference between this and `StopFiring()` is that `StopFiring()` is not called if your bro is dead, frozen, or impaled, whereas `ReleaseFire()` doesn't have these checks.

<br>

#### [`protected virtual void UseFire()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#combat--damage-methods-usefire)

`UseFire()` is called to perform an attack. It cancels any active melee, calls `FireWeapon()` to actually spawn the projectile or deal damage, and calls `PlayAttackSound()`. 

**Examples:**
You can override this if you'd like to adjust the position that your projectiles spawn depending on your bro's state:
```csharp
protected override void UseFire()
{
    if ( this.doingMelee )
    {
        this.CancelMelee();
    }
    float num = base.transform.localScale.x;
    if ( !base.IsMine && base.Syncronize )
    {
        num = (float)this.syncedDirection;
    }
    if ( Connect.IsOffline )
    {
        this.syncedDirection = (int)base.transform.localScale.x;
    }

    // Fire while on zipline / hanging
    if ( this.IsHangingOneArmed() )
    {
        this.FireWeapon( base.X + num * 4f, base.Y + 5f, num * bulletSpeed, 0 );
    }
    // Fire while on grapple
    else if ( this.grappleAttached || this.exitingGrapple )
    {
        this.FireWeapon( base.X + num * 14f, base.Y + 10f, num * bulletSpeed, 0 );
    }
    // Fire while wall dragging
    else if ( this.WallDrag )
    {
        num *= -1;
        this.FireWeapon( base.X + num * 14f, base.Y + 10f, num * bulletSpeed, 0 );
    }
    // Stealth fire
    else if ( stealthActive )
    {
        this.FireWeapon( base.X + num * 12f, base.Y + 10f, num * bulletSpeed, 0 );
    }
    // Normal fire ducking
    else if ( this.ducking )
    {
        this.FireWeapon( base.X + num * 14f, base.Y + 7f, num * bulletSpeed, 0 );
    }
    // Normal fire
    else
    {
        this.FireWeapon( base.X + num * 12f, base.Y + 10f, num * bulletSpeed, 0 );
    }

    if ( !this.stealthActive )
    {
        Map.DisturbWildLife( base.X, base.Y, 60f, base.playerNum );
    }

    this.fireCooldown = this.fireRate - 0.12f;
}
```

Or you could use it to change the projectile / attack spawned depending on your character's state:
```csharp
protected override void UseFire()
{
    if ( !theThing )
    {
        if ( this.burstCooldown <= 0f )
        {
            this.FireWeapon( base.X + base.transform.localScale.x * 11f, base.Y + 10f, base.transform.localScale.x * 180f + this.xI, UnityEngine.Random.value * 30 - 15f );
            this.FireWeapon( base.X + base.transform.localScale.x * 11f, base.Y + 11f, base.transform.localScale.x * 210f + this.xI, UnityEngine.Random.value * 40f - 20f );
            --this.burstCount;
            if ( this.burstCount <= 0 )
            {
                this.fireRate = originalFirerate;
                this.burstCooldown = UnityEngine.Random.Range( 0.5f, 2f );
            }
        }
        else
        {
            this.FireWeapon( base.X + base.transform.localScale.x * 11f, base.Y + 10f, base.transform.localScale.x * 30f + this.xI, UnityEngine.Random.value * 20f - 15f );
            this.FireWeapon( base.X + base.transform.localScale.x * 11f, base.Y + 11f, base.transform.localScale.x * 40f + this.xI, UnityEngine.Random.value * 30f - 20f );
        }
        Map.DisturbWildLife( base.X, base.Y, 60f, base.playerNum );
    }
    else
    {
        this.ThingUseFire();
    }
}
```

**Note:** 

Called automatically by `RunFiring()` when `fireCounter >= fireRate`.

Some of the things that you could change in this method could also be done in `FireWeapon()` instead, it's up to you how you'd like to organize your code.

<br>

#### [`protected virtual void FireWeapon(float x, float y, float xSpeed, float ySpeed)`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#combat--damage-methods-fireweapon)

`FireWeapon()` is called to create the projectile for your bro's primary attack. It sets `gunFrame` to the correct frame on your spritesheet for your gun's firing animation, creates a muzzle flash effect, and spawns the projectile. You can override this to spawn custom projectiles, implement non-projectile attacks, or vary the projectile you're spawning based on your bro's state.

**Parameters:**
- `x, y` - World position to spawn the projectile
- `xSpeed, ySpeed` - Initial velocity (base uses 400 horizontal, random -20 to 20 vertical)

**Example:**
```csharp
protected override void FireWeapon( float x, float y, float xSpeed, float ySpeed )
{
    // Fire crossbow
    if ( this.currentState == PrimaryState.Crossbow )
    {
        // Fire explosive bolt
        if ( this.charged )
        {
            x = base.X + base.transform.localScale.x * 8f;
            y = base.Y + 8f;
            xSpeed = base.transform.localScale.x * 500 + ( this.xI / 2 );
            ySpeed = 0;
            this.gunFrame = 3;
            this.SetGunSprite( this.gunFrame, 0 );
            this.TriggerBroFireEvent();
            EffectsController.CreateMuzzleFlashEffect( x, y, -25f, xSpeed * 0.15f, ySpeed, base.transform );
            Bolt firedBolt = ProjectileController.SpawnProjectileLocally( explosiveBoltPrefab, this, x, y, xSpeed, ySpeed, base.playerNum ) as Bolt;

        }
        // Fire normal bolt
        else
        {
            x = base.X + base.transform.localScale.x * 8f;
            y = base.Y + 8f;
            xSpeed = base.transform.localScale.x * 400 + ( this.xI / 2 );
            ySpeed = 0;
            this.gunFrame = 3;
            this.SetGunSprite( this.gunFrame, 0 );
            this.TriggerBroFireEvent();
            EffectsController.CreateMuzzleFlashEffect( x, y, -25f, xSpeed * 0.15f, ySpeed, base.transform );
            Bolt firedBolt = ProjectileController.SpawnProjectileLocally( boltPrefab, this, x, y, xSpeed, ySpeed, base.playerNum ) as Bolt;
        }
        this.PlayCrossbowSound( base.transform.position );
        this.fireDelay = crossbowDelay;
    }
    else if ( this.currentState == PrimaryState.FlareGun )
    {
        Projectile flare = null;
        if ( this.attachedToZipline == null )
        {
            x = base.X + base.transform.localScale.x * 12f;
            y = base.Y + 8f;
            xSpeed = base.transform.localScale.x * 450;
            ySpeed = UnityEngine.Random.Range( 15, 50 );
            EffectsController.CreateMuzzleFlashEffect( x, y, -25f, xSpeed * 0.15f, ySpeed, base.transform );
            flare = ProjectileController.SpawnProjectileLocally( flarePrefab, this, x, y, xSpeed, ySpeed, base.playerNum );
        }
        // Move position of shot if attached to a zipline
        else
        {
            x = base.X + base.transform.localScale.x * 4f;
            y = base.Y + 8f;
            xSpeed = base.transform.localScale.x * 450;
            ySpeed = UnityEngine.Random.Range( 15, 50 );
            EffectsController.CreateMuzzleFlashEffect( x, y, -25f, xSpeed * 0.15f, ySpeed, base.transform );
            flare = ProjectileController.SpawnProjectileLocally( flarePrefab, this, x, y, xSpeed, ySpeed, base.playerNum );
        }
        this.gunFrame = 3;
        this.PlayFlareSound( base.transform.position );
        this.fireDelay = flaregunDelay;
    }
}
```

---

### Gun Animation and Positioning

#### [`protected virtual void RunGun()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#animation--sprite-systems-methods-rungun)

`RunGun()` is called every update to handle gun sprite animations. It decrements `gunFrame` over time when > 0, calling `SetGunSprite()` to update the sprite. You can override this to change any aspect of how your gun sprite is displayed.

**Example:**

You could use it to create new animations (as long as they're on your bro's gun sprite):
```csharp
protected override void RunGun()
{
    // Placing explosives
    if ( this.stealthActive && this.currentExplosives.Count < MaxExplosives )
    {
        if ( this.gunFrame > 0 )
        {
            this.gunCounter += this.t;
            if ( this.gunCounter > 0.0334f )
            {
                this.gunCounter -= 0.0334f;
                this.gunFrame--;
                this.SetGunSprite( this.gunFrame, 0 );
            }
        }
        else
        {
            this.SetGunSprite( 0, 0 );
        }
    }
    else
    {
        // Normal animation
    }
}
```

```csharp
protected override void RunGun()
{
    // Other code

    // Animate flaregun
    else if ( this.currentState == PrimaryState.FlareGun )
    {
        if ( this.gunFrame > 0 )
        {
            this.gunCounter += this.t;
            if ( this.gunCounter > 0.0334f )
            {
                this.gunCounter -= 0.0334f;
                --this.gunFrame;
            }
        }
        this.SetGunSprite( this.gunFrame, 0 );
    }
    // Animate switching
    else
    {
        this.gunCounter += this.t;
        if ( this.gunCounter > 0.07f )
        {
            this.gunCounter -= 0.07f;
            ++this.gunFrame;

            if ( this.gunFrame == 3 )
            {
                this.PlaySwapSound( base.transform.position );
            }
        }

        if ( this.gunFrame > 5 )
        {
            this.SwitchWeapon();
        }
        else
        {
            this.SetGunSprite( 25 + this.gunFrame, 0 );
        }
    }
}
```

<br>

#### [`protected virtual void SetGunSprite(int spriteFrame, int spriteRow)`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#animation--sprite-systems-methods-setgunsprite)

`SetGunSprite()` updates the current frame of the gun sprite. It checks if you're hanging from a zipline, and if so uses the `gunSpriteHangingFrame` to offset the current frame to the one-handed animations on your gun sprite instead. You may need to change `gunSpriteHangingFrame` to a different value depending on where you have these animations on your sprite sheet. It defaults to 6.

In most cases you won't need to override this method, and it's generally a good idea to use it rather than calling `SetLowerLeftPixel()` on gunSprite manually like so:
```csharp
this.gunSprite.SetLowerLeftPixel((float)(this.gunSpritePixelWidth * spriteFrame), (float)(this.gunSpritePixelHeight * (1 + spriteRow)));
```
because `SetGunSprite()` has the additional handling for checking if you're on a zipline built-in.

**Parameters:**
- `spriteFrame` - Horizontal frame index on the gun sprite sheet (starts from 0)
- `spriteRow` - Vertical row index on the gun sprite sheet (starts from 0)

<br>

#### [`public override void ActivateGun()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#helper--utility-methods-activategun) / [`DeactivateGun()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#helper--utility-methods-deactivategun)

`ActivateGun()` and `DeactivateGun()` control whether the gun sprite is currently visible. Usually you won't need to override these, you can just call them as needed to show / hide the gun sprite, but you may want to override them if you want to ensure the gun sprite isn't activated / deactived during any new animations you've created.

<br>

#### [`protected override void SetGunPosition(float xOffset, float yOffset)`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#helper--utility-methods-setgunposition)

`SetGunPosition()` positions the gun sprite relative to your bro. You shouldn't need to override this or call it generally. If you want to adjust the values for the offset, you can use the [[`GunSpriteOffset` parameter|Parameters]] rather than overriding the method.

**Parameters:**
- `xOffset, yOffset` - Offset relative to your bro
