From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Function to spawn a certain vehicle type with all crew (including turrets). The vehicle can either become part of an existing [group](group "group") or create a new [group](group "group").

    ⚠

    Before **Arma 3** (Arma 2, Take On Helicopters):

    * a [Functions Module](Functions_Library "Functions Library") **must** be placed in order to use this function
    * a side's [center](createCenter "createCenter") has to exist (by already having a unit of said side on the map)/be created via [createCenter](createCenter "createCenter") or the vehicle will spawn empty.

Execution:
:   [call](call "call")

Groups:
:   [Vehicles](offline_stub "Category:Function Group: Vehicles")

### Syntax

Syntax:
:   [position, direction, type, sideOrGroup] call BIS_fnc_spawnVehicle

Parameters:
:   position: [Array](Array "Array") format [Position](Position "Position") - desired [position](position "position")
:   direction: [Number](Number "Number") - desired azimuth/[direction](direction "direction")
:   type: [String](String "String") - [type](typeOf "typeOf") of the vehicle
:   sideOrGroup: [Side](Side "Side") or [Group](Group "Group") - side or existing group

Return Value:
:   [Array](Array "Array") format [createdVehicle, crew, group]:

    * createdVehicle: [Object](Object "Object") - the created vehicle
    * crew: [Array](Array "Array") of [Objects](Object "Object") - the vehicle's crew members
    * group: [Group](Group "Group") - created or passed group

### Examples

Example 1:
:   [<getPos> <player>, 180, "BMP3", <east>] <call> BIS_fnc_spawnVehicle;

Example 2:
:   <private> _result [=](a___b) [<getPos> <player>, 180, "BMP3", <east>] <call> BIS_fnc_spawnVehicle;
    <private> _vehicle [=](a___b) _result <select> 0;
    _result <params> ["_vehicle", "_crew", "_group"];

### Additional Information

See also:
:   [Category:CfgVehicles](offline_stub "Category:CfgVehicles") [respawnVehicle](respawnVehicle "respawnVehicle") [createVehicle](createVehicle "createVehicle") [createUnit](createUnit "createUnit") [crew](crew "crew")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_spawnVehicle&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_spawnVehicle&oldid=370876>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Vehicles](offline_stub "Category:Function Group: Vehicles")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")