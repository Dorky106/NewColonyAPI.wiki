Registering a mod is done during the AfterModsLoaded callback.  
Requires a providesfor("PhentrixGames.NewColonyAPI.Dependencies")  
Would suggest registering the mod being the last thing done in the callback.  

PhentrixGames.NewColonyAPI.Managers.ModManager.RegisterMod();  
### RegisterMod Input
* ModName(string): Name of the mod
* ModFolder(string): Path of where the .dll for the mod is located
* ModVersion(Version = null): Current version of the mod
* UpdateURL(string = null): URL to check if there is an update for the mod or not.
* ConfigFolder(string = null): path to where config file is located.
* ConfigName(string = "config.json"): Name of your config file if your mod uses one.
* Dependencies(List<string> = null): List of mod names that your mod requires.
  
  
Once the mod is registered it'll automatically do things such as:
* [Auto Registering]  Types, Textures, Recipes, Events, Power Types, Power Recipes
* [Config Manager]
* [Localization](https://github.com/Dorky106/NewColonyAPI/wiki/Localization)
* [Mesh Loading]