From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a new map marker at the given position. The marker will be created for every connected player as well as all JIP players. The marker name has to be unique; the command will be ignored if a marker with the given name already exists.

    ⚠

    The marker will be visible only once at least [markerType](markerType "markerType") has been defined:

    _marker [=](a___b) createMarker ["markername", <player>]; // Not visible yet.
    _marker <setMarkerType> "hd_dot"; // Visible.

    ⓘ

    If the marker position is given in 3D format, the z-coordinate is stored with the marker and will be used when the marker is passed to commands such as [createVehicle](createVehicle "createVehicle"), [createUnit](createUnit "createUnit"), [createAgent](createAgent "createAgent"), [createMine](createMine "createMine") or [setVehiclePosition](setVehiclePosition "setVehiclePosition").  
    When a marker is manually placed in the editor, z is always 0, which means the marker is placed on the ground. But when the player places a marker on the map in game, it is placed at sea level, so the z-coordinate of that marker is <-><getTerrainHeightASL> <markerPos> "userMarker";.

Multiplayer:
:   ⓘ

    **Multiplayer optimisation:** Global marker commands always broadcast the *entire* marker state over the network.
    As such, the number of network messages exchanged when creating or editing a marker can be reduced by performing all but the last operation using local marker commands, then using a global marker command for the last change (and subsequent global broadcast of all changes applied to the marker).

Problems:
:   [setMarkerDrawPriority](setMarkerDrawPriority "setMarkerDrawPriority") sorts [allMapMarkers](allMapMarkers "allMapMarkers") from least to most priority. Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") createMarker/[createMarkerLocal](createMarkerLocal "createMarkerLocal") did **not** care about drawing priority and added the created marker to the end of the array, making it top priority. Running [setMarkerDrawPriority](setMarkerDrawPriority "setMarkerDrawPriority") again sorted this issue.

Groups:
:   [Markers](offline_stub "Category:Command Group: Markers")

### Syntax

Syntax:
:   createMarker [name, position, channel, creator]

Parameters:
:   name: [String](String "String") - the marker's name, used to reference the marker in scripts.
:   position: [Position2D](Position#Introduction "Position"), [PositionAGL](Position#PositionAGL "Position") or [Object](Object "Object") - In case of an object, the object's model [0,0,0] is used.

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
:   channel: [Number](Number "Number") - (Optional, default -1) the marker channel - see [Channel IDs](Channel_IDs "Channel IDs") (for multiplayer)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
:   creator: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) the marker creator (for multiplayer)

Return Value:
:   [String](String "String") - the marker's name or empty string if the marker name is not unique.

### Examples

Example 1:
:   _marker1 [=](a___b) createMarker ["Marker1", <position> <player>];

Example 2:
:   _marker2 [=](a___b) createMarker ["Marker2", <player>]; // since Arma 3 1.50

### Additional Information

See also:
:   [createMarkerLocal](createMarkerLocal "createMarkerLocal") [deleteMarker](deleteMarker "deleteMarker") [BIS_fnc_markerToString](BIS_fnc_markerToString "BIS fnc markerToString") [BIS_fnc_stringToMarker](BIS_fnc_stringToMarker "BIS fnc stringToMarker")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createMarker&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Soldia](offline_stub "User:Soldia (page does not exist)") - [c](offline_stub "Special:Contributions/Soldia")
:   Posted on Sep 19, 2015 - 21:02 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

    createMarker accepts an object as position parameter as well . You could try this with the following code (both SP/MP)

    _markerstr [=](a___b) createMarker ["markername", <player>];
    _markerstr <setMarkerShape> "RECTANGLE";
    _markerstr <setMarkerSize> [100, 100];

[X39](offline_stub "User:X39") - [c](offline_stub "Special:Contributions/X39")
:   Posted on May 28, 2018 - 11:57 (UTC)
:   In Arma 3, one can create markers which are deletable by the user by prefixing the name with _USER_DEFINED.
    Example:

    createMarker "_USER_DEFINED someMarkerName"

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on May 03, 2019 - 15:53 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

    There is a new function with which you can create a marker with all settings applied in one step: [BIS_fnc_stringToMarker](BIS_fnc_stringToMarker "BIS fnc stringToMarker") and [BIS_fnc_stringToMarkerLocal](BIS_fnc_stringToMarkerLocal "BIS fnc stringToMarkerLocal")

[Tirpitz](offline_stub "User:Tirpitz") - [c](offline_stub "Special:Contributions/Tirpitz")
:   Posted on Jan 26, 2021 - 22:42 (UTC)
:   When creating a marker with the name format: "_USER_DEFINED #n1/n2/n3".
    n1 can be used to set the owner, n2 I think is an incrementing index to ensure markers are unique, to this end also mangle some more characters onto the end of the string, and n3 is the channel ID the marker is in.

    _markerName [=](a___b) <format> ["_USER_DEFINED #%1/%2/%3" , <clientOwner>,_index, _ChannelID];
    _marker [=](a___b) <createMarkerLocal> [_markerName, _pos];

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Jul 08, 2023 - 16:03 (UTC)
:   If you use the letter "/" in the name, it may break the channel visibilities (especially in MP).
    Possible reason is described above by Tirpitz, the engine may confuse which channel the marker belongs to after the "/".

Retrieved from "<https://community.bistudio.com/wiki?title=createMarker&oldid=377867>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")