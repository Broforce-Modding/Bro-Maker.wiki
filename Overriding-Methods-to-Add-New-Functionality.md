> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

# Overriding Methods to Add New Functionality

The `CustomHero` class is a subclass of [`BroBase`](https://github.com/alexneargarder/BroforceMods/wiki/Game-Code-Structure#unit-testvandammeanim-and-brobase), so if you create a class which inherits from `CustomHero`, you'll basically be working with all the methods you can see in there.

If you want to add your own custom behavior to a bro, then you'll need to override the `BroBase` / `TestVanDammeAnim` methods. This wiki isn't meant to be a programming tutorial, so if you are unfamiliar with the concept of overriding methods then I would recommend looking for a tutorial elsewhere. The syntax for overriding methods should be something like this:

```csharp
protected override void Awake()
{
    // Your code here
    base.Awake();
}
``` 

If your bro hosts abilities, an override that doesn't call `base` also skips [[the attached abilities' hooks|Abilities-on-Programmed-Bros#overrides-and-base-calls]] for that method.

When you are looking to add a new Primary, Melee, or Special to a character, then I would first recommend trying to find a similar type of ability in the existing Broforce codebase, or in one of the existing custom bros.

### You can read about some of the important methods that you may want to override in your custom bro on the [[glossary page.|Glossary of Important Methods]]