> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Desperabro
- **Preset for JSON:** `"Desperabro"`

## JSON

The preset on its own, with everything at its default:

```json
{
  "special": {
    "preset": "Desperabro"
  }
}
```

Same thing with a few values changed:

```json
{
  "special": {
    "preset": "Desperabro",
    "blindRange": 256,
    "blindDuration": 12,
    "serenadeAutoFinishTime": 6
  }
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `throwSounds`, `attackSounds` and `specialAttackSounds`, which it never plays. The serenade outlasts the special animation and always hides the gun, so `blockMovement` and `deactivateGun` only act during that animation. The fields unique to it are below:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `blindRange` | float | 200 | Distance to either side of the bro, and above and below it, within which enemies are blinded when the serenade ends. Each enemy's own size is added to it. |
| `blindDuration` | float | 9 | Duration in seconds of the blindness applied to affected enemies. |
| `shockwaveRange` | float | 64 | Distance the shockwave released at the end of the serenade travels along the ground. |
| `danceRange` | float | 200 | Horizontal radius within which enemies are forced to dance during the serenade. |
| `danceYRange` | float | 64 | Vertical radius within which enemies are forced to dance during the serenade. |
| `danceDuration` | float | 0.2 | Duration of each forced dance burst applied to nearby enemies. |
| `danceInterval` | float | 0.0334 | Time in seconds between successive dance pulses. |
| `serenadeAutoFinishTime` | float | 4.2 | Time in seconds after which the serenade ends on its own and triggers the shockwave, if you haven't ended it yourself. |
| `guitarSpritePixelWidth` | float | 32 | Pixel step between guitar sprite cells horizontally. It picks the cell without changing the size of the cell drawn. |
| `guitarSpritePixelHeight` | float | 32 | Pixel step between guitar sprite cells vertically. It picks the cell without changing the size of the cell drawn. |
| `guitarSpriteRow` | int | 1 | Sprite sheet row holding the guitar strum animation. |
| `guitarAnimationFrameCount` | int | 27 | Number of frames in the guitar strum animation. |
| `guitarFrameRate` | float | 0.0334 | Seconds between guitar strum animation frames. |
| `special4Sounds` | string[] | sourced from bro | Guitar serenade audio clips played during the special. |

While the serenade plays, the two mariachi bros the special summons also make enemies dance, whatever your bro's `characterPreset` is. Each one makes the enemies within 200 horizontally and 64 vertically of it dance for 0.2 seconds, every 0.0334 seconds, and no field changes those values. That means a `danceRange` below 200, a `danceYRange` below 64, a `danceDuration` below 0.2 or a `danceInterval` above 0.0334 changes nothing near the band.

If your bro's `characterPreset` is `"Desperabro"`, the game animates the guitar itself, so `guitarSpritePixelWidth`, `guitarSpritePixelHeight`, `guitarSpriteRow`, `guitarAnimationFrameCount` and `guitarFrameRate` have no effect. The game also makes the enemies around that bro dance with the band's values, so the `danceRange`, `danceYRange`, `danceDuration` and `danceInterval` values that change nothing near the band change nothing around that bro either.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 5 |
| `animationColumn` | 17 |
| `animationFrameCount` | 8 |
| `frameRate` | 0.0334 |
| `triggerFrame` | 4 |
