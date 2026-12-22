> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

Creating a bro via programming is a much more powerful method than only using json and will allow you much more freedom in designing your bro to be exactly the way you'd like. Your bro can also use [[the specials, melees and passives|Abilities-on-Programmed-Bros]] a JSON bro gets from BroMaker's presets.

<br>

If you don't have any experience with programming, I would probably advise against creating a custom bro via programming though, as it'd be a fairly difficult project for a beginner to take on. A better idea would be to [[use json|creating-a-bro-via-a-json-file]]. Or if you would like to learn programming, then you could try and create a more basic mod, in which case you might want to read [this wiki](https://github.com/alexneargarder/BroforceMods/wiki) instead, or you could just work through an introductory C# tutorial.

## Table of Contents
- [Setting up a Development Environment](https://github.com/alexneargarder/BroforceMods/wiki/Setting-Up-a-Development-Environment)
- [[Creating a New Custom Bro]]
  - [Using the broforce-tools script](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#custom-bro-projects)
  - [[Manual Setup]]
- [Finding the Mods Folder](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder)
- [Viewing Broforce's Code](https://github.com/alexneargarder/BroforceMods/wiki/Viewing-Broforce's-Code)
- [[Overriding Methods to Add New Functionality]]
- [[Abilities on Programmed Bros]]
- [[Creating Custom Abilities]]
- [[Glossary of Important Methods]]
- [[Loading Custom Sprites & Custom Audio]]
- [[Creating Custom Projectiles]]
- [[Debugging]]
- [[FAQ & Common Issues]]

## Important Resources

* [BroforceMods](https://github.com/alexneargarder/BroforceMods)
  * This repo contains the source code for all of my bros, which you can reference / reuse in your bros as needed.
* [Broforce-Templates](https://github.com/Broforce-Modding/Broforce-Templates)
  * This repo contains template files for creating new mods or custom bros, the broforce-tools CLI for project creation and Thunderstore packaging, and a universal build system for Broforce mods and bros.
* [Broforce-Docs](https://github.com/Broforce-Modding/Broforce-Docs)
  * This repo contains .xml documentation for the Broforce source code, which can be used with Visual Studio's intellisense and gives you descriptions of Broforce's methods / properties / fields.