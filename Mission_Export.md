From Bohemia Interactive Community

Category: [2D Editor](offline_stub "Category:2D Editor")

Two export methods are available, both with certain pros and cons.

## Mission Format

Older export variant working since [Arma: Cold War Assault](Arma__Cold_War_Assault "Arma: Cold War Assault"). Mission [PBO](PBO "PBO") contains only mission folder itself and additional options are limited, e.g. you cannot have multiple missions in one file and in case you need mission specific addon, it has to be created separately.

Multiplayer missions are sent by server to every connected user, occasionally leading to increased bandwidth. It's recommended not to use any large files (pictures, sounds, ...) to prevent it.

File itself is always named in following format

```
<mission name>.<world name>.pbo
```

Examples:

```
TopGun.abel.pbo
SpyGame.Chernarus.pbo
Domino.ProvingGrounds_PMC.pbo
```

World name matches the class in *CfgWorlds*.pbo

### Installation

Put missions/campaigns in following folders or in folders of the same names in [mod subfolders](Arma__Mod_Folders "Arma: Mod Folders").

#### Singleplayer Missions

```
%ROOT%\Missions
```

#### Multiplayer Missions

```
%ROOT%\MPMissions
```

#### Campaigns

```
%ROOT%\Campaigns
```

### Export

#### Ingame

1. When in mission editor, click on [Save](Mission_Editor#Save_As "Mission Editor") button.
2. Select 'Export to single-missions' or 'Export to multiplayer missions', depending on type of your mission

Mission [PBO](PBO "PBO") was created in Missions or MPMissions folder in the game's root.

* You can publish the mission directly from Editor in [Arma 3] to [Steam Workshop](http://steamcommunity.com/workshop/browse?appid=107410) . Click on the Steam icon and provide necessary data: name, description, tags and image.

#### External

1. Pack [mission folder](Mission_Editor__External#Mission_Folder "Mission Editor: External") using [BinPBO](BinPBO "BinPBO") or other preferred packing tool.

## Addon Format

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

[Armed Assault](offline_stub "Category:ArmA: Armed Assault") introduced mission export based on addon structure, giving designers more control of PBO structure.
Missions or campaigns can be grouped in single PBO (like official missions) or with other supporting addons like new objects or functions.

Multiplayer missions has to be installed before the game is run. No file size limitations exists.

### Installation

Put missions/campaigns in following folder or in folder of the same names in [mod subfolders](Arma__Mod_Folders "Arma: Mod Folders").

```
%ROOT%\Addons
```

### Export

[![](/wikidata/images/thumb/d/d6/BinPBO.jpg/300px-BinPBO.jpg)](offline_stub)

BinPBO

1. Create folder with name of the addon (example: *MyMission*)
2. Copy [mission folder](Mission_Editor__External#Mission_Folder "Mission Editor: External") into the addon folder (example: *MyMission\MissionFolder.World*)
3. Create [Config.cpp](Config.cpp "Config.cpp") in addon folder with [CfgPatches](CfgPatches "CfgPatches") and [CfgMissions](CfgMissions "CfgMissions") classes (example: *MyMission\config.cpp*)

   ```
   class CfgPatches
   {
   	class MyAddonClass
   	{
   		units[] = {};
   		weapons[] = {};
   		requiredVersion = 1.0;
   		requiredAddons[] = {};
   	};
   };
   class CfgMissions
   {
   	class Missions
   	{
   		class MyMissionClass
   		{
   			directory = "MyMission\MissionFolder.World";
   		};
   	};
   };
   ```
4. Pack addon folder using [BinPBO](BinPBO "BinPBO") or other preferred packing tool. It's recommended **not** to binarize it.

## Format Comparison

| Feature | Mission Format | Addon Format |
| --- | --- | --- |
| Ingame Export | Checked | Unchecked |
| External Export | Checked | Checked |
| Multiple missions in one file | Unchecked | Checked |
| Custom addon in mission file | Unchecked | Checked |
| Localized mission name | Unchecked | Checked |
| Designer controlled subfolders | Unchecked | Checked |
| User controlled subfolders | Checked | Unchecked |
| Ingame download of MP mission | Checked | Unchecked |

Retrieved from "<https://community.bistudio.com/wiki?title=Mission_Export&oldid=336552>"

[Category](offline_stub "Special:Categories"):

* [2D Editor](offline_stub "Category:2D Editor")