From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Function that draws clickable, hoverable and animated icons on the map that execute a user-defined code when pressed.

Execution:
:   [call](call "call")

Groups:
:   [Systems](offline_stub "Category:Function Group: Systems")

### Syntax

Syntax:
:   [area, mapCenter, missionsArray] call BIS_fnc_missionSelector

Parameters:
:   area: [Array](Array "Array") of [Number](Number "Number") - (Optional, default [100,100]) used to determine map's zoom, format [width, height]
:   mapCenter: [Position2D](Position#Introduction "Position") - (Optional, default [0,0]) center position where the map camera will be positioned
:   missionsArray: [Array](Array "Array") - (Optional, default []) list of selectable missions and their parameters, to format [pos, text, tooltip, picture, code]:

    * pos: [Array](Array "Array") - where the clickable marker will be placed
    * text: [String](String "String") - text that should be displayed next to the icon
    * tooltip: [String](String "String") - text to be displayed in the tooltip (on mouse over)
    * picture: [String](String "String") - location of the picture to be displayed in the tooltip
    * code: [Code](Code "Code") - code spawned when the icon is clicked

Return Value:
:   [Number](Number "Number") - index of the chosen mission

### Examples

Example 1:
:   <private> _area [=](a___b) [750, 400];
    <private> _missionsList [=](a___b)
    [
    [
    <getMarkerPos> "BIS_briefMarkerINFANTRY",
    "Infantry",
    "Your mission is to do stuff",
    "AnimBriefing\intro_stage1a_CA.paa",
    { <hint> "infantry mission selected" }
    ],
    [
    <getMarkerPos> "BIS_briefMarkerSPECIALFORCES",
    "Special Forces",
    "Your mission is to do stuff but in a more special way",
    "AnimBriefing\intro_stage1a_CA.paa",
    { <hint> "special forces mission selected" }
    ]
    ];
    <private> _index [=](a___b) [_area, <getMarkerPos> "BIS_cameraCenter", _missionsList] <call> BIS_fnc_missionSelector;
    <private> _missionDetails [=](a___b) _missionsList <select> _index;

### Additional Information

See also:
:   [playMission](playMission "playMission")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_missionSelector&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_missionSelector&oldid=349497>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Systems](offline_stub "Category:Function Group: Systems")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")