From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Create new [Eden Entity](Eden_Entity "Eden Entity"). Used for creating individual entities; to create a [composition](Eden_Editor__Composition "Eden Editor: Composition") (e.g., infantry squad), use [create3DENComposition](create3DENComposition "create3DENComposition") and to create a [layer](Eden_Editor__Layer "Eden Editor: Layer") use [add3DENLayer](add3DENLayer "add3DENLayer").  
    This is the only way to add new editable entities to an [Eden Editor](offline_stub "Category:Eden Editor") scenario. Other 'create' commands like [createVehicle](createVehicle "createVehicle") or [createUnit](createUnit "createUnit") will still work, but the resulting entity will not be editable.

Groups:
:   [Eden Editor](offline_stub "Category:Command Group: Eden Editor")

### Syntax

Syntax:
:   create3DENEntity [mode, class, position, isEmpty]

Parameters:
:   mode: [String](String "String") - can be "Object", "Trigger", "Waypoint", "Logic", "Marker" or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") "Comment"
:   class: [String](String "String") - entity class, defined in one of the following classes:

    * CfgVehicles - objects and logic entities
    * CfgNonAIVehicles - triggers
    * CfgWaypoint - waypoints
    * CfgMarkers - markers
:   position: [Position](Position "Position")
:   isEmpty: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to create vehicle without crew

Return Value:
:   [Eden Entity](Eden_Entity "Eden Entity") ([Eden_ID](Eden_ID "Eden ID") for Comment)

### Alternative Syntax

Syntax:
:   group create3DENEntity [mode, class, position]

Parameters:
:   group: [Group](Group "Group") - group in which an AI character or waypoint is created.

    * When missing for AI characters, a new group is created for them
    * When missing for waypoints, an error is logged and nothing is created
    * When used on any other mode, it is ignored and the entity is created as usual
:   mode: [String](String "String") - can be "Object", "Trigger", "Waypoint", "Logic", "Marker" or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") "Comment"
:   class: [String](String "String") - entity class
:   position: [Position](Position "Position")

Return Value:
:   [Eden Entity](Eden_Entity "Eden Entity") ([Eden_ID](Eden_ID "Eden ID") for Comment)

### Examples

Example 1:
:   dude1 [=](a___b) create3DENEntity ["Object", "B_Soldier_F", <screenToWorld> [0.5, 0.5]];

Example 2:
:   dude2 [=](a___b) <group> dude1 create3DENEntity ["Object", "B_Soldier_AR_F", <screenToWorld> [0.5, 0.5]];

Example 3:
:   myMarker [=](a___b) create3DENEntity ["Marker", "mil_warning", <getPosATL> <player>];

Example 4:
:   mytrigger [=](a___b) create3DENEntity ["Trigger", "EmptyDetectorArea10x10", <getPosATL> <player>];

Example 5:
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") Create a shape marker:

    m [=](a___b) create3DENEntity ["Marker", "", <getPosATL> <player>]; // default rectangular marker
    m <set3DENAttribute> ["markerType", 1]; // 0 - rectangle; 1 - ellipse
    m <set3DENAttribute> ["brush", "DiagGrid"];

Example 6:
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") Create a comment:

    myComment [=](a___b) create3DENEntity ["Comment", "loc_talk", [0,0,0]];
    myComment <set3DENAttribute> ["name", "Title Here"];
    myComment <set3DENAttribute> ["description", "Tooltip Here"];

### Additional Information

See also:
:   [create3DENComposition](create3DENComposition "create3DENComposition") [delete3DENEntities](delete3DENEntities "delete3DENEntities") [add3DENLayer](add3DENLayer "add3DENLayer")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=create3DENEntity&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Sep 06, 2019 - 08:33 (UTC)
:   To create a waypoint, use the alternative syntax and pass the group which should receive it as the left-hand argument.

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Oct 09, 2022 - 07:26 (UTC)
:   Due to an unknown reason, you cannot create3DENEntity animals, will cause a crash of the game.

Retrieved from "<https://community.bistudio.com/wiki?title=create3DENEntity&oldid=377519>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Eden Editor](offline_stub "Category:Command Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")