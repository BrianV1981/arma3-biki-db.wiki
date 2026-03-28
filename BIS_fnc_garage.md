From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

Hover & click on the images for description

### Description

Description:
:   Splendid™ Virtual Arsenal Garage.

Execution:
:   [call](call "call")

Groups:
:   [Vehicles](offline_stub "Category:Function Group: Vehicles")[Broken Functions](offline_stub "Category:Function Group: Broken Functions")

### Syntax

Syntax:
:   [mode, params] call BIS_fnc_garage

Parameters:
:   mode: [String](String "String") - (Optional, default "Open") **case-sensitive**. Can be "Open"; other cases are for internal use
:   params: [Anything](Anything "Anything") - (Optional, default []) depending on *mode*, can be:

    * "Open": [fullGarage, garageCentre]
      + fullGarage: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false"))
      + garageCentre: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) the garage centre as vehicle; will be deleted on opening

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [] <call> BIS_fnc_garage;

Example 2:
:   <player> <addAction> ["Open Garage", {
    // create a position 30 meters infront of the player
    _pos [=](a___b) <player> <getPos> [30,<getDir> <player>];
    // create empty helipad at the position and save it in the global variable BIS_fnc_garage_center
    BIS_fnc_garage_center [=](a___b) <createVehicle> ["Land_HelipadEmpty_F", _pos, [], 0, "CAN_COLLIDE"];
    ["Open", <true>] <call> BIS_fnc_garage;
    }];

Example 3:
:   <player> <addAction> ["Open Garage", {
    // create a position 30 meters infront of the player
    _pos [=](a___b) <player> <getPos> [30, <getDir> <player>];
    // create empty helipad at the position
    _vehicle [=](a___b) <createVehicle> ["Land_HelipadEmpty_F", _pos, [], 0, "CAN_COLLIDE"];
    // pass created vehicle to function for use as position
    ["Open", [<true>, _vehicle]] <call> BIS_fnc_garage;
    }];

### Additional Information

See also:
:   [BIS_fnc_arsenal](BIS_fnc_arsenal "BIS fnc arsenal") [Arsenal](Arsenal "Arsenal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_garage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Larrow](offline_stub "User:Larrow") - [c](offline_stub "Special:Contributions/Larrow")
:   Posted on May 31, 2015 - 07:09 (UTC)
:   Available namespace variables

    <missionNamespace>
    BIS_fnc_arsenal_center // copy of BIS_fnc_garage_center
    BIS_fnc_arsenal_fullGarage // holds param 1 of "open" statement
    BIS_fnc_arsenal_group // Group spawned vehicle is created in, default players group
    BIS_fnc_arsenal_type // --- 0 - Arsenal, 1 - Garage
    BIS_fnc_garage_center // Hold a reference to an OBJECT of where to spawn selected garage vehicle
    BIS_fnc_garage_centerType // ? // default selected vehicle model from config
    BIS_fnc_garage_data // Array of vehicles for garage tabs - see below
    BIS_fnc_garage_turretPaths // ? // []
    <uiNamespace>
    BIS_fnc_arsenal_cam // null if arsenal is not open else holds reference to arsenal display
    BIS_fnc_arsenal_toggleSpace // ?
    BIS_fnc_garage_defaultClass // Default class to display
    BIS_fnc_garage_stats // min and max values of config ["maxspeed","armor","fuelcapacity","threat"] of cfgVehicles >> crew

    Available scripted eventHandlers

    // [namespace event is stored in, event name, passed variables]
    [<missionNamespace>, "garageOpened", [_display, _toggleSpace]]
    [<missionNamespace>, "garageClosed", [<displayNull>, <uiNamespace> <getVariable> ["BIS_fnc_arsenal_toggleSpace", <false>]]]

    Structure of BIS_fnc_garage_data

    BIS_fnc_garage_data [=](a___b) [
    // CARS
    [
    //model
    "\a3\soft_f\offroad_01\offroad_01_unarmed_f",
    // config paths of classes that use above model
    [
    config.bin[/](a___b)CfgVehicles[/](a___b)C_Offroad_01_F,
    config.bin[/](a___b)CfgVehicles[/](a___b)B_G_Offroad_01_F
    ],
    "\a3\soft_f\mrap_02\mrap_02_gmg_f",
    [
    config.bin[/](a___b)CfgVehicles[/](a___b)O_MRAP_02_gmg_F
    ]
    ],
    [], // ARMOR
    [], // HELIS
    [], // PLANES
    [], // NAVAL
    [] // STATICS
    ]

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on May 01, 2018 - 14:40 (UTC)
:   The above overview isn't fully correct:

    1. BIS_fnc_garage_centerType returns by default the model path of the "default class"

       <getText> (<configFile> [>>](config_greater_greater_name) "cfgvehicles" [>>](config_greater_greater_name) _classDefault [>>](config_greater_greater_name) "model")

       yet once a vehicle is selected it returns its class name.
    2. BIS_fnc_garage_center returns by default the player reference, yet otherwise the created vehicle object

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_garage&oldid=349504>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Vehicles](offline_stub "Category:Function Group: Vehicles")
* [Function Group: Broken Functions](offline_stub "Category:Function Group: Broken Functions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")