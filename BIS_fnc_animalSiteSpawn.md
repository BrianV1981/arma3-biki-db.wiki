From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Create an area that spawns animals. The animals will be created or deleted if a player is inside or outside the area's radius.

Execution:
:   [call](call "call")

Groups:
:   [Ambient](offline_stub "Category:Function Group: Ambient")

### Syntax

Syntax:
:   [animalSite, classnamesToSpawn, radius] call BIS_fnc_animalSiteSpawn

Parameters:
:   animalSite: [Object](Object "Object") - the object to create the site around.
:   classnamesToSpawn: [Array](Array "Array") of [Strings](String "String") - animals that can be spawned.
:   radius: [Number](Number "Number") - the radius by which animals are created or deleted.

Return Value:
:   [Script Handle](Script_Handle "Script Handle")

### Examples

Example 1:
:   [<player>, ["rabbit_f", "turtle_f", "hen_random_f"], 200] <call> BIS_fnc_animalSiteSpawn;

### Additional Information

See also:
:   [Arma 3: CfgVehicles Animals](Arma_3__CfgVehicles_Animals "Arma 3: CfgVehicles Animals")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_animalSiteSpawn&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Dec 07, 2014 - 08:37 (UTC)
:   The only way to stop the animals from spawning is to delete the object. When using this function, I recommend creating a non-solid object (almost anything from the "Objects (Helpers)" list in the editor, and using [hideObjectGlobal](hideObjectGlobal "hideObjectGlobal") on it. Using [setVariable](setVariable "setVariable") you can add the animal site to a reference object to find it easily when you want to delete it.

    <private> _obj [=](a___b) <createVehicle> ["Sign_Sphere10cm_F", <getPos> <player>, [], 0, "CAN_COLLIDE"];
    <hideObjectGlobal> _obj;
    <player> <setVariable> ["animalSite", _obj];
    _obj [=](a___b) <nil>;

    There are two hidden variables, "animalCount" and "radius". Use [setVariable](setVariable "setVariable") on the object to change these.  
    animalCount is supposed to limit the amount of animals that can spawn. In the code, the algorithm for this is hard to understand.  
    radius refers to how far away from the object the animals can spawn.  
    Both are numbers.  
      
    The "area" is imaginary. It is not a tangible area defined by trigger or marker radius, the area is only saved as an integer within the function.

[Strangepete](offline_stub "User:Strangepete") - [c](offline_stub "Special:Contributions/Strangepete")
:   Posted on Dec 07, 2014 - 09:26 (UTC)
:   Using the [Script Handle](Script_Handle "Script Handle") returned, the function can be checked using [scriptDone](scriptDone "scriptDone") or killed with [terminate](terminate "terminate"); Existing generated animals will *not* be cleaned up when terminated.

    _handle [=](a___b) [<params>] <call> BIS_fnc_animalSiteSpawn;
    <if> [!](__a)(<scriptDone> _handle) <then> {
    <terminate> _handle;
    };

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_animalSiteSpawn&oldid=364276>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Ambient](offline_stub "Category:Function Group: Ambient")
* [Functions: Server Execution](offline_stub "Category:Functions: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")