From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Universal system for playing sequential events defined by time.

    ⓘ

    *codeInterrupt* and *codeEnd* are [called](call "call") while the code in the timeline is [spawned](spawn "spawn").

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Timeline](offline_stub "Category:Function Group: Timeline")[Systems](offline_stub "Category:Function Group: Systems")

### Syntax

Syntax:
:   [timeline, index, music, codeInterrupt, codeEnd] call BIS_fnc_eventTimeline

Parameters:
:   timeline: [Array](Array "Array") - timeline in format [[1.0, {code}], [2.0, {code}], [2.3, {code}], [4.7, {code}]]
:   index: [Number](Number "Number") - (Optional, default 0) index of the event to play
:   music: [String](String "String") - (Optional, default "") music to be played which will provide the sync time for the timeline
:   codeInterrupt: [Code](Code "Code") - (Optional, default
    <params> ["_pointer", "_baseTime", "_evenTime"];
    ["Timeline interrupted while playing event nr.: %1 (%2)", _pointer, _baseTime [+](_) _eventTime] <call> <BIS_fnc_logFormat>;)  
    Code to be executed if the timeline is interrupted with
    <missionNamespace> <setVariable> ["BIS_fnc_eventTimeline_playing", <false>]
:   codeEnd: [Array](Array "Array") or [Code](Code "Code") - (Optional, default [nil](nil "nil")) [Code](Code "Code") or [Array](Array "Array") of codes to be executed once the timeline is finished. The codes are [called](call "call") one after the other.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _timeline [=](a___b)
    [
    [0.0, { <hint> "Start of the Timeline" }],
    [1.0, { <hint> "Event 1" }],
    [3.0, { <hint> "End of the timeline" }]
    ];
    [_timeline, 0, "", { <hint> "Interrupted" }, { <hint> "Timeline done" }] <spawn> BIS_fnc_eventTimeline;

### Additional Information

See also:
:   [BIS_fnc_animatedBriefing](BIS_fnc_animatedBriefing "BIS fnc animatedBriefing")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_eventTimeline&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_eventTimeline&oldid=352082>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Timeline](offline_stub "Category:Function Group: Timeline")
* [Function Group: Systems](offline_stub "Category:Function Group: Systems")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")