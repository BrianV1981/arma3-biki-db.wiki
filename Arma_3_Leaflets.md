From Bohemia Interactive Community

(Redirected from [Arma 3 Leaflets](index "Arma 3 Leaflets"))  

Category: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

[![](/wikidata/images/0/0b/a3_orange_leaflets_drone.gif)](offline_stub)

A drone dropping leaflets

Propaganda leaflets are a new feature introduced in [Arma 3 Laws of War](Arma_3_Laws_of_War "Arma 3 Laws of War") DLC ([![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76"))

### Mission Usage

Leaflets are a special weapon which can be fired both by a player or AI.

To add leaflets to an Utility Drone, use pylons settings in [Eden Editor](offline_stub "Category:Eden Editor"):

[![a3 orange leaflets pylons.jpg](/wikidata/images/thumb/8/86/a3_orange_leaflets_pylons.jpg/240px-a3_orange_leaflets_pylons.jpg)](offline_stub)

Alternatively, you can add them by script:

myDrone <addMagazine> "1Rnd_Leaflets_West_F";
myDrone <addWeapon> "Bomb_Leaflets";

Several leaflet types exist apart from *West*, see the table below.

To let AI drop the leaflets, simply fire the weapon:

myDrone <fire> "Bomb_Leaflets";

### Custom Leaflets

Leaflet visuals are tied to specific magazine type. They are defined in global [Config.cpp](Config.cpp "Config.cpp"), but can be overridden in [Description.ext](Description.ext "Description.ext"):

```
class CfgLeaflets
{
	class West // configuration for 1Rnd_Leaflets_West_F
	{
		text = "Text of the leaflet";	// text shown when previewing the leaflet full-screen. Should ideally be localised, so even player who cannot read the image can get the information
		texture = "myLeaflet_ca.paa";	// leaflet texture shown when previewing the leaflet full-screen
		model = "myLeaflet.p3d";		// in-flight model. Optional; When undefined, generic white leaflet is used
	};
};
```

### Leaflet Classes

| Magazine class | CfgLeaflets class | Default Texture |
| --- | --- | --- |
| ``` 1Rnd_Leaflets_West_F ``` | ``` West ``` | [a3 orange cfgleaflets west ca.jpg](offline_stub) |
| ``` 1Rnd_Leaflets_East_F ``` | ``` East ``` | [a3 orange cfgleaflets east ca.jpg](offline_stub) |
| ``` 1Rnd_Leaflets_Guer_F ``` | ``` Guer ``` | [a3 orange cfgleaflets guer ca.jpg](offline_stub) |
| ``` 1Rnd_Leaflets_Civ_F ``` | ``` Civ ``` | [a3 orange cfgleaflets civ ca.jpg](offline_stub) |
| ``` 1Rnd_Leaflets_Custom_01_F ``` | ``` Custom_01 ``` | *Empty* |
| ``` 1Rnd_Leaflets_Custom_02_F ``` | ``` Custom_02 ``` | *Empty* |
| ``` 1Rnd_Leaflets_Custom_03_F ``` | ``` Custom_03 ``` | *Empty* |
| ``` 1Rnd_Leaflets_Custom_04_F ``` | ``` Custom_04 ``` | *Empty* |
| ``` 1Rnd_Leaflets_Custom_05_F ``` | ``` Custom_05 ``` | *Empty* |
| ``` 1Rnd_Leaflets_Custom_06_F ``` | ``` Custom_06 ``` | *Empty* |
| ``` 1Rnd_Leaflets_Custom_07_F ``` | ``` Custom_07 ``` | *Empty* |
| ``` 1Rnd_Leaflets_Custom_08_F ``` | ``` Custom_08 ``` | *Empty* |
| ``` 1Rnd_Leaflets_Custom_09_F ``` | ``` Custom_09 ``` | *Empty* |
| ``` 1Rnd_Leaflets_Custom_10_F ``` | ``` Custom_10 ``` | *Empty* |

### Leaflet Preview

Once a leaflet falls on the ground, it can be inspected using hold action. It will bring up a full-screen leaflet preview with the ability to show localized text of the leaflet.

* [![Leaflet preview](/wikidata/images/thumb/b/be/a3_orange_leaflets_preview.jpg/120px-a3_orange_leaflets_preview.jpg)](offline_stub "Leaflet preview")

  Leaflet preview
* [![Leaflet preview with text](/wikidata/images/thumb/0/08/a3_orange_leaflets_preview_text.jpg/120px-a3_orange_leaflets_preview_text.jpg)](offline_stub "Leaflet preview with text")

  Leaflet preview with text

### Scripting Functions

* [BIS_fnc_initLeaflet](BIS_fnc_initLeaflet "BIS fnc initLeaflet")
* [BIS_fnc_initInspectable](BIS_fnc_initInspectable "BIS fnc initInspectable")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Leaflets&oldid=353253>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")