From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns all map marker names, including user-placed markers.

    ⓘ

    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58") User-defined markers have the following name format: _USER_DEFINED #<PlayerID>/<MarkerID>/<ChannelID>, where:
      + <PlayerID> - unique network id of the player in [String](String "String") format, also available as [String](String "String") in the 6th param in  ["PlayerConnected"](Arma_3__Mission_Event_Handlers#PlayerConnected "Arma 3: Mission Event Handlers") and ["PlayerDisconnected"](Arma_3__Mission_Event_Handlers#PlayerDisconnected "Arma 3: Mission Event Handlers") Event Handlers
      + <MarkerID> - an incrementing marker counter id
      + <ChannelID> - id of the chat channel in which the marker was placed (see [currentChannel](currentChannel "currentChannel"))
    * To obtain the custom waypoint's (set with `⇧ Shift` + ![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button")) position, see [customWaypointPosition](customWaypointPosition "customWaypointPosition").

Groups:
:   [Markers](offline_stub "Category:Command Group: Markers")

### Syntax

Syntax:
:   allMapMarkers

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   _markers [=](a___b) allMapMarkers; // returns e.g ["marker1", "_USER_DEFINED #2/0"]

Example 2:
:   {
    <private> "_a";
    _a [=](a___b) <toArray> [_x](Magic_Variables#x);
    _a <resize> 15;
    <if> (<toString> _a [==](a____b) "_USER_DEFINED #") <then>
    // or if (_x select [0, 15] == "_USER_DEFINED #") since Arma 3 v1.28
    {
    <deleteMarker> [_x](Magic_Variables#x);
    };
    } <forEach> allMapMarkers;

Example 3:
:   <if> (_someString <in> allMapMarkers) <then>
    {
    <hint> (_someString [+](_) " is an existing marker");
    };

### Additional Information

See also:
:   [createMarker](createMarker "createMarker") [deleteMarker](deleteMarker "deleteMarker") [customWaypointPosition](customWaypointPosition "customWaypointPosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allMapMarkers&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=allMapMarkers&oldid=352645>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")