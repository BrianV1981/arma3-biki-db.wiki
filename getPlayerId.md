From Bohemia Interactive Community

(Redirected from [getPlayerId](index "getPlayerId"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Returns user DirectPlay ID, which can be used with [getUserInfo](getUserInfo "getUserInfo"), and is found in [allMapMarkers](allMapMarkers "allMapMarkers") results and in some [mission event handlers](Arma_3__Mission_Event_Handlers "Arma 3: Mission Event Handlers") such as [PlayerConnected](Arma_3__Mission_Event_Handlers#PlayerConnected "Arma 3: Mission Event Handlers").

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Markers](offline_stub "Category:Command Group: Markers")

### Syntax

Syntax:
:   getPlayerID unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [String](String "String") - "-1" if object is not a [player](isPlayer "isPlayer")

### Examples

Example 1:
:   getPlayerID <player>;

### Additional Information

See also:
:   [allUsers](allUsers "allUsers") [getUserInfo](getUserInfo "getUserInfo") [createMarker](createMarker "createMarker") [createMarkerLocal](createMarkerLocal "createMarkerLocal") [getObjectID](getObjectID "getObjectID")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getPlayerID&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getPlayerID&oldid=310153>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")