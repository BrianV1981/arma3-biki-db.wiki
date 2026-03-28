From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Returns object side as defined in config (i.e. not affected by dynamic changing like rating)

Execution:
:   [call](call "call")

Groups:
:   [Sides](offline_stub "Category:Function Group: Sides")

### Syntax

Syntax:
:   [target, boolean] call BIS_fnc_objectSide

Parameters:
:   target: [Object](Object "Object") - the object to be tested
:   boolean: [Boolean](Boolean "Boolean") (optional) - false (default) to return actual object side, true to return the default config value

Return Value:
:   [Side](Side "Side")

### Alternative Syntax

Syntax:
:   target call BIS_fnc_objectSide

Parameters:
:   target: [Object](Object "Object") - the object to be tested. This syntax is equal to calling the method with [false](false "false") as a second parameter.

Return Value:
:   [Side](Side "Side")

### Examples

Example 1:
:   <private> _realVehicleSide [=](a___b) [<vehicle> <player>, <true>] <call> BIS_fnc_objectSide;

Example 2:
:   <private> _unknownSide [=](a___b) [<objNull>, <false>] <call> BIS_fnc_objectSide; // will return sideUnknown
    <private> _eastSide [=](a___b) [<objNull>, <true>] <call> BIS_fnc_objectSide; // will return east

Example 3:
:   // same results
    _result1 [=](a___b) myVehicle <call> BIS_fnc_objectSide;
    _result2 [=](a___b) [myVehicle] <call> BIS_fnc_objectSide;
    _result3 [=](a___b) [myVehicle, <false>] <call> BIS_fnc_objectSide;

### Additional Information

See also:
:   [side](side "side") [CfgVehicles config side value](CfgVehicles_Config_Reference#side "CfgVehicles Config Reference") [Side](Side "Side") [playerSide](playerSide "playerSide") [west](west "west") [east](east "east") [resistance](resistance "resistance") [civilian](civilian "civilian") [sideLogic](sideLogic "sideLogic") [sideFriendly](sideFriendly "sideFriendly") [sideEnemy](sideEnemy "sideEnemy") [sideUnknown](sideUnknown "sideUnknown") [sideEmpty](sideEmpty "sideEmpty") [sideAmbientLife](sideAmbientLife "sideAmbientLife") [Side Relations](Side_Relations "Side Relations") [BIS_fnc_sideID](BIS_fnc_sideID "BIS fnc sideID")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_objectSide&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Apr 01, 2020 - 17:25 (UTC)
:   When using this to get the side of vehicle drivers, be aware that when the boolean parameter is true, empty vehicles will return their driver as east.
    The same vehicle, when the boolean parameter is false, will return "UNKNOWN"

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_objectSide&oldid=341640>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Sides](offline_stub "Category:Function Group: Sides")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")