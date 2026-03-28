From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

Hover & click on the images for description

### Description

Description:
:   Sets a guided munition target position.
    The munition must have manualControl config entry to use this command.
    The target position has to be inside the missile's configured targeting cone for the command to work.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   munition setMissileTargetPos position

Parameters:
:   munition: [Object](Object "Object")
:   position: [PositionATL](Position#PositionATL "Position")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   missile1 setMissileTargetPos <unitAimPosition> tank1;

Example 2:
:   <private> _missile [=](a___b) <createVehicle> ["M_Scalpel_AT", <player> <modelToWorld> [0,0,100], [], 0, "CAN_COLLIDE"];
    _missile setMissileTargetPos (<player> <modelToWorld> [0,100,0]);

### Additional Information

See also:
:   [missileTargetPos](missileTargetPos "missileTargetPos") [setMissileTarget](setMissileTarget "setMissileTarget") [missileTarget](missileTarget "missileTarget") [missileState](missileState "missileState")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setMissileTargetPos&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Benargee](offline_stub "User:Benargee") - [c](offline_stub "Special:Contributions/Benargee")
:   Posted on Apr 13, 2020 - 06:04 (UTC)
:   To get list of compatible missiles with `manualControl = 1`, use the below script and paste the clipboard results to a text editor.

    <private> _cfgCount [=](a___b) <count> (configfile [>>](config_greater_greater_name) "CfgAmmo");
    <private> _pasteStr [=](a___b) "";
    <for> "_x" <from> 0 <to> (_cfgCount <-> 1) <do> {
    _cfg [=](a___b) (<configFile> [>>](config_greater_greater_name) "CfgAmmo") <select> [_x](Magic_Variables#x);
    _ammoClassName [=](a___b) <configName> _cfg;
    <private> _manCtrl [=](a___b) <getNumber> (<configFile> [>>](config_greater_greater_name) "CfgAmmo" [>>](config_greater_greater_name) _ammoClassName [>>](config_greater_greater_name) "manualControl");
    <if> (_manCtrl [>](a_greater_b) 0) <then> {
    _pasteStr [=](a___b) _pasteStr [+](_) _ammoClassName [+](_) <endl>;
    };
    };
    <copyToClipboard> _pasteStr;

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Aug 12, 2022 - 22:06 (UTC)
:   Tested with a player-controlled AH-99 firing DAGR, a civilian helicopter named heli above water/land, and the following code:

    <if> ([!](__a)<isNil> "EH") <then>
    {
    <vehicle> <player> <removeEventHandler> ["Fired", EH];
    };
    EH [=](a___b) <vehicle> <player> <addEventHandler> ["Fired", {
    <params> ["_unit", "_weapon", "_muzzle", "_mode", "_ammo", "_magazine", "_missile", "_gunner"];
    _missile setMissileTargetPos <getPosATL> heli; // changing here getPosATL / getPosASL / getPos
    <systemChat> <str> [_missile, <missileTarget> _missile, <missileTargetPos> _missile];
    }];

Retrieved from "<https://community.bistudio.com/wiki?title=setMissileTargetPos&oldid=377534>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")