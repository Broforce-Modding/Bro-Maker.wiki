There's two options for setting up a new custom bro project:

* [[Using my python script|Using-the-create‐project.py-Script]]
  * This script copies the files you need into the locations you need them in, and renames all the references to the bro name to the name you set.
* [[Manual Setup]]
  * Or you can set up the Visual Studio project manually, add the references to the .dll files you need, and set up the .json files needed to load your bro into BroMaker

Either option is fine, but for your first bro I would probably recommend doing it manually so you understand how everything is set up. At the very least, if you use the script I would look at the [[manual setup]] page if you're confused about how things are set up.

---

**Whichever option you use, you'll want to make sure you clone these repos:**

* [BroforceMods](https://github.com/alexneargarder/BroforceMods)
  * This repo contains the source code for all of my bros, which you can reference / reuse in your bros as needed.
