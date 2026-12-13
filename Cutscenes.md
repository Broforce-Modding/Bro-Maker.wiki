> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

# Variables

| Variable Name             | Type    | Purpose                                                                                               | Default Value     |
|---------------------------|---------|-------------------------------------------------------------------------------------------------------|-------------------|
| heading                   | String  | Usually contains the character's name                                                                 | ???               |
| subtitle1                 | String  | Contains the text below the character's name                                                          | Joins the Battle! |
| headingScale              | float   | Determines how large the heading will be.                                                             | 0.15              |
| subtitleScale             | float   | Determines how large the subtitle will be.                                                            | 0.10              |
| playCutsceneOnFirstSpawn  | bool    | Determines whether the cutscene will automatically play the first time you spawn as this character.   | false             |
| spritePath                | String  | Path to the image file that is displayed in the cutscene.                                             | Empty             |
| spriteSize                | Vector2 | Controls the scaling of the sprite.                                                                   | 0                 |
| spriteRect                | Rect    | Defines the region of the sprite image to display. See [Positioning Sprites](#positioning-sprites) below. | 0                 |
| spriteOffset              | Vector2 | Offsets the sprite position in the cutscene. See [Positioning Sprites](#positioning-sprites) below.   | 0                 |
| spriteMenuOffset          | Vector2 | Offsets the sprite position when displayed in the custom bro detail menu.                             | 0                 |
| isAnimated                | bool    | Plays the sprite as an animation, using `spriteAnimRateFramesWidth`.                                  | false             |
| spriteAnimRateFramesWidth | Vector3 | Seconds per frame, frame count and frame step of the animated sprite, set as `FrameRate`, `TotalFrames` and `FrameWidth`. With `FrameWidth` set, the first frame is the `spriteRect` region, and each frame after it starts `FrameWidth` pixels to the right of the one before, on the same row. Without `FrameWidth`, the frames step by `spriteRect`'s width. | 0                 |
| barkPath                  | String  | Path to the sound clip that is played to announce the character. Needs to be in .wav format.          | Empty             |
| fanfarePath               | String  | Path to the music that is played when announcing the character. Needs to be in .wav format.           | Empty             |
| anim                      | String  | Controls how the sprite and text move during the cutscene. The default should be fine for most cases. | Empty             |
| playDefaultFanfare        | bool    | Controls whether the default bro unlock music is played or not.                                       | true              |

## Example
```json
{
  "cutscene": {
    "heading": "Captain Ameribro",
    "subtitle1": "Joins the Battle!",
    "headingScale": 0.14,
    "spriteSize":
    {
      "x": 1,
      "y": 1
    },
    "spriteOffset":
    {
      "x": 10,
      "y": -5
    },
    "spritePath": "captainAmeribroCutscene.png",
    "anim": "Intro_Bro_Brominator",
    "playCutsceneOnFirstSpawn": true
  },
}
```

## Positioning Sprites

The recommended way to position your cutscene sprite is with `spriteOffset`. Positive x moves the sprite to the right, negative x moves it to the left. Positive y moves it up, negative y moves it down.

If your sprite also appears in a weird position in the custom bro detail menu, which shows when you go to the Custom Bros menu from the Main Menu and click on your bro there, you can use `spriteMenuOffset` to adjust it separately.

`spriteRect`'s width and height values define the dimensions of the sprite region to display from the source image. Its x is the region's left edge and its y is the region's bottom edge, both in pixels from the image's top left, so a 256-pixel-high region on the image's top row has a y of 256.

## Cutscene Variants

Just like bro [[parameters|Parameters#parameter-variants]], cutscenes support variants that correspond to your bro's visual variants. When a bro spawns with a specific variant index, the matching cutscene variant will be used. There are two ways to implement cutscene variants:

### Method 1: Simple Sprite Variants (variantSprites)

Use this method when you only need to change the cutscene sprite for each variant while keeping all other properties the same:

```json
{
  "cutscene": {
    "heading": "Brostbuster",
    "subtitle1": "Joins the Battle!",
    "headingScale": 0.14,
    "spritePath": "cutscene.png",
    "variantSprites": [
      "variants/cutscene_venkman.png",
      "variants/cutscene_spengler.png",
      "variants/cutscene_zeddemore.png"
    ],
    "spriteRect": {
      "x": 16,
      "y": 256,
      "width": 256,
      "height": 256
    },
    "anim": "Intro_Bro_Rambro",
    "playCutsceneOnFirstSpawn": true
  }
}
```

In this example:
- `spritePath` becomes variant index 0
- Each entry in `variantSprites` becomes subsequent indices (1, 2, 3)
- All other properties (heading, animation, etc.) remain the same for all variants

### Method 2: Complete Cutscene Arrays

Use this method when you need full control over each variant's cutscene properties:

```json
{
  "cutscene": [
    {
      "heading": "R.J. Brocready",
      "subtitle1": "Joins the Battle!",
      "spritePath": "cutscene.png",
      "headingScale": 0.14,
      "anim": "Intro_Bro_Rambro",
    },
    {
      "heading": "The Thing",
      "subtitle1": "Reveals Itself!",
      "spritePath": "thing_cutscene.png",
      "headingScale": 0.16,
      "anim": "Intro_Bro_Brominator",
    }
  ]
}
```

This allows you to customize every aspect of each variant's cutscene.

The cutscene at index 0 corresponds to bro variant 0, index 1 to variant 1, and so on.

## Possible Values for anim

```csharp
Intro_Bro_Rambro
Intro_Bro_Brommando
Intro_Bro_BABroracus
Intro_Bro_BrodellWalker
Intro_Bro_Brade
Intro_Bro_McBrover
Intro_Bro_BroInBlack
Intro_Bro_Brobocop
Intro_Bro_BroDredd
Intro_Bro_BroHard
Intro_Bro_Snake
Intro_Bro_Brominator
Intro_Bro_IndianaBrones
Intro_Bro_AshBrolliams
Intro_Bro_MrAnderbro
Intro_Bro_BoondockBros
Intro_Bro_Brochete
Intro_Bro_Bronan
Intro_Bro_EllenRipbro
Intro_Bro_CherryBroling
Intro_Bro_TimeBro
Intro_Bro_ColJamesBroddock
Intro_Bro_BroniversalSoldier
Intro_Bro_Brode
Intro_Bro_BroMax
Intro_Bro_DoubleBroSeven
Intro_Bro_Brodator
Intro_Bro_Brofessional
Intro_Bro_SethBrondle
Intro_Bro_BroHeart
Intro_Bro_Brocketeer
Intro_Bro_TankBro
Intro_Bro_Broden
Intro_Bro_Brolander
Intro_Bro_BroLee
Intro_Bro_DirtyBrory
Intro_Bro_Brommando
Intro_Bro_Xebro
Intro_Bro_ScorpionBro
Intro_Bro_Broffy
Intro_Bro_Desperabro
Intro_Bro_BroGummer
Intro_Bro_ChevBrolios
Intro_Bro_DemolitionBro
```