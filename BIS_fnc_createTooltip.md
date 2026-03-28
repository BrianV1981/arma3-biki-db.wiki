From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

Hover & click on the images for description

### Description

Description:
:   Shows group tooltip. Adapted for Tac Ops DLC for use in the animated briefings.

    [![a3 bis fnc createTooltip.jpg](/wikidata/images/thumb/7/7e/a3_bis_fnc_createTooltip.jpg/300px-a3_bis_fnc_createTooltip.jpg)](offline_stub)

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [input, display, mousePos] call BIS_fnc_createTooltip

Parameters:
:   input: [Array](Array "Array") format [config, parameters]:

    * config: [Config](Config "Config") - group from CfgORBAT
    * parameters: [Array](Array "Array") - group params returned by [BIS_fnc_ORBATGetGroupParams](BIS_fnc_ORBATGetGroupParams "BIS fnc ORBATGetGroupParams")
:   display: [Display](Display "Display") - display where tooltip controls group is created
:   mousePos: [Array](Array "Array") - mouse position in format [x, y]

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   // enable icons in 2D and 3D
    <setGroupIconsVisible> [<true>, <true>];
    <setGroupIconsSelectable> <true>;
    // add the icon for all existing groups
    <private> _group [=](a___b) <group> <player>;
    <private> _color [=](a___b) [<side> _group, <false>] <call> <BIS_fnc_sideColor>;
    _group <addGroupIcon> ["o_inf", [0, 0]];
    _group <setGroupIconParams> [_color, groupID _group, 1, <true>];
    // show tooltip when hovering over group icon of player group
    <addMissionEventHandler> ["GroupIconOverEnter",
    {
    [<configFile> [>>](config_greater_greater_name) "CfgORBAT" [>>](config_greater_greater_name) "BIS" [>>](config_greater_greater_name) "I_AAF", <findDisplay> 12, <getMousePosition>] <call> BIS_fnc_createTooltip;
    }];
    // remove tooltip when leaving group icon area
    <addMissionEventHandler> ["GroupIconOverLeave",
    {
    [<nil>, <findDisplay> 12, <getMousePosition>] <call> BIS_fnc_createTooltip;
    }];

Example 2:
:   <private> _marker [=](a___b) <createMarker> ["marker_0", [<worldSize> [/](a___b) 2, <worldSize> [/](a___b) 2]];
    _marker <setMarkerType> "flag_Germany";
    _marker <setMarkerText> "GERMANY";
    _marker [=](a___b) <createMarker> ["marker_1", [<worldSize> [/](a___b) 1.5, <worldSize> [/](a___b) 1.5]];
    _marker <setMarkerType> "flag_Altis";
    _marker <setMarkerText> "ALTIS";
    <findDisplay> 12 <displayCtrl> 51 <ctrlAddEventHandler>
    [
    "draw",
    {
    <params> ["_ctrlMap"];
    <ctrlMapMouseOver> _ctrlMap <params> [["_type", ""], ["_markerName", ""]];
    <if> (_type [==](a____b) "marker") <then>
    {
    <private> _markerTexture [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "CfgMarkers" [>>](config_greater_greater_name) <markerType> _markerName [>>](config_greater_greater_name) "icon");
    <private> _markerText [=](a___b) <markerText> _markerName;
    [[<nil>, <nil>, _markerName, <nil>, _markerTexture, <nil>, <nil>, <nil>, _markerText, <nil>, <nil>, "Some Description"], <findDisplay> 12, <getMousePosition>] <call> BIS_fnc_createTooltip;
    }
    <else>
    {
    [<nil>, <findDisplay> 12, <getMousePosition>] <call> BIS_fnc_createTooltip;
    };
    }
    ];

### Additional Information

See also:
:   [BIS_fnc_ORBATGetGroupParams](BIS_fnc_ORBATGetGroupParams "BIS fnc ORBATGetGroupParams")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_createTooltip&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_createTooltip&oldid=352466>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")