# Loading Custom Sprites

If you are looking to replace the sprites for your bro's Main Sprite, Gun Sprite, Special Icon Sprite, Avatar Sprite, or Cutscene Sprite, this can all be done with a JSON file, and will be a lot easier than doing it via programming. However if you need to load additional sprites, for custom projectiles or if you need to perhaps replace your main sprite with a different one when you activate an ability or something, similar to what Brominator does for his special, then it is also possible to load new sprites via programming.

In order to do this, I would recommend you use BroMakerLib's ResourcesController.cs

# ResourcesController.cs

This class which is builtin to BroMakerLib has several useful functions for loading sprites and AudioClips.

The main method I would recommend that you use for loading custom sprites is GetMaterial(string filePath) or GetMaterial(string path, string fileName). This method will use the default shader that most Broforce objects use, and it will also store the material in a cache so that it doesn't have to reload it from the file every time your bro is respawned. So if you use this method, you don't have to worry about adding in your own caching system, you can just call it and have the results automatically cached.

