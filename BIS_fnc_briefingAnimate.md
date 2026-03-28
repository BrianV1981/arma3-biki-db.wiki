From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

Hover & click on the images for description

### Description

Description:
:   Animate briefing markers.

Execution:
:   [call](call "call")

Groups:
:   [Briefing](offline_stub "Category:Function Group: Briefing")

### Syntax

Syntax:
:   [markerName, stepId, delay] call BIS_fnc_briefingAnimate

Parameters:
:   markerName: [String](String "String") - marker to animate
:   stepId: [Number](Number "Number") - step ID (steps are invisible markers named <*markerName*>_<*stepId*>)
:   delay: [String](String "String") - commit time (transition duration)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // given you have 6 markers:
    // - "myMarker"
    // - "myMarker_0"
    // - "myMarker_1"
    // - "myMarker_2"
    // - "myMarker_3"
    // - "myMarker_4"
    <for> "_i" <from> 0 <to> 4 <do> {
    <private> _commit [=](a___b) 1;
    ["myMarker", 5, _commit] <call> BIS_fnc_briefingAnimate;
    <sleep> _commit;
    };

### Additional Information

See also:
:   [BIS_fnc_briefingInit](BIS_fnc_briefingInit "BIS fnc briefingInit")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_briefingAnimate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_briefingAnimate&oldid=327693>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Briefing](offline_stub "Category:Function Group: Briefing")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")