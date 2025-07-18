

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