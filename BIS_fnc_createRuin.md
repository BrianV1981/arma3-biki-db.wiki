From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   Create a building ruin and hide the original object.

Execution:
:   [call](call "call")

Groups:
:   [Environment](offline_stub "Category:Function Group: Environment")

### Syntax

Syntax:
:   building call BIS_fnc_createRuin

Parameters:
:   building: [Object](Object "Object") - building to "destroy"

Return Value:
:   [Object](Object "Object") - the created ruin

### Examples

Example 1:
:   aBuilding <call> BIS_fnc_createRuin;

Example 2:
:   // will destroy every building in a 50m radius around the player
    <private> _nearBuildings [=](a___b) <player> <nearObjects> ["House", 50];
    { [_x](Magic_Variables#x) <call> BIS_fnc_createRuin } <forEach> _nearBuildings;

### Additional Information

See also:
:   [setDamage](setDamage "setDamage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_createRuin&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Beno_83au](offline_stub "User:Beno 83au") - [c](offline_stub "Special:Contributions/Beno 83au")
:   Posted on Jun 01, 2019 - 13:14 (UTC)
:   In MP this function doesn't hide the building globally, so other clients will see both the original building *AND* the newly created ruined building - [[1]](https://feedback.bistudio.com/T140045).
    To get around this I've been hiding the object manually on all other clients:

    _building <call> BIS_fnc_createRuin;
    [_building, <true>] <remoteExecCall> ["hideObject", <-><clientOwner>];

    This will run [hideObject](hideObject "hideObject") on all other clients besides the client (or server) that this was executed from.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_createRuin&oldid=347313>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Environment](offline_stub "Category:Function Group: Environment")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")