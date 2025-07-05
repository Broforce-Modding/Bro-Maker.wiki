# Glossary Improvement Plan

## Project Context

**Bro-Maker** is a mod for the game Broforce that allows players to create custom playable characters called "Bros". The mod provides two methods for creating custom bros:
1. **JSON-only method** - Limited to using existing game assets
2. **Programming method** - Full customization through C# code by extending the `CustomHero` class

This glossary documents the methods that custom bro creators can override when using the programming method. The glossary serves as a reference guide to help modders understand:
- What each overridable method does in the base game
- When these methods are called during gameplay
- Common reasons to override them for custom functionality

The methods come from the inheritance chain: `CustomHero` → `BroBase` → `TestVanDammeAnim` → `Unit`

## Current Issues with AI-Generated Glossary

Based on the feedback, the AI-generated glossary has the following issues:
1. Too focused on specific custom bro implementations rather than base functionality
2. Assumes specific effects from custom bros are what should be discussed
3. Doesn't adequately explain what the base methods actually do
4. Contains errors where it completely misunderstands method purposes based on custom implementations

**Important:** Assume everything in glossary-need-review.md is potentially wrong and needs verification.

## Goals for Improvement

The improved glossary should:
- Focus on the functionality of the base methods
- Provide guidance for the most common use cases
- Help developers understand what each method actually does in the base game
- Avoid being prescriptive about when to override (there are many valid approaches)

## Key Resources

### Custom Bros for Reference
Located in `BroforceMods/`:
- Brostbuster
- Captain Ameribro
- Furibrosa
- Mission Impossibro
- RJBrocready

### Source Code
Located in `Broforce-Docs/Local-Branch1/Source/`:
- **BroBase** - The class that CustomHero inherits from
- **TestVanDammeAnim** - The class that BroBase inherits from

### Documentation (Secondary Reference)
Located in `Broforce-Docs/Local-Branch1/Classes/`:
- AI-generated XML documentation for methods and fields
- Use source code as primary reference, documentation as supplementary

## Improvement Approach

### What to Include for Each Method
1. **What it does** - Clear explanation of the base method's actual functionality
2. **When it's called** - The game flow/lifecycle context  
3. **Why you'd override it** - Integrate use cases naturally into the description
4. **Parameters** - What each parameter represents (if applicable)
5. **Examples** - Code examples from custom bros when helpful (always ask first)

### What to Avoid
- Being prescriptive about when to override
- Assuming specific implementations are the only way
- Getting too detailed about every possible use case
- Using examples without verifying they represent general use cases

## Formatting Guidelines

### Consistent Elements:
- Method signature with link to documentation
- Clear description paragraph explaining base functionality
- Proper spacing with `<br>` tags between methods

### Optional Elements (use as needed):
- **Parameters:** - When method has parameters that need explanation
- **Example:** or **Examples:** - Code snippets that demonstrate common usage
- **Note:** - Important details about behavior or common pitfalls
- **Important Notes:** - For critical information
- Bullet points for listing common use cases

### Example Entries from Good Glossary:

**Simple entry (no extras needed):**
```markdown
#### [`protected override void OnDestroy()`](link)

`OnDestroy()` is called when your bro's GameObject is being destroyed. Override this if you want to clean up any spawned objects that you don't want to remain after your bro's death.
```

**Entry with note:**
```markdown
#### [`protected override void Start()`](link)

`Start()` is called once when the Bro is created, after `Awake()`. You can use this method to set up any additional sprites that your bro uses, custom projectile prefabs, your bro's meleeType (needed if you want to have custom melee functions called), or any other variables that need initializing.

If you want to store your bro's original sprite materials (in case you'd like to swap them later) you should make sure you call base.Start() first, to allow BroMaker to load your sprites.
```

**Entry with examples:**
```markdown
#### [`protected override void Update()`](link)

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

## Process

1. **Verify base functionality** - Check source code to understand what the method actually does
2. **Identify common patterns** - Look at custom bros to see most frequent overrides
3. **Write clear descriptions** - Focus on base behavior, not specific implementations
4. **Ask for clarification** - Stop and ask questions when unsure about:
   - Method purposes
   - Custom bro code
   - Bro-Maker functionality
   - Best practices

## Detailed Implementation Steps

### Step 1: Analyze Current Glossary
1. Open `glossary-need-review.md` in the wiki directory
2. Identify all methods that need revision
3. Create a checklist of methods to review

### Step 2: Research Each Method
For each method in the glossary:

1. **Check base implementation**:
   - Open `Broforce-Docs/Local-Branch1/Source/BroBase.cs`
   - Open `Broforce-Docs/Local-Branch1/Source/TestVanDammeAnim.cs`
   - Find the method implementation
   - Understand what it does by default

2. **Check custom implementations**:
   - Search for the method in these custom bros:
     - `BroforceMods/Brostbuster/`
     - `BroforceMods/Captain Ameribro/`
     - `BroforceMods/Furibrosa/`
     - `BroforceMods/Mission Impossibro/`
     - `BroforceMods/RJBrocready/`
   - Note common patterns of usage

3. **Cross-reference with XML docs** (if needed):
   - Check `Broforce-Docs/Local-Branch1/Classes/` for additional context

### Step 3: Rewrite Method Entry
Using the template, create new entry:
1. Start with what the base method actually does
2. Explain when it's called in the game flow
3. List 2-3 common use cases based on custom bro patterns
4. Document parameters clearly
5. Add any important notes about behavior

### Step 4: Quality Check
- Ensure description matches base game behavior, not custom implementations
- Verify technical accuracy
- Check that it's helpful for someone creating their first custom bro
- Remove any overly specific custom bro examples

## Example Entry Transformation

**Before (AI-generated, potentially wrong):**
```markdown
#### `FireWeapon()`
This method fires projectiles. In Brostbuster it shoots ghost beams that trap enemies.
```

**After (Corrected):**
```markdown
#### [`protected override void FireWeapon(float x, float y, float xSpeed, float ySpeed)`]

`FireWeapon()` creates the actual projectile or attack effect. The parameters provide the spawn position and initial velocity. In the base game, this spawns standard bullets or rockets based on the bro's projectile type. Override this to spawn custom projectiles, create special firing patterns, or implement entirely different attack types.

**Parameters:**
- `x, y` - World position to spawn the projectile (accounts for gun position)
- `xSpeed, ySpeed` - Initial velocity for the projectile

**Note:** Called by `UseFire()` after checking fire rate and ammo.
```

## Files to Work With

### Primary Files:
- **Input:** `Bro-Maker.wiki/glossary-need-review.md` (assume all content needs verification)
- **Output:** Update the same file with corrected content
- **Reference:** `Bro-Maker.wiki/Glossary-of-Important-Methods.md` (for quality/style reference)

### Source Code Files:
- `Broforce-Docs/Local-Branch1/Source/BroBase.cs`
- `Broforce-Docs/Local-Branch1/Source/TestVanDammeAnim.cs`

### Custom Bro Files:
Look for `.cs` files in:
- `BroforceMods/Brostbuster/`
- `BroforceMods/Captain Ameribro/`
- `BroforceMods/Furibrosa/`
- `BroforceMods/Mission Impossibro/`
- `BroforceMods/RJBrocready/`

## Important Reminders

1. **Don't trust the AI-generated content** - Verify everything against source
2. **Focus on base functionality** - What the method does in vanilla Broforce
3. **Keep it practical** - Include use cases that help new modders
4. **Ask questions** - Better to clarify than to guess
5. **Check the good glossary** - Use it as a quality benchmark
6. **Always ask before using examples** - When pulling examples from custom bros, always ask if it's a good representation of general use cases