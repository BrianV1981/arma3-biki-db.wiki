From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   This function will make weapon team pack a static weapon. The weapon crew will pack carried weapon (or given weapon if different) and follow leader. Requires three personnel in the team: Team Leader, Gunner and Asst. Gunner. This function is MP compatible
      
      
    When the weapon is packed, scripted EH "StaticWeaponPacked" is called with the following params:

    * [group, leader, gunner, assistant, weaponBag, tripodBag]

    ⓘ

    If a unit flees, all bets are off and the function will exit leaving units on their own. To guarantee weapon disassembly, make sure the group has maximum courage

    _group <allowFleeing> 0;

Execution:
:   [call](call "call")

Groups:
:   [Weapons](offline_stub "Category:Function Group: Weapons")

### Syntax

Syntax:
:   [group, weapon, leaderPos] call BIS_fnc_packStaticWeapon

Parameters:
:   group: [Group](Group "Group") or [Object](Object "Object") - the support team group or a unit from this group
:   weapon: [Object](Object "Object") - (Optional) weapon to pack. If [nil](nil "nil"), current group weapon is packed
:   leaderPos: [Array](Array "Array"), [String](String "String") or [Object](Object "Object") - (Optional) position, object or marker to which the group leader should move after the weapon is packed. By default the group will resume on to the next assigned waypoint. If this param is provided, group will not go to the next waypoint and will move to given position instead

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [leader1] <call> BIS_fnc_packStaticWeapon;

Example 2:
:   group1 <allowFleeing> 0;
    [group1, <nil>, "leaderpos_marker"] <call> BIS_fnc_packStaticWeapon;

### Additional Information

See also:
:   [BIS_fnc_unpackStaticWeapon](BIS_fnc_unpackStaticWeapon "BIS fnc unpackStaticWeapon") [BIS_fnc_addScriptedEventHandler](BIS_fnc_addScriptedEventHandler "BIS fnc addScriptedEventHandler")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_packStaticWeapon&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jan 06, 2017 - 23:23 (UTC)
:   The following script will create a group consisting of a Team Leader, Gunner and Asst. Gunner and give the group 2 random MOVE waypoints.
    After the group reached the 1st waypoint, waypoint statement will execute [BIS_fnc_unpackStaticWeapon](BIS_fnc_unpackStaticWeapon "BIS fnc unpackStaticWeapon") and the group will stop and unpack static weapon, while leader is given random position to go to.
    After 7 seconds the BIS_fnc_packStaticWeapon is executed and the group packs and heads to 2nd waypoint.

    <private> _group [=](a___b) <createGroup> <west>;
    <private> _pos [=](a___b) <player> <getRelPos> [20, 0];
    <private> _randomDir [=](a___b) <random> 360;
    <private> _wp1 [=](a___b) _group <addWaypoint> [_pos <getPos> [20, _randomDir], 10];
    _wp1 <setWaypointType> "MOVE";
    _wp1 <setWaypointStatements> ["true", "
    group this allowFleeing 0;
    [group this, 'StaticWeaponUnpacked', {
    _this spawn
    {
    sleep 7;
    [_this select 0] call BIS_fnc_packStaticWeapon;
    };
    }] call BIS_fnc_addScriptedEventHandler;
    [
    this,
    this,
    this getPos [1000, random 360],
    this getPos [10, 0]
    ] call BIS_fnc_unpackStaticWeapon;
    "];
    <private> _wp2 [=](a___b) _group <addWaypoint> [_pos <getPos> [20, _randomDir <-> 180], 10];
    _wp2 <setWaypointType> "MOVE";
    <private> _leader [=](a___b) _group <createUnit> ["B_Soldier_TL_F", _pos, [], 0, "NONE"];
    <private> _gunner [=](a___b) _group <createUnit> ["B_Support_GMG_F", _pos, [], 0, "NONE"];
    <private> _assistant [=](a___b) _group <createUnit> ["B_Support_AMG_F", _pos, [], 0, "NONE"];
    <units> _group <doFollow> _leader;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_packStaticWeapon&oldid=352142>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Weapons](offline_stub "Category:Function Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")