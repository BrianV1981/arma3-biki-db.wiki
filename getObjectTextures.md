From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.38") [1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Gets all custom textures (hiddenSelectionsTextures) associated with the object.

    ⚠

    Prior to Arma 3 v2.20 it will return an empty [Array](Array "Array") when executed on [simple objects](Arma_3__Simple_Objects "Arma 3: Simple Objects").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getObjectTextures obj

Parameters:
:   obj: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Strings](String "String") - array of textures

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

### Alternative Syntax

Syntax:
:   obj getObjectTextures sels

Parameters:
:   obj: [Object](Object "Object") - entity
:   sels: [Array](Array "Array") - array of index(es) and/or selection(s). If array is empty [] - default object textures are returned (see example 3)

Return Value:
:   [Array](Array "Array") of [Strings](String "String") - array of textures in order of 'sels'. Non existing textures filled with [nils](nil "nil").

### Examples

Example 1:
:   _textures [=](a___b) getObjectTextures <player>;

Example 2:
:   <player> <setObjectTexture> ["clan", "\a3\missions_f_epa\data\img\orbat\b_111_texture_ca.paa"];
    <player> getObjectTextures ["clan", 1, 0, <player>, "dskjhkjhsad"];
    // ["a3\missions_f_epa\data\img\orbat\b_111_texture_ca.paa","","a3\characters_f\blufor\data\clothing1_co.paa",<null>,<null>]

Example 3:
:   <player> <setObjectTexture> [0, ""];
    <player> getObjectTextures []; // ["a3\characters_f\blufor\data\clothing1_co.paa",""]

### Additional Information

See also:
:   [setObjectTexture](setObjectTexture "setObjectTexture") [setObjectTextureGlobal](setObjectTextureGlobal "setObjectTextureGlobal") [getObjectMaterials](getObjectMaterials "getObjectMaterials") [setObjectMaterial](setObjectMaterial "setObjectMaterial") [setObjectMaterialGlobal](setObjectMaterialGlobal "setObjectMaterialGlobal") [getModelInfo](getModelInfo "getModelInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getObjectTextures&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getObjectTextures&oldid=370025>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")