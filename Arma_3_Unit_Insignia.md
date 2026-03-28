From Bohemia Interactive Community

(Redirected from [Arma 3 Unit Insignia](index "Arma 3 Unit Insignia"))  

Category: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

[![](/wikidata/images/thumb/0/03/a3_insignia.png/300px-a3_insignia.png)](offline_stub)

[AAF soldier with *TFAegis* insignia](https://twitter.com/KarelMoricky/status/469814986471403520)

Unit insignia is a custom texture which can be mapped to a character to give it special look. It's similar to existing [squad.xml](squad.xml "squad.xml") clan logo, and it is based on real life [shoulder sleeve insignia](https://en.wikipedia.org/wiki/Shoulder_sleeve_insignia).

## Usage

See [BIS_fnc_setUnitInsignia](BIS_fnc_setUnitInsignia "BIS fnc setUnitInsignia").

## Official Insignias

The game contains several predefined insignias. You can preview them in-game in [Arsenal](Arsenal "Arsenal").

| Image | Code | Name | Introduced with |
| --- | --- | --- | --- |
| [111thID ca.png](offline_stub) | [[this](Magic_Variables#this_2), "111thID"] <call> <BIS_fnc_setUnitInsignia>; | 111th Infantry Division | [Arma 3](offline_stub "Arma 3") |
| [TFAegis ca.png](offline_stub) | [[this](Magic_Variables#this_2), "TFAegis"] <call> <BIS_fnc_setUnitInsignia>; | Task Force Aegis | [Arma 3](offline_stub "Arma 3") |
| [gryffinRegiment ca.png](offline_stub) | [[this](Magic_Variables#this_2), "GryffinRegiment"] <call> <BIS_fnc_setUnitInsignia>; | Griffin Regiment | [Arma 3](offline_stub "Arma 3") |
| [curator ca.png](offline_stub) | [[this](Magic_Variables#this_2), "Curator"] <call> <BIS_fnc_setUnitInsignia>; | Zeus | [Arma 3](offline_stub "Arma 3") |
| [bi ca.png](offline_stub) | [[this](Magic_Variables#this_2), "BI"] <call> <BIS_fnc_setUnitInsignia>; | Bohemia Interactive | [Arma 3](offline_stub "Arma 3") |
| [manw ca.png](offline_stub) | [[this](Magic_Variables#this_2), "MANW"] <call> <BIS_fnc_setUnitInsignia>; | Make Arma Not War | [Arma 3](offline_stub "Arma 3") |
| [CTRG15 ca.png](offline_stub) | [[this](Magic_Variables#this_2), "CTRG15"] <call> <BIS_fnc_setUnitInsignia>; | CTRG 15 - NATO | [apex icon ca.png](Arma_3_Apex "Arma 3 Apex") |
| [CTRG14 ca.png](offline_stub) | [[this](Magic_Variables#this_2), "CTRG14"] <call> <BIS_fnc_setUnitInsignia>; | CTRG 14 - NATO | [apex icon ca.png](Arma_3_Apex "Arma 3 Apex") |
| [CTRG ca.png](offline_stub) | [[this](Magic_Variables#this_2), "CTRG"] <call> <BIS_fnc_setUnitInsignia>; | CTRG | [apex icon ca.png](Arma_3_Apex "Arma 3 Apex") |
| [Jets ID ca.png](offline_stub) | [[this](Magic_Variables#this_2), "Jets_ID"] <call> <BIS_fnc_setUnitInsignia>; | Carrier Strike Group 14 | [jets icon ca.png](Arma_3_Jets "Arma 3 Jets") |
| [CombatPatrol ca.png](offline_stub) | [[this](Magic_Variables#this_2), "CombatPatrol"] <call> <BIS_fnc_setUnitInsignia>; | Combat Patrol | [malden icon ca.png](Arma_3_Malden "Arma 3 Malden") |
| [IDAP ca.png](offline_stub) | [[this](Magic_Variables#this_2), "IDAP"] <call> <BIS_fnc_setUnitInsignia>; | IDAP | [orange icon ca.png](Arma_3_Laws_of_War "Arma 3 Laws of War") |
| [AAF 3rdRegiment ca.png](offline_stub) | [[this](Magic_Variables#this_2), "AAF_3rdRegiment"] <call> <BIS_fnc_setUnitInsignia>; | AAF 3rd Support Regiment | [orange icon ca.png](Arma_3_Laws_of_War "Arma 3 Laws of War") |
| [CSAT ScimitarRegiment ca.png](offline_stub) | [[this](Magic_Variables#this_2), "CSAT_ScimitarRegiment"] <call> <BIS_fnc_setUnitInsignia>; | Scimitar Regiment | [tacops icon ca.png](Arma_3_Tac-Ops_Mission_Pack "Arma 3 Tac-Ops Mission Pack") |
| [AAF 1stRegiment ca.png](offline_stub) | [[this](Magic_Variables#this_2), "AAF_1stRegiment"] <call> <BIS_fnc_setUnitInsignia>; | 1st Regiment | [tank icon ca.png](Arma_3_Tanks "Arma 3 Tanks") |
| [EAF 5thRegiment ca.png](offline_stub) | [[this](Magic_Variables#this_2), "EAF_5thRegiment"] <call> <BIS_fnc_setUnitInsignia>; | 5th Regiment | [enoch icon ca.png](Arma_3_Contact "Arma 3 Contact") |
| [EnochJointTraining ca.png](offline_stub) | [[this](Magic_Variables#this_2), "EnochJointTraining"] <call> <BIS_fnc_setUnitInsignia>; | Exercise Electron | [enoch icon ca.png](Arma_3_Contact "Arma 3 Contact") |
| [Spetsnaz ca.png](offline_stub) | [[this](Magic_Variables#this_2), "Spetsnaz223rdDetachment"] <call> <BIS_fnc_setUnitInsignia>; | Spetsnaz 223rd Special Purpose Detachment | [enoch icon ca.png](Arma_3_Contact "Arma 3 Contact") |
| [Astra ca.png](offline_stub) | [[this](Magic_Variables#this_2), "Astra"] <call> <BIS_fnc_setUnitInsignia>; | Astra | [enoch icon ca.png](Arma_3_Contact "Arma 3 Contact") |

## Configuration

### Insignia

You can add a new insignia in [Config.cpp](Config.cpp "Config.cpp") and [Description.ext](Description.ext "Description.ext").

```
class CfgUnitInsignia
{
	class 111thID
	{
		displayName = "111th Infantry Division";								// Name displayed in Arsenal
		author = "Bohemia Interactive";											// Author displayed in Arsenal
		texture = "\A3\Ui_f\data\GUI\Cfg\UnitInsignia\111thID_ca.paa";			// Image path
		material = "\A3\Ui_f\data\GUI\Cfg\UnitInsignia\default_insignia.rvmat";	// .rvmat path
		textureVehicle = "";													// Does nothing, reserved for future use
	};
};
```

ⓘ

Insignia texture should ideally be 128x128px [PAA](PAA_File_Format "PAA File Format") file.

### Objects

Objects like soldiers or cars must contain special selections on which insignia and clan logo can be displayed. Consider following these rules to make sure your addon is consistent with the official ones:

1. To all playable vehicles (types listed in table below) of all factions, add following selections:
   * *insignia* - designers fills it with story-related unit insignia. **Must be square**.
   * *clan* - engine fills it with clan logo. **Must be square**.
   * *clan_sign* - engine fills it with clan name. Dimensions not specified, but should be **short and wide**.
2. Map transparent texture "#(argb,8,8,3)color(0,0,0,0)" to all selections.
3. When same selection is on both sides of a vehicle, none of them should be mirrored.
4. Civilians characters and vehicles can be less unified, but must still contain all selections as military type (e.g. instead of shoulders, civilian character can have both selections on front and back side of his t-shirt).

Once the model is ready, list the selection in object's config. The order of selections is not important, [BIS_fnc_setUnitInsignia](BIS_fnc_setUnitInsignia "BIS fnc setUnitInsignia") is looking specifically for *insignia*.

```
class CfgVehicles
{
	class MyVehicle
	{
		hiddenSelections[] = { "someSelection", "anotherSelection", "insignia" }; // insignia selection has to be present
	};
};
```

| Vehicle | Insignia | Clan | Clan Text | Preview Image |
| --- | --- | --- | --- | --- |
| **Character** | **Left** shoulder | **Right** shoulder | N/A | [A3 insignia infantry.jpg](offline_stub) |
| **Car** | **Both** sides | **Front** and **back** | Optional above or below *clan*, if there is space | [A3 insignia car.jpg](offline_stub) |
| **Armored Vehicle** | **Both** sides above wheels / tracks | **Both** sides of the turret. Front and back if turret is too small or missing completely. | Optional above or below *clan*, if there is space | [A3 insignia armor.jpg](offline_stub) |
| **Helicopter** | **Left** side near a cabin **Both** sides when *clan* is on front | **Right** side near a cabin Front on large helicopters. *insignia* is then on both sides near cabin | On tail | [A3 insignia heli.jpg](offline_stub) |
| **Plane** | **Both** sides near a cabin | **Both** (outer) sides of vertical stabilizer(s) | Above or below *clan* | [A3 insignia plane.jpg](offline_stub) |
| **Ship** | **Both** sides, anywhere where there is space | **Both** sides, anywhere where there is space | Optional above or below *clan*, if there is space | N/A |

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Unit_Insignia&oldid=351551>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")