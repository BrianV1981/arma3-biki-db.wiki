From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.04") [1.04](offline_stub "Category:Introduced with Armed Assault version 1.04")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set marker's colour. Arma 3's marker colour names and their corresponding RGBA values can be found here: [Arma 3: CfgMarkerColors](Arma_3__CfgMarkerColors "Arma 3: CfgMarkerColors").

Groups:
:   [Markers](offline_stub "Category:Command Group: Markers")

### Syntax

Syntax:
:   markerName setMarkerColorLocal colour

Parameters:
:   markerName: [String](String "String")
:   colour: [String](String "String")

    * [CfgMarkerColors](Arma_3__CfgMarkerColors "Arma 3: CfgMarkerColors")'s class name
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") direct colour definition in one of the following formats (values in range 0..1):
      + "#(r,g,b)" (e.g "#(1,0,1)", #FF00FF equivalent)
      + "#(r,g,b,a)" (e.g "#(0.678,0.749,0.514,0.5)", #ADBF8380 equivalent). Alpha 'a' in this format is independent of [markerAlpha](markerAlpha "markerAlpha")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   "MarkerOne" setMarkerColorLocal "ColorBlack";

Example 2:
:   "MarkerOne" setMarkerColorLocal "#(1,0,0,1)"; // red color (since Arma 3 v2.20)

### Additional Information

See also:
:   [markerColor](markerColor "markerColor") [getMarkerColor](getMarkerColor "getMarkerColor") [setMarkerAlpha](setMarkerAlpha "setMarkerAlpha") [setMarkerAlphaLocal](setMarkerAlphaLocal "setMarkerAlphaLocal") [setMarkerBrush](setMarkerBrush "setMarkerBrush") [setMarkerBrushLocal](setMarkerBrushLocal "setMarkerBrushLocal") [setMarkerColor](setMarkerColor "setMarkerColor") [setMarkerDir](setMarkerDir "setMarkerDir") [setMarkerDirLocal](setMarkerDirLocal "setMarkerDirLocal") [setMarkerPos](setMarkerPos "setMarkerPos") [setMarkerPosLocal](setMarkerPosLocal "setMarkerPosLocal") [setMarkerShape](setMarkerShape "setMarkerShape") [setMarkerShapeLocal](setMarkerShapeLocal "setMarkerShapeLocal") [setMarkerSize](setMarkerSize "setMarkerSize") [setMarkerSizeLocal](setMarkerSizeLocal "setMarkerSizeLocal") [setMarkerText](setMarkerText "setMarkerText") [setMarkerTextLocal](setMarkerTextLocal "setMarkerTextLocal") [setMarkerType](setMarkerType "setMarkerType") [setMarkerTypeLocal](setMarkerTypeLocal "setMarkerTypeLocal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setMarkerColorLocal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setMarkerColorLocal&oldid=370056>"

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