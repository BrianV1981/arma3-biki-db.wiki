From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets marker draw priority. Higher priority markers are drawn on top. Default priority is 0.

    ⚠

    Be aware that this command has **local** effect despite the command name missing the word **local**!

Problems:
:   setMarkerDrawPriority sorts [allMapMarkers](allMapMarkers "allMapMarkers") from least to most priority. Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [createMarker](createMarker "createMarker")/[createMarkerLocal](createMarkerLocal "createMarkerLocal") did **not** care about drawing priority and added the created marker to the end of the array, making it top priority. Running setMarkerDrawPriority again sorted this issue.

Groups:
:   [Markers](offline_stub "Category:Command Group: Markers")

### Syntax

Syntax:
:   markerName setMarkerDrawPriority priority

Parameters:
:   markerName: [String](String "String")
:   priority: [Number](Number "Number") - draw priority

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   "MarkerOne" setMarkerDrawPriority 0.5;

Example 2:
:   "MarkerTwo" setMarkerDrawPriority -2.1;

### Additional Information

See also:
:   [markerDrawPriority](markerDrawPriority "markerDrawPriority") [setMarkerType](setMarkerType "setMarkerType") [setMarkerTypeLocal](setMarkerTypeLocal "setMarkerTypeLocal") [markerType](markerType "markerType") [setMarkerAlphaLocal](setMarkerAlphaLocal "setMarkerAlphaLocal") [setMarkerBrush](setMarkerBrush "setMarkerBrush") [setMarkerColor](setMarkerColor "setMarkerColor") [setMarkerDir](setMarkerDir "setMarkerDir") [setMarkerPos](setMarkerPos "setMarkerPos") [setMarkerShape](setMarkerShape "setMarkerShape") [setMarkerSize](setMarkerSize "setMarkerSize") [setMarkerText](setMarkerText "setMarkerText") [createMarker](createMarker "createMarker") [CfgMarkers](CfgMarkers "CfgMarkers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setMarkerDrawPriority&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setMarkerDrawPriority&oldid=373673>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")