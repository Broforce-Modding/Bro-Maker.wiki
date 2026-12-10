> This page describes BroMaker 2.7.0, which isn't released yet.

- **Source bro:** Bronnar Jensen
- **Preset for JSON:** `"BronnarJensen"`

## JSON

Minimum configuration, everything at its default:

```json
{
  "special": {
    "preset": "BronnarJensen"
  }
}
```

With an override:

```json
{
  "special": {
    "preset": "BronnarJensen",
    "frameRate": 0.05
  }
}
```

## Fields

[[All common ability options|Common-Ability-Options]] work here except `instantUse`, `animationRow`, `animationColumn`, `deactivateGun`, `throwSounds`, `attackSounds` and `specialAttackSounds`, which have no effect on this preset. Only your bro's own client spawns the car, and on that client the throw ends as soon as the car spawns on `triggerFrame`. Other players see the whole animation. So on your bro's own client, `animationFrameCount`, `frameRate` and `blockMovement` only apply to the frames before the car spawns. The fields unique to this preset are below.

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `pressGunFrame` | int | 4 | Gun sprite frame the gun's recoil counts down from, starting on the same press that starts the throw animation. |
| `throwGunColumn` | int | 5 | Gun sprite column the throw animation counts down from, one column per frame. |
| `throwGunRow` | int | 0 | Gun sprite row used by the throw animation and the recoil. On a bro whose `characterPreset` is `"BronnarJensen"`, the recoil plays on the first gun row whatever this is set to. |

The throw and the recoil after it are drawn from row `throwGunRow` of your bro's own gun sprite sheet, which is row 0 unless you set it. Both show whatever that row holds, so on a sheet laid out like Xebro's, where the first row is his sword swing, the throw shows a sword swing. If your bro has its own gun art, add a row to its sheet for the throw and point `throwGunRow` at it. A copy of its resting cell in columns 0 to `throwGunColumn` is enough.

## Animation defaults

| Field | Default |
|-------|---------|
| `animationFrameCount` | 6 |
| `triggerFrame` | 0 |
