From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns selection position in model space pertaining to the current animation in [render time scope](Simulation_vs_Render_Time_Scope "Simulation vs Render Time Scope").
    When the default syntax is used, command searches first in Memory [LOD](LOD "LOD"), then in Geometry LOD, FireGeometry LOD, LandContact LOD, HitPoints LOD and finally in ViewGeometry LOD and returns the first matching find.
    The second syntax allows to specify which one of these LODs to search in instead.

    ⚠

    Sometimes internally "ViewGeometry" could be equal to "Geometry", and "FireGeometry" could be equal to "ViewGeometry".

    In order to pinpoint the actual LOD, use [allLODs](allLODs "allLODs") and [LOD resolution](LOD_resolutions "LOD resolutions") as argument for selecting the LOD.

    Also note that similar models can have different LOD indexes, for example a soldier model differs from a model of civilian in this regard.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

### Syntax 1

Syntax:
:   object selectionPosition selectionName

Parameters:
:   object: [Object](Object "Object")
:   selectionName: [String](String "String")

Return Value:
:   [relative position](Position#PositionRelative "Position") - If selection does not exist, [0, 0, 0] is returned.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

### Syntax 2

Syntax:
:   object selectionPosition [selectionName, LOD, returnMode]

Parameters:
:   object: [Object](Object "Object")
:   selectionName: [String](String "String")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
:   LOD: [String](String "String") or [Number](Number "Number") - can be one of:

    * "Memory"
    * "Geometry"
    * "FireGeometry"
    * "LandContact"
    * "HitPoints"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") "ViewGeometry"

    When [Number](Number "Number") is used, command searches for a LOD with the similar [LOD resolution](LOD_resolutions "LOD resolutions")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   returnMode: [String](String "String") - (Optional, default "FirstPoint") can be one of:

    * "FirstPoint"
    * "AveragePoint"
    * "BoundingBox"

Return Value:
:   [relative position](Position#PositionRelative "Position") - If selection does not exist, [0, 0, 0] is returned. If returnMode is "BoundingBox", [Array](Array "Array") of [Arrays](Array "Array")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### Syntax 3

Syntax:
:   selectionPosition [object, selectionName, LODIndex, isVisual, returnMode]

Parameters:
:   object: [Object](Object "Object")
:   selectionName: [String](String "String")
:   LODIndex: [Number](Number "Number") - the index of the target LOD (see [allLODs](allLODs "allLODs"))
:   isVisual: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") for Render, [false](false "false") for Simulation [time scope](Simulation_vs_Render_Time_Scope "Simulation vs Render Time Scope")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   returnMode: [String](String "String") - (Optional, default "FirstPoint") can be one of:

    * "FirstPoint"
    * "AveragePoint"
    * "BoundingBox"

Return Value:
:   [relative position](Position#PositionRelative "Position") - If selection does not exist, [0, 0, 0] is returned. If returnMode is "BoundingBox", [Array](Array "Array") of [Arrays](Array "Array")

### Examples

Example 1:
:   Copy

    _inModelPosition [=](a___b) <player> selectionPosition "head_hit";

Example 2:
:   Copy

    _inModelPosition [=](a___b) <player> selectionPosition "pelvis";

Example 3:
:   Copy

    _inModelPosition [=](a___b) <player> selectionPosition "head";

Example 4:
:   Copy

    _inModelPosition [=](a___b) <player> selectionPosition "camera";

Example 5:
:   Copy

    stomper selectionPosition ["wheel_1_1", "HitPoints", "FirstPoint"]; // [-0.774058,0.860854,-1.40365]
    stomper selectionPosition ["wheel_1_1", "HitPoints", "AveragePoint"]; // [-0.597142,1.35486,-1.58345]
    stomper selectionPosition ["wheel_1_1", "HitPoints", "BoundingBox"]; // [[-0.774058,0.860854,-2.07746],[-0.420225,1.84887,-1.08944]]

### Additional Information

See also:
:   [selectionVectorDirAndUp](selectionVectorDirAndUp "selectionVectorDirAndUp") [modelToWorld](modelToWorld "modelToWorld") [selectionNames](selectionNames "selectionNames") [getAllHitPointsDamage](getAllHitPointsDamage "getAllHitPointsDamage") [allLODs](allLODs "allLODs") [LOD resolutions](LOD_resolutions "LOD resolutions")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=selectionPosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jun 25, 2017 - 15:13 (UTC)
:   Do use the filter that comes with [Syntax 2](#Syntax_2) to suit your needs. For example [player](player "player") has 3 selections called "head" and their selectionPositions are quite different from each other:

    Copy

    <player> selectionPosition ["head", "Memory"]; // [0.173798,0.330415,1.37783]
    <player> selectionPosition ["head", "FireGeometry"]; // [0.14375,0.206039,1.44689]
    <player> selectionPosition ["head", "HitPoints"]; // [0.144257,0.306769,1.53471]

Retrieved from "<https://community.bistudio.com/wiki?title=selectionPosition&oldid=377819>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")