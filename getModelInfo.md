From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

Hover & click on the images for description

### Description

Description:
:   Returns object's model info. Model path is suitable for use with [createSimpleObject](createSimpleObject "createSimpleObject") command.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getModelInfo object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") - array in format [modelName, modelPath, hasSkeleton, placingPoint, mass]

    * modelName: [String](String "String") - For example "car.p3d"
    * modelPath: [String](String "String") - Full path to model. For example: "a3\data\models\car.p3d"
    * hasSkeleton: [Boolean](Boolean "Boolean") - Returns whether the model has a skeleton (which usually means it's also animated)
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") placingPoint: [Vector3D](Vector3D "Vector3D") - Placing point of the model in model coordinates. Placing point is always in format [0,0,z].
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") mass: [Number](Number "Number") - Mass defined in the p3d model

### Examples

Example 1:
:   _modelInfo [=](a___b) getModelInfo <player>; // ["b_soldier_03.p3d", "a3\characters_f\blufor\b_soldier_03.p3d", true, [0,0,0]]

Example 2:
:   _modelInfo [=](a___b) getModelInfo <cursorObject>;

Example 3:
:   Get Z ASL using placing point:

    _zASL [=](a___b) (heli <modelToWorldWorld> (getModelInfo heli <select> 3)) <select> 2;

### Additional Information

See also:
:   [cursorObject](cursorObject "cursorObject") [cursorTarget](cursorTarget "cursorTarget") [createSimpleObject](createSimpleObject "createSimpleObject") [getObjectType](getObjectType "getObjectType") [getObjectTextures](getObjectTextures "getObjectTextures") [objectParent](objectParent "objectParent") [setVelocityTransformation](setVelocityTransformation "setVelocityTransformation") [getUnitFreefallInfo](getUnitFreefallInfo "getUnitFreefallInfo") [getEntityInfo](getEntityInfo "getEntityInfo") [getMass](getMass "getMass")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getModelInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getModelInfo&oldid=352365>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")