Your r2modman profile needs [BroMaker](https://thunderstore.io/c/broforce/p/BroMaker/BroMaker/) and [RocketLib](https://thunderstore.io/c/broforce/p/RocketLib/RocketLib/) installed. You can install them through r2modman, or with [bt install](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#bt-install) by running `bt install BroMaker-BroMaker`, which installs RocketLib with it.

There's two options for setting up a new custom bro project:

* [Using the broforce-tools script](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#custom-bro-projects)
  * This tool creates the project files you need, sets up the build system, and optionally configures Thunderstore metadata.
* [[Manual Setup]]
  * Or you can set up the Visual Studio project manually, add the references to the .dll files you need, and set up the .json files needed to load your bro into BroMaker

Either option is fine, but for your first bro I would probably recommend doing it manually so you understand how everything is set up. At the very least, if you use broforce-tools I would look at the [[manual setup]] page if you're confused about how things are set up.

