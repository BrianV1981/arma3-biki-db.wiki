From Bohemia Interactive Community

(Redirected from [BIS fnc StrategicMapOpen](index "BIS fnc StrategicMapOpen"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Creates a strategic map.

    [![A3 strategicMap.jpg](/wikidata/images/thumb/2/2d/A3_strategicMap.jpg/600px-A3_strategicMap.jpg)](offline_stub)

Execution:
:   [call](call "call")

Groups:
:   [Strategic](offline_stub "Category:Function Group: Strategic")

### Syntax

Syntax:
:   [display, pos, missions, ORBATs, markers, images, weather, night, scale, simulation, label, missionName, missionIcon] call BIS_fnc_strategicMapOpen

Parameters:
:   display: [Display](Display "Display") - parent display. When empty, mission display is used.
:   pos: [Array](Array "Array") format [Position](Position "Position") - default view position in format [x,y,y] or [x,y]
:   missions: [Array](Array "Array") - list of missions, each [Array](Array "Array") in format:

    * 0: [Position](Position "Position") - 2D or 3D position of mission
    * 1: [Code](Code "Code") - Expression executed when user clicks on mission icon
    * 2: [String](String "String") - Mission name
    * 3: [String](String "String") - Short description
    * 4: [String](String "String") - Name of mission's player
    * 5: [String](String "String") - Path to overview image
    * 6: [Number](Number "Number") - size multiplier for overview image
    * 7: [Array](Array "Array") - parameters for on-click action. Can be accessed in code with [_this](Magic_Variables#this) [#](a_hash_b) 9
:   ORBATs: [Array](Array "Array") - list of ORBAT, each [Array](Array "Array") in format:

    * 0: [Array](Array "Array") format [Position](Position "Position") - 2D or 3D position
    * 1: [Config](Config "Config") - preview CfgORBAT group
    * 2: [Config](Config "Config") - topmost displayed CfgORBAT group
    * 3: [Array](Array "Array") of [Strings](String "String") - list of allowed tags
    * 4: [String](String "String") - name of mission's player
    * 5: [Number](Number "Number") - maximum number of displayed tiers
:   markers: [Array](Array "Array") of [Strings](String "String") - list of markers revealed in strategic map (will be hidden when map is closed)
:   images: [Array](Array "Array") - list of custom images, each [Array](Array "Array") in format:

    * 0: [String](String "String") - texture path
    * 1: [Array](Array "Array") format [Color (RGBA)](Color "Color")
    * 2: [Array](Array "Array") format [Position](Position "Position") - image position
    * 3: [Number](Number "Number") - image width in meters
    * 4: [Number](Number "Number") - image height in meters
    * 5: [Number](Number "Number") - image angle in degrees
    * 6: [String](String "String") - text displayed next to the image
    * 7: [Boolean](Boolean "Boolean") - [true](true "true") to show shadow
:   weather: [Number](Number "Number") - overcast, from 0 - 1, where 1 means cloudy weather
:   night: [Boolean](Boolean "Boolean") - [true](true "true") for night version of strategic map (darker with blue tone)
:   scale: [Number](Number "Number") - default map scale coeficient (1 is automatic scale)
:   simulation: [Boolean](Boolean "Boolean")] - (Optional, default [false](false "false") [true](true "true") to enable simulation while the map is opened
:   label: [String](String "String") - (Optional, default "Select a mission") bottom bar action label text
:   missionName: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to show icon label as a mission name
:   missionIcon: [String](String "String") - (Optional, default "\A3\Ui_f\data\Map\GroupIcons\badge_rotate_%1_gs.paa") path to mission icon texture

    * %1 - Animation frame from 0-6 (optional)
    * %2 - Index from 1-9 (optional)

Return Value:
:   [Display](Display "Display") - rscDisplayStrategicMap

### Examples

Example 1:
:   [
    <findDisplay> 46,
    [2000,2000,0],
    [
    [
    [2000,2000,0],
    {<systemChat> <format> ["%1",<name> (([_this](Magic_Variables#this) [#](a_hash_b) 9) [#](a_hash_b) 0)]},
    "1st Mission",
    "This is mission one",
    "Name of mission's player",
    "\A3\Data_F_Exp\Logos\arma3_exp_icon_ca.paa",
    1.5,
    [<player>]
    ],
    [
    [1000,1000,0],
    {<systemChat> <format> ["%1",<name> (([_this](Magic_Variables#this) [#](a_hash_b) 9) [#](a_hash_b) 0)]},
    "2nd Mission",
    "This is mission two",
    "Name of mission's player",
    "\A3\Data_F_Argo\Logos\arma3_argo_logoTitle_ca.paa",
    1.5,
    [<player>]
    ]
    ],
    [
    [
    [3000,3000,0],
    <configFile> [>>](config_greater_greater_name) "CfgORBAT" [>>](config_greater_greater_name) "BIS" [>>](config_greater_greater_name) "B_1_A_1_2",
    <configFile> [>>](config_greater_greater_name) "CfgORBAT" [>>](config_greater_greater_name) "BIS" [>>](config_greater_greater_name) "B_1",
    [],
    10
    ]
    ],
    [
    "marker_1",
    "marker_2"
    ],
    [
    [
    "\A3\Ui_f\data\Logos\arma3_white_ca.paa",
    [0,0,0,1],
    [4000,4000,0],
    8,
    8,
    0,
    "Arma 3 Logo",
    <true>
    ]
    ],
    0,
    <false>,
    1,
    <true>,
    "Strategic Map Example",
    <false>,
    "\A3\Ui_f\data\Logos\arma3_white_ca.paa"
    ] <call> BIS_fnc_strategicMapOpen;

### Additional Information

See also:
:   [ORBAT Viewer](ORBAT_Viewer "ORBAT Viewer") [BIS_fnc_ORBATAddGroupOverlay](BIS_fnc_ORBATAddGroupOverlay "BIS fnc ORBATAddGroupOverlay") [BIS_fnc_ORBATAnimate](BIS_fnc_ORBATAnimate "BIS fnc ORBATAnimate") [BIS_fnc_ORBATConfigPreview](BIS_fnc_ORBATConfigPreview "BIS fnc ORBATConfigPreview") [BIS_fnc_ORBATGetGroupParams](BIS_fnc_ORBATGetGroupParams "BIS fnc ORBATGetGroupParams") [BIS_fnc_ORBATOpen](BIS_fnc_ORBATOpen "BIS fnc ORBATOpen") [BIS_fnc_ORBATRemoveGroupOverlay](BIS_fnc_ORBATRemoveGroupOverlay "BIS fnc ORBATRemoveGroupOverlay") [BIS_fnc_ORBATSetGroupFade](BIS_fnc_ORBATSetGroupFade "BIS fnc ORBATSetGroupFade") [BIS_fnc_ORBATSetGroupParams](BIS_fnc_ORBATSetGroupParams "BIS fnc ORBATSetGroupParams") [BIS_fnc_ORBATTooltip](BIS_fnc_ORBATTooltip "BIS fnc ORBATTooltip") [BIS_fnc_strategicMapMouseButtonClick](BIS_fnc_strategicMapMouseButtonClick "BIS fnc strategicMapMouseButtonClick") [BIS_fnc_strategicMapAnimate](BIS_fnc_strategicMapAnimate "BIS fnc strategicMapAnimate")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_strategicMapOpen&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ansin11](offline_stub "User:Ansin11") - [c](offline_stub "Special:Contributions/ansin11")
:   Posted on Mar 31, 2021 - 15:29 (UTC)
:   In order to use an image from the mission folder, the full path to the image has to be provided:

    "images\MyImage.jpg" // Does not work
    ([<str> <missionConfigFile>, 0, -15] <call> <BIS_fnc_trimString>) [+](_) "images\MyImage.jpg" // works
    // edit: since Arma 3 v1.96 getMissionPath is available
    <getMissionPath> "images\MyImage.jpg" // works

[Hamster2k](offline_stub "User:Hamster2k") - [c](offline_stub "Special:Contributions/Hamster2k")
:   Posted on Sep 11, 2025 - 14:34 (UTC)
:   If you want to show the strategic map at the start of the mission by attaching it to the mission display (findDisplay 46;), the mission display needs to be initialized first. You can wait for initialization like this:

    <waitUntil> { [!](__a)<isNull> <findDisplay> 46 };

[Hamster2k](offline_stub "User:Hamster2k") - [c](offline_stub "Special:Contributions/Hamster2k")
:   Posted on Sep 12, 2025 - 19:13 (UTC)
:   If you are using 3D positions for the positions in your _missions array, be aware that the clickable size of the mission on the map gets reduced the further away from 0 your z coordinate is, becoming unclickable at some point. Use a 2D position like this to avoid that issue:

    <private> _position [=](a___b) <getPosWorld> mission1;
    _position2d [=](a___b) [_position <select> 0, _position <select> 1];
    _missions <pushBack> [
    _position2d,
    { /*mission code*/ },
    "My mission",
    "My mission description"
    ];

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_strategicMapOpen&oldid=376191>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Strategic](offline_stub "Category:Function Group: Strategic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")