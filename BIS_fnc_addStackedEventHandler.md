From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   🕖

    This information is **obsolete** as of Arma 3 v1.58. Reason: [Arma 3: Mission Event Handlers](Arma_3__Mission_Event_Handlers "Arma 3: Mission Event Handlers") should be used instead.

    Stacks an event handler. All event handlers accept user arguments, which are passed to the EH code in _this variable. If the EH has own params returned in _this variable as well, user arguments are appended to the end of _this array. Note that if you try to add an empty EH, i.e. with empty code, it will simply be ignored.

    Supported Event Handlers

    | Scripted Event Handler | Mission EH Equivalent | Description |
    | --- | --- | --- |
    | "[onEachFrame](onEachFrame "onEachFrame")" | [EachFrame](Arma_3__Mission_Event_Handlers#EachFrame "Arma 3: Mission Event Handlers") | N/A |
    | "[onPlayerConnected](onPlayerConnected "onPlayerConnected")" | [PlayerConnected](Arma_3__Mission_Event_Handlers#PlayerConnected "Arma 3: Mission Event Handlers") | Special variables _id, _uid, _name, _jip, _owner are provided and are available in _this array as well.   <params> ["_id", "_uid", "_name", "_jip", "_owner"]; |
    | "[onPlayerDisconnected](onPlayerDisconnected "onPlayerDisconnected")" | [PlayerDisconnected](Arma_3__Mission_Event_Handlers#PlayerDisconnected "Arma 3: Mission Event Handlers") |
    | "[onMapSingleClick](onMapSingleClick "onMapSingleClick")" | [MapSingleClick](Arma_3__Mission_Event_Handlers#MapSingleClick "Arma 3: Mission Event Handlers") | Special variables _units, _pos, _alt, _shift are provided and are available in _this array as well.   <params> ["_units", "_pos", "_alt", "_shift"]; |
    | "[onPreloadStarted](onPreloadStarted "onPreloadStarted")" | [PreloadStarted](Arma_3__Mission_Event_Handlers#PreloadStarted "Arma 3: Mission Event Handlers") | N/A |
    | "[onPreloadFinished](onPreloadFinished "onPreloadFinished")" | [PreloadFinished](Arma_3__Mission_Event_Handlers#PreloadFinished "Arma 3: Mission Event Handlers") | N/A |

Execution:
:   [call](call "call")

Multiplayer:
:   This command has the same locality as [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler").

Groups:
:   [Event Handlers](offline_stub "Category:Function Group: Event Handlers")

### Syntax

Syntax:
:   [id, event, code, arguments] call BIS_fnc_addStackedEventHandler

Parameters:
:   id: [String](String "String") - custom id, a unique identifier. Adding same type of EH with the same id will overwrite existing
:   event: [String](String "String") - event handler name, see description for supported EHs
:   code: [Code](Code "Code") or [String](String "String"). The [String](String "String") is treated as function name
:   arguments: [Array](Array "Array") of [Anything](Anything "Anything") - arguments to make available in code in _this array

Return Value:
:   [String](String "String") - custom id on success or "" on failure

### Examples

Example 1:
:   ["someId", "onEachFrame", { <hintSilent> <str> <time> }] <call> BIS_fnc_addStackedEventHandler;

Example 2:
:   ["someId", "onEachFrame", {<hintSilent> <str> <position> ([_this](Magic_Variables#this) <select> 0)}, [<player>]] <call> BIS_fnc_addStackedEventHandler;

Example 3:
:   <private> _eventName [=](a___b) "OnEachFrame";
    <missionNamespace> <getVariable> [<format> ["BIS_stackedEventHandlers_%1", _eventName], []]; // gets an array with all existing ids

### Additional Information

See also:
:   [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler") [BIS_fnc_removeStackedEventHandler](BIS_fnc_removeStackedEventHandler "BIS fnc removeStackedEventHandler")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_addStackedEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Jun 25, 2014 - 12:08 (UTC)
:   Stacking all the code into one PFH will be less demanding than separated calling within multiple PFH, e.g:

    {
    [<format> ["%1", [_forEachIndex](Magic_Variables#forEachIndex)], "onEachFrame", _code, [[_x](Magic_Variables#x)]] <call> BIS_fnc_addStackedEventHandler;
    } <forEach> [var0, var1, varN, var100]; // pretty demanding

    [_id, "onEachFrame", {
    { [_x](Magic_Variables#x) <call> _code } <forEach> [var0, var1, varN, var100];
    }] <call> BIS_fnc_addStackedEventHandler; // faster, only one event

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_addStackedEventHandler&oldid=330780>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Event Handlers](offline_stub "Category:Function Group: Event Handlers")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")