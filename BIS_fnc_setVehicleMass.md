From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set mass relative to the default vehicle mass (default mass being vehicle mass on first execution of this function).

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [vehicle, animationInformation, massDifference] call BIS_fnc_setVehicleMass

Parameters:
:   vehicle: [Object](Object "Object")
:   animationInformation: [Boolean](Boolean "Boolean") or [Array](Array "Array") - (Optional, default [])

    * [Boolean](Boolean "Boolean") - [true](true "true") to take current animations mass in consideration, [false](false "false") to set "raw" mass
    * [Array](Array "Array") - animation sources and phases to format ["animationSource1", 1, "animationSource2", 0, ...]
:   massDifference: [Number](Number "Number") - (Optional, default 0) value to add to the mass (can be negative)

Return Value:
:   [Boolean](Boolean "Boolean") - success state

### Examples

Example 1:
:   // default behaviour, change the mass according to the current phase of the animation sources
    result [=](a___b) [[this](Magic_Variables#this_2)] <call> BIS_fnc_setVehicleMass;
    result [=](a___b) [[this](Magic_Variables#this_2), [], 0] <call> BIS_fnc_setVehicleMass;

Example 2:
:   // doesn't care about the current phase of animations, it will change the mass for the given sources
    result [=](a___b) [[this](Magic_Variables#this_2), ["source1", 1, "source2", 0]] <call> <BIS_fnc_initVehicle>;

Example 3:
:   // will do the same as the first example, then subtract 150 to the mass
    result [=](a___b) [[this](Magic_Variables#this_2), [], -150] <call> <BIS_fnc_initVehicle>;

### Additional Information

See also:
:   [setMass](setMass "setMass") [setCenterOfMass](setCenterOfMass "setCenterOfMass")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setVehicleMass&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setVehicleMass&oldid=327965>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")