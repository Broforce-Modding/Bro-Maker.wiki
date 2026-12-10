> This page describes BroMaker 2.7.0, which isn't released yet.

Hold jump while falling to deploy a glider. You steer it with up and down while you're in the air. An airdash closes the glider, and the glider can't open during a dash. Both hold for the bro's own airdash and for an [[airdash passive|Airdash-Passive]], whether that passive comes before or after this one in `passives`.

- **Source bro:** Snake Broskin
- **Preset for JSON:** `"SnakeBroskin"`

## JSON

Minimum configuration, all defaults:

```json
{
  "passives": [
    {
      "preset": "SnakeBroskin"
    }
  ]
}
```

With a couple of overrides:

```json
{
  "passives": [
    {
      "preset": "SnakeBroskin",
      "gliderTerminalVelocity": 500,
      "pitchRate": 240
    }
  ]
}
```

## Fields

This preset supports [[all common ability options|Common-Ability-Options]] except `frameRate`, which does nothing here because the frame shown follows the glide angle. The `animationFrameCount` glide frames run leftward from `animationColumn`. These fields are specific to this preset:

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `gliderTerminalVelocity` | float | 400 | Top speed of the glide vector. A value of 0 or below is replaced with 400 and a warning is logged. |
| `dragCoefficient` | float | 0.5 | How fast the glide speed decays. Each frame scales it by one minus this times the frame's length in seconds. |
| `pitchRate` | float | 180 | How fast the glide vector turns when the bro pitches up or down, in degrees per second. |
| `gliderSound` | string | sourced from bro | Looping sound played while gliding. Its pitch and volume rise with speed. |
| `activateSounds` | string[] | sourced from bro | Sounds played when the glider deploys. |
| `deactivateSounds` | string[] | sourced from bro | Sounds played when the glider is put away. |

With the glider open, a bro whose `characterPreset` is `"BroshipTrooper"` climbs higher and stays in the air longer than it would without the glider when it uses its own jetpack special. The same goes for a bro whose `characterPreset` is `"ScorpionBro"` when it fires its own arrows downward.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationRow` | 10 |
| `animationColumn` | 18 |
| `animationFrameCount` | 19 |

The glide frames are taken from the bro's own body sheet, at row 10, columns 0 to 18. Which frame shows depends on the glide angle, so if your sheet has no art there you'll see the wrong frames unless you override these fields.

## Conflicts

This passive [[conflicts with some passives and base bros|Passive-Presets#conflicts]].
