From Bohemia Interactive Community

(Redirected from [Ambient Combat Manager - Functions](index "Ambient Combat Manager - Functions"))  

Categories: [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")[Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

This page describes all pre-defined functions available to manipulate the settings of an [Ambient Combat Manager](Ambient_Combat_Manager "Ambient Combat Manager") (ACM).

## Intensity

Not all missions require heavy enemy / friendly presence. The ACM's intensity controls how many patrols can be active at a given time and how frequently patrols are spawned. The intensity can be controlled by using the following function call:

[intensity, module] <call> <BIS_ACM_setIntensityFunc>;

* *intensity*: [Number](Number "Number") - a [Number](Number "Number") between 0.0 and 2.0. 2.0 is the maximum intensity and 0.0 will in effect pause the ACM.
* *module*: [Object](Object "Object") - a reference to the ACM module itself, or a reference to any unit in the group the ACM is synchronized to.

**Example:**

Sets frequency and number of patrols (values 0-1). BIS_ACM is module name.

[1, BIS_ACM] <call> <BIS_ACM_setIntensityFunc>;

## Spawning distances

It is possible to control the minimum and maximum distance from the group leader at which enemies will be spawned. Be careful not to spawn too close, since it will be obvious to human players.

[module, minimum, maximum] <call> <BIS_ACM_setSpawnDistanceFunc>;

* *minimum*: [Number](Number "Number") - 0..1
* *maximum*: [Number](Number "Number") - 0..1
* *module*: [Object](Object "Object")

* Distances with the value -1 will leave the distance as it was.
* Distances with a value below -1 will reset to their defaults.
* The default values are 500 meters (minimum) and 1000 meters (maximum).
* Air patrols are currently excluded from these distances, since they generally require a much large area and they are not spawned on the ground.

**Example:**

Min & Max spawn distances included. BIS_ACM is module name.

[BIS_ACM, 100, 500] <call> <BIS_ACM_setSpawnDistanceFunc>;

## Skill range

You can control the skill levels of spawned units by defining a range from which a random value is selected for each unit. If you want a very specific value, simply make a range with both minimum and maximum set to that value.

[minimum, maximum, module] <call> <BIS_ACM_setSkillFunc>;

* *minimum*: [Number](Number "Number") - 0..1
* *maximum*: [Number](Number "Number") - 0..1
* *module*: [Object](Object "Object")

**Example:**

Min & Max skill range for spawned units. BIS_ACM is module name.

[0, 0.6, BIS_ACM] <call> <BIS_ACM_setSkillFunc>;

## Ammunition count range

You may define the ammunition count of spawned units by defining a range from which a random value is selected for each unit.

[minimum, maximum, module] <call> <BIS_ACM_setAmmoFunc>;

* *minimum*: [Number](Number "Number") - 0..1
* *maximum*: [Number](Number "Number") - 0..1
* *module*: [Object](Object "Object")

**Example:**

Amount of ammo spawned units possess. BIS_ACM is module name.

[0.2, 0.5, BIS_ACM] <call> <BIS_ACM_setAmmoFunc>;

## Group types

By default the ACM will select group types from *CfgGroups*, but you may want to use only a number of specific group types.
You have the possibility of overriding the group type database with your own database, by using two functions.

// You can pass both actual CfgGroups Config entries or class name Strings.
[module, types] <call> <BIS_ACM_addGroupClassesFunc>;

* *module*: [Object](Object "Object")
* *types*: [Array](Array "Array") of [Configs](Config "Config") or [Array](Array "Array") of [Strings](String "String")

// Passing an empty types Array will completely disable the custom database and switch back to the default.
[module, types] <call> BIS_ACM_removeGroupClassesFunc;

Useable group types: [Ambient Combat Manager - Group types](Ambient_Combat_Manager_-_Group_types "Ambient Combat Manager - Group types")

**Example:**

[BIS_ACM, ["RU_InfSquad", "RU_InfSection_AA", "RU_SniperTeam", "RU_MechInfSquad_2"]] <call> <BIS_ACM_addGroupClassesFunc>;

## Factions

You are able to control which factions are spawned by the ACM.

// Arma 2 factions: "USMC", "CDF", "RU", "INS", "GUE"
// Operation Arrowhead factions: "BIS_US", "BIS_CZ", "BIS_GER", "BIS_TK", "BIS_TK_INS", "BIS_TK_GUE", "BIS_UN", "BIS_TK_CIV", "BIS_CIV_special"
// DLC/Reinforcements factions: "BIS_BAF", "PMC_BAF", "BIS_CZ"
[factions, module] call BIS_ACM_setFactionsFunc;

* *factions*: [Array](Array "Array") of [Strings](String "String")
* *module: [Object](Object "Object")*

**Example:**

Factions to be spawned. BIS_ACM is module name.

[["USMC", "INS", "CDF", "RU", "GUE"], BIS_ACM] <call> <BIS_ACM_setFactionsFunc>;

## Blacklisting areas

Certain areas of a map can be blacklisted as areas in which the ACM should not spawn units or place their waypoints (although their travel paths may cross these areas).
There are a number of methods to define such areas.

### By markers

You may place markers with a special naming pattern *BIS_ACM_X* (where X has to start at 1 and may not skip any numbers).
The areas defined by these markers are automatically blacklisted and the markers deleted.

### By function

// When passing Arrays, these should contain the top-left and bottom-right coordinates.
[module, blacklist] <call> <BIS_ACM_blacklistAreaFunc>;

* module: [Object](Object "Object")
* blacklist: [Array](Array "Array") of [Arrays](Array "Array") ([Position](Position "Position")) / [Strings](String "String") (markers) / [Objects](Object "Object") (triggers)

**Examples:**

[BIS_ACM, ["marker_1"]] <call> <BIS_ACM_blacklistAreaFunc>;
// Example 2: Adding two marker areas to ACM called "BIS_ACM" with names "marker_1" and "marker_2":
[BIS_ACM, ["marker_1", "marker_2"]] <call> <BIS_ACM_blacklistAreaFunc>;

## Patrol types

In some missions you may not want to use all patrol types, or use different chances for said patrol types. A custom pool of types and chances can be defined like so:

/*
type must be one of "", "ground_patrol", "air_patrol".
Passing an empty type will reset back to the default pool.
Weights should normally be between 0 and 1.
A weight of -1 will remove that patrol type from the pool.
*/
[<type>, change, module] <call> <BIS_ACM_setTypeChanceFunc>;

**Example:**

Type of patrol. With 0 meaning no chance of appearing, and 1 meaning 100% chance. -1 removes patrol type completely. BIS_ACM is module name.

["ground_patrol", 1, BIS_ACM] <call> <BIS_ACM_setTypeChanceFunc>;
["air_patrol", 1, BIS_ACM] <call> <BIS_ACM_setTypeChanceFunc>;

For further discussion on the ACM: [Official Forums thread](https://forums.bohemia.net/forums/topic/72262-ambient-combat-module/).

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Ambient_Combat_Manager_-_Functions&oldid=370176>"

[Categories](offline_stub "Special:Categories"):

* [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")
* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")