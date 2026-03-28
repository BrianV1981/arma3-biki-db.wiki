From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.75") [1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Applies given texture to object's selection. See also [Procedural Textures](Procedural_Textures "Procedural Textures") and [Retexturing with setObjectTexture](Retexturing_with_setObjectTexture "Retexturing with setObjectTexture").

    ⓘ

    * Not all objects can be textured this way. To find out, run [getObjectTextures](getObjectTextures "getObjectTextures") command on an object. Empty array [] usually indicates it cannot be textured.
    * All textures must have a resolution of 2a × 2b (e.g. 16×16, 16×32, 64×256, 512×512, ...). The largest texture size supported by the RV engine is 4096×4096.
    * Supported formats: .pac, .paa, .jpg, .jpeg, .ogg, .ogv

Multiplayer:
:   See [setObjectTextureGlobal](setObjectTextureGlobal "setObjectTextureGlobal").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object setObjectTexture [selection, texture]

Parameters:
:   object: [Object](Object "Object")
:   selection: [Number](Number "Number") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") [String](String "String") - index of the selection. It is defined in the [hiddenSelections](CfgVehicles_Config_Reference#hiddenSelections "CfgVehicles Config Reference") array in the vehicle's config (starting with 0). If a string is given, it referes to a hiddenSelection name or clan selection instead of an index.
:   texture: [String](String "String") - path to texture. Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") using **"#reset"** would reset to default texture.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _objectname setObjectTexture [0, "\pboname\texture.paa"];
    _objectname setObjectTexture [1, "\pboname\texture2.paa"];

Example 2:
:   _obj setObjectTexture [0, "#(rgb,8,8,3)color(1,0,0,1)"];

Example 3:
:   _obj setObjectTexture [0, "#(argb,512,512,1)r2t(rendersurface,1.333)"];

Example 4:
:   Disable randomization before applying a texture to a vehicle in the Editor (if it is a vehicle that supports randomization):

    [this](Magic_Variables#this_2) <setVariable> ["BIS_enableRandomization", <false>];
    [this](Magic_Variables#this_2) setObjectTexture [0,"#(rgb,8,8,3)color(1,0,0,1)"];

Example 5:
:   The "clan" selection can be used to apply a texture to the areas that usually display the [squad.xml](squad.xml "squad.xml") logo:

    MyVehicle setObjectTexture ["clan", "\a3\missions_f_epa\data\img\orbat\b_111_texture_ca.paa"];

### Additional Information

See also:
:   [getObjectTextures](getObjectTextures "getObjectTextures") [setObjectTextureGlobal](setObjectTextureGlobal "setObjectTextureGlobal") [setObjectMaterial](setObjectMaterial "setObjectMaterial") [getObjectMaterials](getObjectMaterials "getObjectMaterials") [setObjectMaterialGlobal](setObjectMaterialGlobal "setObjectMaterialGlobal") [forceFlagTexture](forceFlagTexture "forceFlagTexture")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setObjectTexture&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Benargee](offline_stub "User:Benargee") - [c](offline_stub "Special:Contributions/Benargee")
:   Posted on Aug 25, 2014 - 22:27 (UTC)
:   Also works with absolute path and .jpg files.

    _obj setObjectTexture [0, "C:\Folder\Folder\Texture.paa"];
    _obj setObjectTexture [0, "C:\Folder\Folder\Texture.jpg"];

    Texture can also be blank:

    _obj setObjectTexture [2,""];

    This will make the texture selection invisible on certain units without an error message. In some cases this is a desirable effect

[Longbow](offline_stub "User:Longbow") - [c](offline_stub "Special:Contributions/Longbow")
:   Posted on Mar 18, 2015 - 03:09 (UTC)
:   It is also possible to apply texture to unit's backpack, as it also has hidden selection (unfortunately does not work for vests)

    <backpackContainer> <player> setObjectTexture [0,"#(argb,8,8,3)color(0,0,0,1)"]

    Also keep in mind that player's custom texture is being reset when you open BIS Arsenal (even without changing any gear)

[Moerderhoschi](offline_stub "User:Moerderhoschi") - [c](offline_stub "Special:Contributions/Moerderhoschi")
:   Posted on May 13, 2015 - 14:37 (UTC)
:   You can also use the game's internal skins: [List of MH9 Skins](http://forums.bistudio.com/showthread.php?169734-paint-MH-9-different-colour)

    _obj setObjectTexture [0, "\a3\air_f\heli_light_01\data\skins\heli_light_01_ext_digital_co.paa"];

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 24, 2016 - 12:09 (UTC)
:   Sometimes it could be necessary to set default material on an object for the texture to take effect:

    _block [=](a___b) <createVehicle> ["Land_VR_Block_02_F", <player> <getPos> [20, <getDir> <player>], [], 0, "CAN_COLLIDE"];
    _block <setObjectMaterial> [0, "\a3\data_f\default.rvmat"];
    _block setObjectTexture [0, "#(rgb,8,8,3)color(1,0,0,1)"];

    Courtesy of **[Larrow](offline_stub "User:Larrow")**

Retrieved from "<https://community.bistudio.com/wiki?title=setObjectTexture&oldid=370028>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")