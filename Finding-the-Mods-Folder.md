Broforce mods and bros are loaded by [Unity Mod Manager (UMM)](https://thunderstore.io/c/broforce/p/UMM/UMM/), which is installed through [r2modman](https://thunderstore.io/c/broforce/p/ebkr/r2modman/) and [Thunderstore](https://thunderstore.io/c/broforce/). Installed mods, custom bros, and UMM's log file are all inside your r2modman profile's `UMM` folder.

# Profile Folder Path

The `UMM` folder is located at:

* **Windows:** `%APPDATA%\r2modmanPlus-local\Broforce\profiles\Default\UMM\`
* **Linux:** `~/.config/r2modmanPlus-local/Broforce/profiles/Default/UMM/`

You can also get there from r2modman itself: open its settings, click the **Browse profile folder** button, and open the `UMM` subfolder inside.

![Browse profile folder button in r2modman settings](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/r2modman-browse-profile-folder.png)

# What's Inside

Inside the `UMM/` folder you'll find:

* `Mods\`: contains one folder per installed mod. Thunderstore namespaces the folder names, so BroMaker's folder is `Mods\BroMaker-BroMaker\BroMaker\`. For example, `BroMakerLib.dll` is at `Mods\BroMaker-BroMaker\BroMaker\BroMakerLib.dll`, and `RocketLib.dll` is at `Mods\RocketLib-RocketLib\RocketLib\RocketLib.dll`.
* `BroMaker_Storage\`: contains custom bros. Each bro has its own folder with its `.dll`, `.mod.json`, `.json`, and sprite files.
* `Core\Log.txt`: the UMM log file. See the [[Debugging]] page for how to use it.
