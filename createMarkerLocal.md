From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.04") [1.04](offline_stub "Category:Introduced with Armed Assault version 1.04")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") marker at the given position - the marker only exists on the machine that created it. The marker name has to be unique, if a marker with the given name exists, the command will be ignored. Use [deleteMarkerLocal](deleteMarkerLocal "deleteMarkerLocal") to delete a local marker.  
      
    If the position is given in 3D format, z coordinate is stored with the marker and will be used when marker is passed to commands like [createVehicle](createVehicle "createVehicle"), [createUnit](createUnit "createUnit"), [createAgent](createAgent "createAgent"), [createMine](createMine "createMine"), [setVehiclePosition](setVehiclePosition "setVehiclePosition") for example. However [getMarkerPos](getMarkerPos "getMarkerPos") and [markerPos](markerPos "markerPos") will always return 0 for z.

    ⚠

    Local markers have their own set of local commands "xxMarkerxxLocal" to work with. If you use global marker commands on a local marker, the local marker will become **global**.

Multiplayer:
:   createMarkerLocal is local, so it should be used along with the other local commands. For global equivalent use [createMarker](createMarker "createMarker").

Problems:
:   [setMarkerDrawPriority](setMarkerDrawPriority "setMarkerDrawPriority") sorts [allMapMarkers](allMapMarkers "allMapMarkers") from least to most priority. Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [createMarker](createMarker "createMarker")/createMarkerLocal did **not** care about drawing priority and added the created marker to the end of the array, making it top priority. Running [setMarkerDrawPriority](setMarkerDrawPriority "setMarkerDrawPriority") again sorted this issue.

Groups:
:   [Markers](offline_stub "Category:Command Group: Markers")

### Syntax

Syntax:
:   createMarkerLocal [name, position, channel, creator]

Parameters:
:   name: [String](String "String")
:   position: [Array](Array "Array") or [Object](Object "Object") - format position: [Position2D](Position#Introduction "Position"), [PositionAGL](Position#PositionAGL "Position") or [Object](Object "Object") (object's model centre is used (see [getPosWorld](getPosWorld "getPosWorld")))

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
:   channel: [Number](Number "Number") - (Optional)The marker side for multiplayer

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
:   creator: [Object](Object "Object") - (Optional) The marker creator for multiplayer

Return Value:
:   [String](String "String") - the marker's name, or an empty string if the marker name is not unique

### Examples

Example 1:
:   _marker [=](a___b) createMarkerLocal ["Marker1", <position> <player>];

### Additional Information

See also:
:   [allMapMarkers](allMapMarkers "allMapMarkers") [deleteMarkerLocal](deleteMarkerLocal "deleteMarkerLocal") [createMarker](createMarker "createMarker") [setMarkerBrushLocal](setMarkerBrushLocal "setMarkerBrushLocal") [setMarkerColorLocal](setMarkerColorLocal "setMarkerColorLocal") [setMarkerDirLocal](setMarkerDirLocal "setMarkerDirLocal") [setMarkerPosLocal](setMarkerPosLocal "setMarkerPosLocal") [setMarkerShapeLocal](setMarkerShapeLocal "setMarkerShapeLocal") [setMarkerSizeLocal](setMarkerSizeLocal "setMarkerSizeLocal") [setMarkerTextLocal](setMarkerTextLocal "setMarkerTextLocal") [setMarkerTypeLocal](setMarkerTypeLocal "setMarkerTypeLocal") [setMarkerAlphaLocal](setMarkerAlphaLocal "setMarkerAlphaLocal") [deleteMarkerLocal](deleteMarkerLocal "deleteMarkerLocal") [BIS_fnc_markerToString](BIS_fnc_markerToString "BIS fnc markerToString") [BIS_fnc_stringToMarkerLocal](BIS_fnc_stringToMarkerLocal "BIS fnc stringToMarkerLocal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createMarkerLocal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hoz](offline_stub "User:Hoz") - [c](offline_stub "Special:Contributions/Hoz")
:   Posted on Jan 06, 2007 - 17:21 (UTC)
:   To create a marker which is visible on the map you need to define *at least* the following three settings:

    _markerstr [=](a___b) createMarkerLocal ["markername",[_Xpos,_Ypos]];
    _markerstr <setMarkerShapeLocal> "ICON";
    _markerstr <setMarkerTypeLocal> "DOT";

Retrieved from "<https://community.bistudio.com/wiki?title=createMarkerLocal&oldid=369239>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.04](offline_stub "Category:Introduced with Armed Assault version 1.04")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")