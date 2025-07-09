
---

## Special Methods

The special ability system follows this pattern:
1. Player presses special → `PressSpecial()` called (sets usingSpecial = true)
2. `UseSpecial()` is called to consume ammo and trigger the effect
3. `AnimateSpecial()` handles the animation frames
4. Player releases special → `ReleaseSpecial()` called (rarely used)


<br>

#### [`protected virtual void PressSpecial()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#input--control-methods-pressspecial)

`PressSpecial()` is called when the special button is first pressed. It sets `usingSpecial = true` and resets the animation frame. Override this to start charging abilities, trigger instant effects, or set up special states.


<br>

#### [`protected virtual void UseSpecial()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#special-abilities-methods-usespecial)

`UseSpecial()` consumes special ammo and executes the special ability. It spawns a grenade projectile with different trajectories based on whether you're ducking. Override to implement custom abilities like spawning objects, transforming, or applying buffs.


<br>

#### [`protected virtual void AnimateSpecial()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#animation--sprite-systems-methods-animatespecial)

`AnimateSpecial()` handles the animation for special abilities. It plays throwing animation frames and calls `UseSpecial()` at the appropriate frame. Override this to implement custom special animations or multi-stage abilities.


<br>

#### [`protected virtual void ReleaseSpecial()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#input--control-methods-releasespecial)

`ReleaseSpecial()` is called when the special button is released. This method is rarely used - most specials activate on button press. Override this only for abilities that need to track button hold duration or activate on release.

---

## Animation Methods

#### [`protected virtual void ChangeFrame()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#acid-coverage-system-methods-changeframe)

`ChangeFrame()` is called when the animation frame needs to update based on the current action state. It determines which animation method to call (running, jumping, melee, etc.). Override this to handle custom animation states or frame-specific logic.


<br>

#### [`protected virtual void SetGestureAnimation(GestureElement gestureElement)`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#acid-coverage-system-methods-setgestureanimation)

`SetGestureAnimation()` is called when the bro performs gestures like flexing. Override to handle gesture-specific behavior or cancel ongoing abilities.

**Parameters:**
- `gestureElement` - The gesture being performed


<br>

#### [`protected virtual void AnimateWallAnticipation()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#acid-coverage-system-methods-animatewallanticipation)

`AnimateWallAnticipation()` is called before the bro grabs a wall. Override to cancel abilities or prepare for wall grab animations.


<br>

#### [`protected virtual void AnimateWallDrag()`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#acid-coverage-system-methods-animatewalldrag)

`AnimateWallDrag()` is called while the bro slides down walls. Override to enable special actions or animations during wall slides.


<br>

#### [`public override void AttachToZipline(float x, float y)`](https://github.com/alexneargarder/Broforce-Docs/wiki/TestVanDammeAnim#position--physics-methods-attachtozipline)

`AttachToZipline()` is called when the bro grabs a zipline. Override to handle cleanup or state changes when attaching.

**Parameters:**
- `x, y` - The zipline attachment position