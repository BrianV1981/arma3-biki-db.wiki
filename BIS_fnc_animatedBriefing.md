From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Plays the Animated Briefings. Basically, it is a wrap function for the [BIS_fnc_eventTimeline](BIS_fnc_eventTimeline "BIS fnc eventTimeline") function.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Systems](offline_stub "Category:Function Group: Systems")[Briefing](offline_stub "Category:Function Group: Briefing")

### Syntax

Syntax:
:   [timeline, indexEvent, music, markersHide, markersShow, endPosition] call BIS_fnc_animatedBriefing

Parameters:
:   timeline: [Array](Array "Array") - array in format [time, code]:

    * time: [Number](Number "Number") - time the code is executed
    * code: [Code](Code "Code") - code executed when *time* is reached
:   indexEvent: [Number](Number "Number") - index of the event to play
:   music: [String](String "String") - (Optional, default "") CfgMusic class
:   markersHide: [Array](Array "Array") - (Optional, default []) array of markers which should be hidden when briefing starts
:   markersShow: [Array](Array "Array") - (Optional, default []) array of markers which should be shown when the briefing is done
:   endPosition: [String](String "String") - (Optional, default "") marker to focus when the briefing is done
:   codeEnd: [Code](Code "Code") - (Optional, default {}) code executed when briefing is done

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // timeline of events
    _timeline [=](a___b) [
    [0.0, { <hint> "Start of the Timeline" }],
    [1.0, { <hint> "Event 1" }],
    [3.0, { <hint> "End of the timeline" }]
    ];
    // get markers to be shown at end by using the layer's name
    <private> _showMarkers [=](a___b) (<getMissionLayerEntities> "showAtEnd") <select> 1;
    // start the Animated Briefing at index 0
    // hide all markers and show the markers from the "showAtEnd" layer after the briefing is done
    // zoom on marker_rect_1 at the end of the briefing
    [_timeline, 0, "", <nil>, <allMapMarkers>, _showMarkers, "marker_rect_1"] <spawn> BIS_fnc_animatedBriefing;
    // Wait until timeline is over
    <waitUntil> { [!](__a)(<missionNamespace> <getVariable> "BIS_fnc_eventTimeline_playing"); };

### Additional Information

See also:
:   [Arma 3: Animated Briefing](Arma_3__Animated_Briefing "Arma 3: Animated Briefing") [BIS_fnc_eventTimeline](BIS_fnc_eventTimeline "BIS fnc eventTimeline")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_animatedBriefing&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_animatedBriefing&oldid=363759>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Systems](offline_stub "Category:Function Group: Systems")
* [Function Group: Briefing](offline_stub "Category:Function Group: Briefing")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")