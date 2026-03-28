From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![](/wikidata/images/thumb/e/e9/arma3_object-vectors.jpg/300px-arma3_object-vectors.jpg)](offline_stub)

    An object with its vectorDirVisual, [vectorUpVisual](vectorUpVisual "vectorUpVisual") and [vectorSideVisual](vectorSideVisual "vectorSideVisual") (vectors not to scale)

    Returns an object's direction vector in world space and [render time scope](Simulation_vs_Render_Time_Scope "Simulation vs Render Time Scope").

    ⚠

    The vector is **not necessarily [normalized](vectorNormalized "vectorNormalized")**. The [magnitude](vectorMagnitude "vectorMagnitude") of the vector depends on the [object's scale](getObjectScale "getObjectScale").

    For an object facing one of the cardinal directions on perfectly flat ground (parallel to the XY-plane of the world space), vectorDirVisual returns simple values:

    * [0, 1, 0] if the object is facing directly north
    * [1, 0, 0] if the object is facing directly east
    * [0, -1, 0] if the object is facing directly south
    * [-1, 0, 0] if the object is facing directly west

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")[Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

### Syntax

Syntax:
:   vectorDirVisual object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [Vector3D](Vector3D "Vector3D")

### Examples

Example 1:
:   _vecDirVis [=](a___b) vectorDirVisual MyObject;

### Additional Information

See also:
:   [vectorModelToWorldVisual](vectorModelToWorldVisual "vectorModelToWorldVisual") [vectorDir](vectorDir "vectorDir") [vectorSide](vectorSide "vectorSide") [vectorSideVisual](vectorSideVisual "vectorSideVisual") [vectorUpVisual](vectorUpVisual "vectorUpVisual") [vectorUp](vectorUp "vectorUp") [setVectorDir](setVectorDir "setVectorDir") [setVectorUp](setVectorUp "setVectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") [vectorDiff](vectorDiff "vectorDiff") [vectorAdd](vectorAdd "vectorAdd") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDistance](vectorDistance "vectorDistance") [vectorMagnitudeSqr](vectorMagnitudeSqr "vectorMagnitudeSqr") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [vectorCos](vectorCos "vectorCos") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorNormalized](vectorNormalized "vectorNormalized") [vectorFromTo](vectorFromTo "vectorFromTo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=vectorDirVisual&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=vectorDirVisual&oldid=377258>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")
* [Command Group: Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")