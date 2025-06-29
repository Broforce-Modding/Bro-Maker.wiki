# Glossary of Important Methods

This page provides an overview of commonly overridden methods when creating custom bros, organized by functionality.

## General

### Initialization Methods
- `Awake()`
- `Start()`

### Update Methods
- `Update()`
- `LateUpdate()`

### Cleanup Methods
- `OnDestroy()`
- `RecallBro()`

### BroMaker Methods
- `PreloadAssets()`
- `PrefabSetup()`
- `HarmonyPatches()`
- `UIOptions()`

## Primary Fire

### Core Firing Methods
- `StartFiring()`
- `RunFiring()`
- `StopFiring()`
- `ReleaseFire()`
- `UseFire()`
- `FireWeapon(float x, float y, float xSpeed, float ySpeed)`

### Gun Animation and Positioning
- `RunGun()`
- `SetGunPosition(float xOffset, float yOffset)`
- `SetGunSprite(int spriteFrame, int spriteId)`
- `ActivateGun()`
- `DeactivateGun()`

## Melee Methods

- `StartCustomMelee()`
- `SetMeleeType()`
- `AnimateCustomMelee()`
- `RunCustomMeleeMovement()`
- `CancelMelee()`
- `ThrowBackMook()`

## Special Ability Methods

- `PressSpecial()`
- `UseSpecial()`
- `AnimateSpecial()`
- `ReleaseSpecial()`
- `SpecialAmmo` (property)

## Movement and Physics Methods

### Jumping and Air Movement
- `Jump(bool wallJump)`
- `AirJump()`
- `AirDashLeft()`
- `AirDashRight()`
- `RunAirDashing()`
- `RunLeftAirDash()`
- `RunRightAirDash()`
- `ApplyFallingGravity()`

### Ground Movement
- `CalculateMovement()`
- `RunMovement()`
- `AddSpeedLeft()`
- `AddSpeedRight()`
- `Land()`

## Animation Methods

- `ChangeFrame()`
- `SetGestureAnimation(GestureElement gestureElement)`
- `AnimateInseminationFrames()`
- `AnimateFakeDeath()`
- `AnimateWallAnticipation()`
- `AnimateWallDrag()`
- `CanCheckClimbAlongCeiling()`
- `AttachToZipline(float x, float y)`
- `StartPilotingUnit()`

## Damage and Health Methods

- `Damage(int damage, DamageType damageType, float xI, float yI, int direction, MonoBehaviour damageSender, float hitX, float hitY)`
- `Death(float xI, float yI, DamageObject damage)`
- `Gib()`

## Input and Control Methods

- `CheckInput()`
- `CheckFacingDirection()`
- `PressHighFiveMelee()`

## Misc Methods

- `AlertNearbyMooks()`

---

*Note: This is a work-in-progress document. Detailed descriptions and usage examples for each method will be added.*