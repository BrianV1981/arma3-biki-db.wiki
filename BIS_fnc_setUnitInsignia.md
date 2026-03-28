From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.24") [1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets unit insignia (e.g., shoulder insignia on soldiers). See [Arma 3: Unit Insignia](Arma_3__Unit_Insignia "Arma 3: Unit Insignia") for more details and a list of official insignias.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [target, className] call BIS_fnc_setUnitInsignia

Parameters:
:   target: [Object](Object "Object") - unit to which the insignia is going to be attached
:   class: [String](String "String") - CfgUnitInsignia class name to use. Use an empty string to remove the current insignia.

Return Value:
:   [Boolean](Boolean "Boolean") - returns [true](true "true") if successful.

### Examples

Example 1:
:   Place insignia:

    [<player>, "111thID"] <call> BIS_fnc_setUnitInsignia;

Example 2:
:   Remove insignia:

    [<player>, ""] <call> BIS_fnc_setUnitInsignia;

### Additional Information

See also:
:   [BIS_fnc_getUnitInsignia](BIS_fnc_getUnitInsignia "BIS fnc getUnitInsignia")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setUnitInsignia&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Aug 09, 2016 - 05:26 (UTC)
:   In [Arma 3: Unit Insignia](Arma_3__Unit_Insignia "Arma 3: Unit Insignia"), you can read:

    «

    « You can add a new insignia in Config.cpp and Description.ext. »

    If it is possible to add a cfgUnitInsignia class in a description.ext, please note that the path of the texture differs for server and client in MP environment.
    Config.cpp (addon) is more reliable. Description.ext, in this case, should be used for SP mission only.  
    This function calls [setObjectTextureGlobal](setObjectTextureGlobal "setObjectTextureGlobal"), which is a broken command in MP (see feedback tracker) August 2016.

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Jun 21, 2021 - 21:51 (UTC)
:   To set the insignia after respawn, add this code to [initPlayerLocal.sqf](Event_Scripts#initPlayerLocal.sqf "Event Scripts")

    <params> ["_player"];
    _player <addMPEventHandler> ["MPRespawn", {
    <params> ["_unit", "_corpse"];
    <private> _insignia [=](a___b) [_corpse] <call> <BIS_fnc_getUnitInsignia>;
    [_unit, _insignia] <spawn> {
    <params> ["_unit", "_insignia"];
    <sleep> 1;
    <isNil> {
    _unit <setVariable> ["BIS_fnc_setUnitInsignia_class", <nil>]; // you can also do [_unit, ""] call BIS_fnc_setUnitInsignia, but this way is faster (plus no network traffic)
    [_unit, _insignia] <call> BIS_fnc_setUnitInsignia;
    };
    };
    }];

    Notice that the previous insignia has been **cleared** first to make the change happen (possibly a bug as of Arma 3 v2.05)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setUnitInsignia&oldid=349043>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")