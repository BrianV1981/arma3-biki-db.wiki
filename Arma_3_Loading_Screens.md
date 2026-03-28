From Bohemia Interactive Community

(Redirected from [Arma 3 Loading Screens](index "Arma 3 Loading Screens"))  

Category: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

[![Take On Helicopters](/wikidata/images/thumb/d/db/tkoh_logo_small.png/32px-tkoh_logo_small.png)](offline_stub "Take On Helicopters")

This page is about Arma 3 configuration; for Take On Helicopters, see [Take On Helicopters: Loading Screens](Take_On_Helicopters__Loading_Screens "Take On Helicopters: Loading Screens").

[Arma 3](offline_stub "Category:Arma 3") loading screens composes of two main sections:

* **Map** - based on currently loaded world; full screen. Configured in world config, cannot be changed in mission.
* **Mission** - previews currently loaded mission; fixed size. Configured in mission.

* [![Singleplayer mission](/wikidata/images/thumb/9/99/A3_loading_mission.jpg/800px-A3_loading_mission.jpg)](offline_stub "Singleplayer mission")

  Singleplayer mission
* [![Multiplayer mission with missing configuration](/wikidata/images/thumb/3/32/A3_loading_unknown.jpg/800px-A3_loading_unknown.jpg)](offline_stub "Multiplayer mission with missing configuration")

  Multiplayer mission with missing configuration

## Mission Configuration

**[Description.ext](Description.ext "Description.ext")**

```
author = "John Doe"; // Author
onLoadName = "Epic Invasion"; // Mission name (temporary solution; actual name set in editor will be used later in the alpha)
onLoadMission = "Fate of the world is in your hands. Good luck and Godspeed."; // Description
loadScreen = "loadScreen_ca.paa"; // Preview picture
class Header
{
	gameType = Coop; // MP mission type
};
```

**Image**

* must be in [paa](PAA_File_Format "PAA File Format") or jpg file format
* **2:1** aspect ratio (different aspect are rendered correctly as well, but won't cover the whole area)
* Ideally **1024x512** pixels

## World Configuration

**[Config.cpp](Config.cpp "Config.cpp")**

```
class CfgWorlds
{
	class Stratis : CAWorld
	{
		author = "Bohemia Interactive"; // Author
		description = "Stratis"; // World name
		pictureMap = "A3\map_Stratis\data\pictureMap_ca.paa"; // Background map
		pictureShot = "A3\map_Stratis\data\ui_Stratis_ca.paa"; // Default overview picture

		// Loading texts displayed on the bottom of the loading screen (picked randomly)
		loadingTexts[] =
		{
			"Area of Stratis is 19.3 square kilometers.",
			"Stratis is of volcanic origin, with many rocks and crevices.",
			"Kamino Firing Range uses remnants of the nearby old Kamino village as a target area."
		};
	};
};
```

**Image**

* Preferably [paa](PAA_File_Format "PAA File Format"), but jpg file format works too
* **2048x2048** version of actual satellite map used on terrain. Should be exact copy, will be used by other game systems in the future

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Loading_Screens&oldid=353495>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")