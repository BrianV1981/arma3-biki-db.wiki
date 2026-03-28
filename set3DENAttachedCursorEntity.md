From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Attach an entity to the [Eden Editor](offline_stub "Category:Eden Editor") cursor.

Groups:
:   [Eden Editor](offline_stub "Category:Command Group: Eden Editor")

### Syntax

Syntax:
:   set3DENAttachedCursorEntity entityHashMap

Parameters:
:   entityHashMap: [HashMap](HashMap "HashMap") - in format [["type", entityType], otherOptions] where *entityType* can be one of:

    | type | options case-sensitive! |
    | --- | --- |
    | "object" | * "classname": [String](String "String") - object classname; see [Arma 3: Assets](Arma_3__Assets "Arma 3: Assets") |
    | "marker" | * "classname": [String](String "String") - see [marker classes](Arma_3__CfgMarkers#Marker_Classes "Arma 3: CfgMarkers") * "markershape": [String](String "String") - can be one of:   + "icon"   + "rectangle"   + "ellipse" ⚠  "polyline" is **not** supported. |
    | "trigger" | * "classname": [String](String "String") - object classname; from CfgNonAIVehicles with simulation="detector". Usually "EmptyDetector" |
    | "module" | * "classname": [String](String "String") - object classname; |
    | "waypoint" | * "classname": [String](String "String") - classname; from CfgWaypoints |

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   set3DENAttachedCursorEntity <createHashMapFromArray> [["type", "object"], ["classname", "B_Survivor_F"]];

Example 2:
:   set3DENAttachedCursorEntity <createHashMapFromArray> [["type", "marker"], ["classname", "mil_pickup"], ["markertype", "icon"]];

### Additional Information

See also:
:   [Eden Editor: Object](Eden_Editor__Object "Eden Editor: Object") [typeOf](typeOf "typeOf")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=set3DENAttachedCursorEntity&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=set3DENAttachedCursorEntity&oldid=369759>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Eden Editor](offline_stub "Category:Command Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")