From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds icon to a group leader. Returns icon ID, Control icons visibility with [setGroupIconsVisible](setGroupIconsVisible "setGroupIconsVisible"). Since Arma 3 v2.22 the offset can be set separately for 2d and 3d.

Problems:
:   The icons will be hidden again after switching to a different unit via [teamSwitch](teamSwitch "teamSwitch"). Execute <setGroupIconsVisible> [<true>, <true>]; <setGroupIconsSelectable> <true>; to make them visible again.

Groups:
:   [High Command](offline_stub "Category:Command Group: High Command")

### Syntax

Syntax:
:   group addGroupIcon [iconClass, offset]

Parameters:
:   group: [Group](Group "Group") - group to which add the icon
:   iconClass: [String](String "String") - class name of an icon from CfgGroupIcons
:   offset: [Array](Array "Array") of [Numbers](Number "Number") - (Optional, default [0,0]) X and Y offsets of the icon in format [offsetX, offsetY, (offsetX3d), (offsetY3d)]

Return Value:
:   [Number](Number "Number") - icon ID

### Examples

Example 1:
:   groupName addGroupIcon ["b_inf", [offsetX, offsetY]];

Example 2:
:   Show text

    // enable icons in 2D and 3D
    <setGroupIconsVisible> [<true>, <true>];
    <setGroupIconsSelectable> <true>;
    // add the icon for all existing groups
    <allGroups> <apply>
    {
    <private> _icon [=](a___b) ["o_inf", "b_inf", "n_inf", "c_unknown"] <select> (<side> [_x](Magic_Variables#x) <call> <BIS_fnc_sideID>);
    <private> _color [=](a___b) [<side> [_x](Magic_Variables#x), <false>] <call> <BIS_fnc_sideColor>;
    [_x](Magic_Variables#x) addGroupIcon [_icon, [0, 0]];
    [_x](Magic_Variables#x) <setGroupIconParams> [_color, groupID [_x](Magic_Variables#x), <linearConversion> [1, 15, <count> <units> [_x](Magic_Variables#x), 0.5, 3, <false>], <true>];
    };
    // add group event handler to all existing groups to handle to icon sizing
    <allGroups> <apply>
    {
    [_x](Magic_Variables#x) <addEventHandler> ["UnitLeft",
    {
    <params> ["_group"];
    <getGroupIconParams> <group> <player> <params> ["_color", "_text", "_scale", "_visibility"];
    _group <setGroupIconParams> [_color, _text, <linearConversion> [1, 15, <count> <units> _group, 0.5, 2, <true>], _visibility];
    }];
    };
    // add the icons whenever a group gets created
    <addMissionEventHandler> ["GroupCreated",
    {
    <params> ["_group"];
    _group <spawn>
    {
    <params> ["_group"];
    <private> _start [=](a___b) <diag_tickTime>;
    <waitUntil> {<sleep> 1; <units> _group <isNotEqualTo> [] [||](a_or_b) <diag_tickTime> <-> _start [>](a_greater_b) 5};
    <if> (<units> _group <isEqualTo> []) <exitWith> {};
    <private> _icon [=](a___b) ["o_inf", "b_inf", "n_inf", "c_unknown"] <select> (<side> _group <call> <BIS_fnc_sideID>);
    <private> _color [=](a___b) [<side> _group, <false>] <call> <BIS_fnc_sideColor>;
    _group addGroupIcon [_icon, [0, 0]];
    // scale icon depending on group size
    _group <setGroupIconParams> [_color, groupID _group, <linearConversion> [1, 15, <count> <units> _group, 0.5, 2, <true>], <true>];
    _group <addEventHandler> ["UnitLeft",
    {
    <params> ["_group"];
    <getGroupIconParams> <group> <player> <params> ["_color", "_text", "_scale", "_visibility"];
    _group <setGroupIconParams> [_color, _text, <linearConversion> [1, 15, <count> <units> _group, 0.5, 2, <true>], _visibility];
    }];
    };
    }];
    // show group info when hovering over an icon (2D/3D)
    <addMissionEventHandler> ["GroupIconOverEnter",
    {
    <params>
    [
    "_is3D", "_group", "_waypointId",
    "_posX", "_posY",
    "_shift", "_control", "_alt"
    ];
    <hintSilent> <parseText> <format>
    [
    "<t align='left' font='EtelkaMonospacePro'><br/><t size='1.2'>General Information:</t><br/>Callsign: %1<br/>Leader: %2<br/>No. of Units: %3<br/>Delete when Empty: %4<br/><br/><t size='1.2'>Group Status:</t><br/>Health: %5<br/>Fleeing: %6<br/>Attack Enabled: %7<br/>Combat Behaviour: %8<br/>Combat Mode: %9<br/>Formation: %10<br/>Speed: %11<br/><br/><t size='1.2'>Waypoints:</t><br/>No. of Waypoints: %12<br/>Current Waypoint: %13<br/>Speed: %14</t>",
    <format> ["%1 (%2)",groupID _group, <if> (<vehicle> <leader> _group <isNotEqualTo> <leader> _group) <then> {[<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) <typeOf> <vehicle> <leader> _group] <call> <BIS_fnc_displayName>} <else> {"-"}],
    <name> <leader> _group,
    <count> <units> _group,
    <isGroupDeletedWhenEmpty> _group,
    <units> _group <apply> {<str> <round> ((1 <-> <damage> [_x](Magic_Variables#x))[*](a___b) 100) [+](_) " %"},
    <fleeing> <leader> [_x](Magic_Variables#x),
    <attackEnabled> _group,
    <combatBehaviour> _group,
    <combatMode> _group,
    <formation> _group,
    <speedMode> _group,
    <count> <waypoints> _group,
    <waypointType> [_group, <currentWaypoint> _group],
    <units> _group <apply> {<str> <round> <speed> [_x](Magic_Variables#x) [+](_) " km/h"}
    ];
    <if> [!](__a)(_group <getVariable> ["IconEnlarged", <false>]) <then>
    {
    _group <setVariable> ["IconEnlarged", <true>];
    <getGroupIconParams> _group <params> ["_color", "_text", "_scale", "_visibility"];
    _group <setGroupIconParams> [_color, _text, _scale [*](a___b) 1.25, _visibility];
    };
    }];
    // remove the hint whenever the mouse is leaving the icon area (2D/3D)
    <addMissionEventHandler> ["GroupIconOverLeave",
    {
    <params>
    [
    "_is3D", "_group", "_waypointId",
    "_posX", "_posY",
    "_shift", "_control", "_alt"
    ];
    <hintSilent> "";
    <if> (_group <getVariable> ["IconEnlarged", <false>]) <then>
    {
    _group <setVariable> ["IconEnlarged", <false>];
    <getGroupIconParams> _group <params> ["_color", "_text", "_scale", "_visibility"];
    _group <setGroupIconParams> [_color, _text, <linearConversion> [1, 15, <count> <units> _group, 0.5, 2, <true>], _visibility];
    };
    }];
    // delete group and its units when clicking on the icon
    <addMissionEventHandler> ["GroupIconClick",
    {
    <params>
    [
    "_is3D", "_group", "_waypointId",
    "_mouseButton", "_posX", "_posY",
    "_shift", "_control", "_alt"
    ];
    <if> ([!](__a)_shift [&&](a____b) _control [&&](a____b) [!](__a)_alt) <then>
    {
    <units> _group <apply> {<deleteVehicle> [_x](Magic_Variables#x)};
    <deleteGroup> _group;
    };
    }];

    [↑ Back to spoiler's top](#bikisp69c179b0cce15)

### Additional Information

See also:
:   [clearGroupIcons](clearGroupIcons "clearGroupIcons") [getGroupIcon](getGroupIcon "getGroupIcon") [getGroupIcons](getGroupIcons "getGroupIcons") [getGroupIconParams](getGroupIconParams "getGroupIconParams") [groupIconSelectable](groupIconSelectable "groupIconSelectable") [groupIconsVisible](groupIconsVisible "groupIconsVisible") [onGroupIconClick](onGroupIconClick "onGroupIconClick") [removeGroupIcon](removeGroupIcon "removeGroupIcon") [setGroupIcon](setGroupIcon "setGroupIcon") [setGroupIconParams](setGroupIconParams "setGroupIconParams") [setGroupIconsSelectable](setGroupIconsSelectable "setGroupIconsSelectable") [setGroupIconsVisible](setGroupIconsVisible "setGroupIconsVisible")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addGroupIcon&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addGroupIcon&oldid=376587>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: High Command](offline_stub "Category:Command Group: High Command")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")