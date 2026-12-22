> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

# Mod Files

BroMaker finds your custom bros through your mod file. It's a JSON file listing where they are, and its name must end with `.mod.json`. A mod can also have [[abilities|Creating-Custom-Abilities]] that other bros use, with or without bros of its own.
Example from Bronobi: 
```json
{
    "Name": "Bronobi",
    "Version": "1.0.0",
    "Author": "Gorzontrok",
    "CustomBros":[
        "Bronobi.json"
    ],
    "Assemblies": [
        "Bronobi.dll"
    ]
}
```
---
| Field | Type | Required | Purpose |
|---|---|---|---|
| `Name` | String | Yes | Name of the mod. Other mods' bros use it to [[name your mod's abilities\|Specials-&-Melees#presets-from-mods]]. |
| `Version` | String | Yes | Version of the mod. |
| `Author` | String | Yes | Author of the mod. |
| `Assemblies` | String[] | No | Paths to custom `.dll` files the mod needs, including the ones with your [[ability presets\|Creating-Custom-Abilities]]. Paths start from the mod file's folder. |
| `HasHarmonyPatch` | bool | No | Set to `true` to have BroMaker apply the `[HarmonyPatch]` classes in your mod's DLLs when it loads them. You don't need it if your bro applies them itself in its `HarmonyPatches` override. |
| `CustomBros` | String[] | No | Paths to the [[Custom Bro JSON files\|Creating-a-Bro-Via-a-JSON-File]] to load. Paths start from the mod file's folder. |

BroMaker doesn't read the `BroMakerVersion` field, so your mod file doesn't need it. At startup BroMaker reads your mod's DLLs and checks the types and members they use from BroMaker and from [RocketLib](https://github.com/Broforce-Modding/RocketLib). If anything is missing, BroMaker won't load the mod. The mod's entry in the Issues tab of the BroMaker menu names what's missing and the method that uses it, and the mod's box in the Custom Bros tab lists each missing item. BroMaker also won't load a mod when it can't read or check one of the mod's DLLs, and the mod's Issues tab entry gives the cause. The BroMaker Version column in the Custom Bros tab shows the BroMaker version your mod's DLLs were built for. If your mod has no DLLs, or its DLLs don't use BroMaker, the column shows the version of BroMaker you have installed. It can be blank if BroMaker couldn't read or check the mod.

In any mod, if a bro's `characterPreset` doesn't exist, or is a bare name that [[two or more other mods use|Creating-a-Bro-Via-a-JSON-File#explanation-of-the-keys]] when neither the bro's own mod nor BroMaker has it, that bro won't be loaded and its Issues tab entry names the preset. The rest of the mod's bros still load. If that leaves the mod with no bros, the mod won't be loaded unless it has abilities or `[HeroPreset]` classes, which other bros can still use.

You can load a refused mod anyway, but it may throw errors or break parts of the game. Load anyway is only offered for a mod refused for missing types or members. To load a mod anyway, turn on Developer Mode under Developer Options in the BroMaker menu's Settings tab, then click the mod's name in the Custom Bros tab and press Load anyway. The mod will load from the next launch, with a warning each launch. Until then, the mod's box has a Stop loading anyway button where Load anyway was. Once the mod has loaded, you can find that button by clicking one of its bros in the Custom Bros tab, or the mod's name if it has no bros. Pressing it undoes Load anyway from the next launch.

Bronobi's File Hierarchy is:
```
Bronobi/
- Bronobi.mod.json
- Bronobi.dll
- Bronobi.json
- ...
```

Each entry in `CustomBros` points to a [[bro JSON file|Creating-a-Bro-Via-a-JSON-File]]. Paths are relative to the mod file's folder, so a bro file in a subfolder is referenced as `subfolder/MyBro.json`.