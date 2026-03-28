From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Timer for VR and time trials. The following [missionNamespace](missionNamespace "missionNamespace") variables can be used:

    * BIS_stopTimer: set to [true](true "true") to stop the timer. Once stopped, the function must be executed again to restart the timer
    * RscFiringDrillTime_current: fill with [Structured Text](Structured_Text "Structured Text") to display text instead of timer (when timer is stopped)
    * RscFiringDrillTime_done: set to [true](true "true") to close the display. ***Stop the timer first***

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [VR](offline_stub "Category:Function Group: VR")

### Syntax

Syntax:
:   [colour] spawn BIS_fnc_VRTimer

Parameters:
:   colour: [String](String "String") (Optional, default (["IGUI", "WARNING_RGB"] <call> <BIS_fnc_displayColorGet>) <call> <BIS_fnc_colorRGBtoHTML>) timer colour in HTML format (#RRGGBB)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [] <spawn> BIS_fnc_VRTimer;

Example 2:
:   "#025D00" <spawn> BIS_fnc_VRTimer;

Example 3:
:   ["#025D00"] <spawn> BIS_fnc_VRTimer;

### Additional Information

See also:
:   [BIS_fnc_displayColorGet](BIS_fnc_displayColorGet "BIS fnc displayColorGet") [BIS_fnc_colorRGBtoHTML](BIS_fnc_colorRGBtoHTML "BIS fnc colorRGBtoHTML")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_VRTimer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jun 04, 2018 - 19:50 (UTC)
:   Here is a countdown, inspired by this function:

    LM_fnc_timeoutCountdown [=](a___b) {
    <params> [
    ["_time", 30, [0]],
    ["_colour", "#FFFFFF", [""]]
    ];
    <private> _timeout [=](a___b) <time> [+](_) [_time](Magic_Variables#time);
    RscFiringDrillTime_done [=](a___b) <false>;
    1 <cutRsc> ["RscFiringDrillTime", "PLAIN"];
    <while> { <time> [<](a_less_b) _timeout } <do>
    {
    <private> _remainingTime [=](a___b) _timeout <-> <time>;
    <private> _timeFormat [=](a___b) [_remainingTime, "MM:SS.MS", <true>] <call> <BIS_fnc_secondsToString>;
    <private> _text [=](a___b) <format> ["<t align='left' color='%1'><img image='%2' />%3:%4<t size='0.8'>.%5</t>",
    _colour,
    "A3\Modules_F_Beta\data\FiringDrills\timer_ca",
    _timeFormat <select> 0,
    _timeFormat <select> 1,
    _timeFormat <select> 2
    ];
    RscFiringDrillTime_current [=](a___b) <parseText> _text;
    <sleep> 0.01;
    };
    <private> _timeFormat [=](a___b) [0, "MM:SS.MS", <true>] <call> <BIS_fnc_secondsToString>;
    RscFiringDrillTime_current [=](a___b) <parseText> <format> ["<t align='left' color='%1'><img image='%2' />%3:%4<t size='0.8'>.%5</t>",
    _colour,
    "A3\Modules_F_Beta\data\FiringDrills\timer_ca",
    _timeFormat <select> 0,
    _timeFormat <select> 1,
    _timeFormat <select> 2];
    <sleep> 4;
    RscFiringDrillTime_done [=](a___b) <true>;
    };

    and to use it:

    [10, "#FF5500"] <spawn> LM_fnc_timeoutCountdown;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_VRTimer&oldid=376474>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: VR](offline_stub "Category:Function Group: VR")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")