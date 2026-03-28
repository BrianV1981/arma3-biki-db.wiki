From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Moves the marker. If position is given in 3D format, z coordinate is stored with the marker and will be used when marker is passed to commands like [createVehicle](createVehicle "createVehicle"), [createUnit](createUnit "createUnit"), [createAgent](createAgent "createAgent"), [createMine](createMine "createMine"), [setVehiclePosition](setVehiclePosition "setVehiclePosition") for example. In case of an object, the object's model [0,0,0] is used.

    ⓘ

    **Multiplayer optimisation:** Global marker commands always broadcast the *entire* marker state over the network.
    As such, the number of network messages exchanged when creating or editing a marker can be reduced by performing all but the last operation using local marker commands, then using a global marker command for the last change (and subsequent global broadcast of all changes applied to the marker).

Groups:
:   [Markers](offline_stub "Category:Command Group: Markers")

### Syntax

Syntax:
:   markerName setMarkerPos position

Parameters:
:   markerName: [String](String "String")
:   position: [Position2D](Position#Introduction "Position") or [PositionAGL](Position#PositionAGL "Position") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94") [Object](Object "Object"). In case of an object, the object's model [0,0,0] is used.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   "MarkerOne" setMarkerPos <getMarkerPos> "MarkerTwo";

### Additional Information

See also:
:   [setMarkerPosLocal](setMarkerPosLocal "setMarkerPosLocal") [setMarkerBrush](setMarkerBrush "setMarkerBrush") [setMarkerColor](setMarkerColor "setMarkerColor") [setMarkerDir](setMarkerDir "setMarkerDir") [createMarker](createMarker "createMarker") [setMarkerShape](setMarkerShape "setMarkerShape") [setMarkerSize](setMarkerSize "setMarkerSize") [setMarkerText](setMarkerText "setMarkerText") [setMarkerType](setMarkerType "setMarkerType") [setMarkerAlpha](setMarkerAlpha "setMarkerAlpha")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setMarkerPos&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Pulverizer](offline_stub "User:Pulverizer (page does not exist)") - [c](offline_stub "Special:Contributions/Pulverizer")
:   Posted on Mar 23, 2007 - 23:47 (UTC)
:   [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")

    Effect is local in OFP.

[Dr Eyeball](offline_stub "User:Dr Eyeball") - [c](offline_stub "Special:Contributions/Dr Eyeball")
:   Posted on Aug 07, 2009 - 02:03 (UTC)
:   The marker position can actually be set in 3D. This has a benefit for respawn markers, when placed at the correct altitude ASL on the LHD, the correct altitude will be used for respawn.
    There is no particular benefit for regular markers since [markerPos](markerPos "markerPos") will still return 0 for the altitude array element. // Tip obtained from Xeno

Retrieved from "<https://community.bistudio.com/wiki?title=setMarkerPos&oldid=377245>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")