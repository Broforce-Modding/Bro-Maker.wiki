> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

Welcome to the BroMaker Wiki!

This wiki aims to explain how to make a custom Bro through the mod BroMaker.

# Requirements

* The mod [BroMaker](https://thunderstore.io/c/broforce/p/BroMaker/BroMaker/)
* [RocketLib](https://thunderstore.io/c/broforce/p/RocketLib/RocketLib/)
* [Unity Mod Manager](https://thunderstore.io/c/broforce/p/UMM/UMM/) (install via [r2modman](https://thunderstore.io/c/broforce/p/ebkr/r2modman/))
* A PC

# The Two Methods for Creating Bros

Custom Bros can either be created entirely in JSON, or via a combination of JSON and programming. 

If you choose to [[create a bro via only JSON|Creating a Bro Via a JSON File]], your bro can use any vanilla primary attack and the vanilla [[specials, melees and passives|Specials-&-Melees]] BroMaker has presets for. Fully custom abilities require [[programming|Creating a Bro Via Programming]], but a JSON bro can use [[ones another mod adds|Specials-&-Melees#presets-from-mods]].

If you choose to [[create a bro via programming|Creating a Bro Via Programming]], anything is possible. **This is the method I would recommend as long as you have some programming experience.**

Both methods still require a [[mod file|Creating a Mod File]] to function.

# Making Your Bro

1. Set up your tools. A JSON bro needs the requirements above. For a C# bro, [set up a development environment](https://github.com/alexneargarder/BroforceMods/wiki/Setting-Up-a-Development-Environment).
2. For a C# bro, create its project as [[Creating a New Custom Bro]] describes.
3. Make the bro [[via a JSON file|Creating a Bro Via a JSON File]] or [[via programming|Creating a Bro Via Programming]].
4. Test and debug it with [[BroMaker's logger and in-game options|Debugging]], the [game's logs](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs) and [Runtime Unity Editor](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs#runtime-unity-editor).
5. [Release it on Thunderstore](https://github.com/alexneargarder/BroforceMods/wiki/Releasing-on-Thunderstore).

Answers to common questions are on [[FAQ & Common Issues]].