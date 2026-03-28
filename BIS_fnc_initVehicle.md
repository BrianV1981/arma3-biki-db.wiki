From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   This function changes the textures, animation sources and/or mass of a given vehicle.  
    Unless explicitly mentioned , the function will restore the initial state of every animation sources of the given object (see [Example 3](#Example_3)).

Execution:
:   [call](call "call")

Groups:
:   [Vehicles](offline_stub "Category:Function Group: Vehicles")

### Syntax

Syntax:
:   [vehicle, variant, animations, mass] call BIS_fnc_initVehicle

Parameters:
:   vehicle: [Object](Object "Object") - vehicle to customize
:   variant: (Optional, default [false](false "false"))

    * [Boolean](Boolean "Boolean") - [true](true "true") to restore default texture source, [false](false "false") to skip texture source change
    * [Array](Array "Array") - texture sources with their probability in format ["textureSource1", 0.5, "textureSource2", 0.5]
    * [String](String "String") - variant class name - from <configFile> [>>](config_greater_greater_name) "CfgVehicles" or <missionConfigFile> [>>](config_greater_greater_name) "CfgVehicleTemplates" (see [CfgVehicleTemplates](Description.ext#CfgVehicleTemplates "Description.ext"))
    * [Number](Number "Number") - index of the texture source (same as the old system)
:   animations: (Optional, default [false](false "false"))

    * [Boolean](Boolean "Boolean") - [true](true "true") to restore init phase of every animation sources
    * [Array](Array "Array") - animation sources with their probability in format ["animationSource1", 0.5, "animationSource2", 0.5]

      ⚠

      If the first element is wrong, it will skip the rest of the animation sources!
    * [String](String "String") - variant class name - from <configFile> [>>](config_greater_greater_name) "CfgVehicles" or <missionConfigFile> [>>](config_greater_greater_name) "CfgVehicleTemplates" (see [CfgVehicleTemplates](Description.ext#CfgVehicleTemplates "Description.ext"))
:   mass: (Optional, default [false](false "false"))

    * [Boolean](Boolean "Boolean") - [true](true "true") to set the default mass, [false](false "false") to disable the mass change
    * [Number](Number "Number") - mass to remove/add to the vehicle

Return Value:
:   [Boolean](Boolean "Boolean") - function success or not

### Examples

Example 1:
:   result [=](a___b) [[this](Magic_Variables#this_2), "", []] <call> BIS_fnc_initVehicle;

Example 2:
:   result [=](a___b) [[this](Magic_Variables#this_2), ["MyTextureSource1", 0.5, "MyTextureSource2", 0.6], []] <call> BIS_fnc_initVehicle;

Example 3:
:   result [=](a___b) [[this](Magic_Variables#this_2), <nil>, ["MyAnimationSource1", 0.5, "MyAnimationSource2", 0.7]] <call> BIS_fnc_initVehicle;

Example 4:
:   // randomise camo net options with 50% probability
    [<vehicle> <player>, <false>, ["showcamonethull", 0.5, "showcamonetturret", 0.5, "showcamonetcannon", 0.5, "showslathull", 0.5]] <call> BIS_fnc_initVehicle;

Example 6:
:   // force show all camo net options. Use animationNames to get all available animation sources. Vehicles that don't support certain animations are simply ignored.
    [<vehicle> <player>, <false>, ["showcamonethull", 1, "showcamonetturret", 1, "showcamonetcannon", 1, "showslathull", 1]] <call> BIS_fnc_initVehicle;

### Additional Information

See also:
:   [BIS_fnc_saveVehicle](BIS_fnc_saveVehicle "BIS fnc saveVehicle") [BIS_fnc_loadVehicle](BIS_fnc_loadVehicle "BIS fnc loadVehicle") [Arma 3: Vehicle Customisation](Arma_3__Vehicle_Customisation "Arma 3: Vehicle Customisation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_initVehicle&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_initVehicle&oldid=363633>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Vehicles](offline_stub "Category:Function Group: Vehicles")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")