From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")

Hover & click on the images for description

### Description

Description:
:   Spawns an agent that will execute an AI path calculation and fire the "PathCalculated"  [event handler](Arma_3__Event_Handlers#PathCalculated "Arma 3: Event Handlers").
    The vehicle type to simulate could be one of the following presets:

    * "man": C_man_1
    * "car": C_Offroad_01_F
    * "tank": B_MBT_01_cannon_F
    * "wheeled_APC": B_APC_Tracked_01_rcws_F
    * "boat": C_Rubberboat
    * "plane": B_Plane_CAS_01_dynamicLoadout_F
    * "helicopter": B_Heli_Light_01_F

    If the given vehicle type is not one of the above presets, the exact given type is used.

    ⚠

    In order to guarantee that the event handler is added to the result of this command before the path is calculated, use [isNil](isNil "isNil") to run the code in an [Unscheduled Environment](Scheduler#Unscheduled_Environment "Scheduler"):

    <isNil> { calculatePath ["man", "safe", _startPos, _endPos] <addEventHandler> ["PathCalculated", { <hint> <str> [_this](Magic_Variables#this) }] };

    ⓘ

    If an exact path is desired, it is recommended to avoid this command and simply use the [PathCalculated](Arma_3__Event_Handlers#PathCalculated "Arma 3: Event Handlers") event handler.
    Paths to long distances are typically calculated in segments. This command only gives the first calculated segment.

Problems:
:   For some unknown reason, the "PathCalculated" Event Handler is fired twice, first with the calculated path and second with an array consisting of 2 elements, which are identical and are equal to the end point.
    See **[Example 3 & 4](#Examples)** for a workaround.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   calculatePath [type, behaviour, from, to]

Parameters:
:   type: [String](String "String") - vehicle type to simulate (see description)
:   behaviour: [String](String "String") - AI [behaviour](behaviour "behaviour"), one of "CARELESS", "SAFE", "AWARE", "COMBAT" or "STEALTH"
:   from: [Array](Array "Array") - start position in format [x,y,z]
:   to: [Array](Array "Array") - end position in format [x,y,z]

Return Value:
:   [Object](Object "Object") - the agent to [add](addEventHandler "addEventHandler") the ["PathCalculated" Event Handler](Arma_3__Event_Handlers#PathCalculated "Arma 3: Event Handlers") to.

### Examples

Example 1:
:   calculatePath ["car", "safe", [2150.67,5778.19,0], [2184.11,5802.28,0]];

Example 2:
:   Draws the path from South West to North East of Agia Marina:

    (calculatePath ["man", "safe", [2832.9,5927.79,0], [3107.46,6036.61,0]]) <addEventHandler> ["PathCalculated", {
    {
    <private> _marker [=](a___b) <createMarker> ["marker" [+](_) <str> [_forEachIndex](Magic_Variables#forEachIndex), [_x](Magic_Variables#x)];
    _marker <setMarkerType> "mil_dot";
    _marker <setMarkerText> <str> [_forEachIndex](Magic_Variables#forEachIndex);
    } <forEach> ([_this](Magic_Variables#this) <select> 1);
    }];

Example 3:
:   Alternative usage of calculatePath functionality that is free of the double execution bug (and calculatePath command):

    <private> _agent [=](a___b) <createAgent> [<typeOf> <player>, <position> <player>, [], 0, "NONE"];
    _agent <addEventHandler> ["PathCalculated",
    {
    {
    <private> _marker [=](a___b) <createMarker> ["marker" [+](_) <str> [_forEachIndex](Magic_Variables#forEachIndex), [_x](Magic_Variables#x)];
    _marker <setMarkerType> "mil_dot";
    _marker <setMarkerText> <str> [_forEachIndex](Magic_Variables#forEachIndex);
    }
    <forEach> ([_this](Magic_Variables#this) <select> 1);
    }];
    _agent <setDestination> [<player> <getRelPos> [500, 0], "LEADER PLANNED", <true>];

Example 4:
:   Same as above but for a vehicle:

    <private> _agent [=](a___b) <createAgent> [<typeOf> <player>, <position> <player>, [], 0, "NONE"];
    <private> _car [=](a___b) "B_Quadbike_01_F" <createVehicle> <position> <player>;
    _agent <moveInDriver> _car;
    _agent <addEventHandler> ["PathCalculated",
    {
    {
    <private> _marker [=](a___b) <createMarker> ["marker" [+](_) <str> [_forEachIndex](Magic_Variables#forEachIndex), [_x](Magic_Variables#x)];
    _marker <setMarkerType> "mil_dot";
    _marker <setMarkerText> <str> [_forEachIndex](Magic_Variables#forEachIndex);
    }
    <forEach> ([_this](Magic_Variables#this) <select> 1);
    }];
    _agent <setDestination> [<player> <getRelPos> [500, 0], "LEADER PLANNED", <true>];

### Additional Information

See also:
:   [setDriveOnPath](setDriveOnPath "setDriveOnPath") [setDestination](setDestination "setDestination")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=calculatePath&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Jun 06, 2019 - 10:28 (UTC)
:   When using this command to get the predicted path of vehicles driving and having them stay on roads (not go cross country) is important,
    the best vehicle to use is "wheeled_APC" and careless [behaviour](behaviour "behaviour").

Retrieved from "<https://community.bistudio.com/wiki?title=calculatePath&oldid=376951>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")