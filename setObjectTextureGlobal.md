From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.06") [1.06](offline_stub "Category:Introduced with Arma 3 version 1.06")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set the texture of the given selection on all computers in a network session.

    ⓘ

    * Not all objects can be textured this way. To find out, run [getObjectTextures](getObjectTextures "getObjectTextures") command on an object. Empty array [] usually indicates it cannot be textured.
    * All textures must have a resolution of 2a × 2b (e.g. 16×16, 16×32, 64×256, 512×512, ...). The largest texture size supported by the RV engine is 4096×4096.
    * Supported formats: .pac, .paa, .jpg, .jpeg, .ogg, .ogv

Multiplayer:
:   The effect is [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") compatible.

Problems:
:   If executed from an object's init field (which should not be done anyway for [GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") commands), execution may happen too early and fail to broadcast over the network and to be [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") compatible.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object setObjectTextureGlobal [selection, texture]

Parameters:
:   object: [Object](Object "Object")
:   selection: [Number](Number "Number") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") [String](String "String") - index of the selection. It is defined in the [hiddenSelections](CfgVehicles_Config_Reference#hiddenSelections "CfgVehicles Config Reference") array in the vehicle's config (starting with 0). If a string is given, it referes to a hiddenSelection name or clan selection instead of an index.
:   texture: [String](String "String") - path to texture. Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") using **"#reset"** would reset to default texture.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> setObjectTextureGlobal [0, "\MyAddon\blue.paa"];

Example 2:
:   // Set up a persistent texture keeper
    <player> <addEventHandler> ["Take", {
    (<getObjectTextures> <player> [+](_) [<uniformContainer> <player> <getVariable> "texture"])
    <params> ["_texUniform", "_texInsignia", "_texCustom"];
    <if> (<isNil> "_texCustom") <exitWith> {};
    <if> (_texUniform [==](a____b) _texCustom) <exitWith> {};
    <player> setObjectTextureGlobal [0, _texCustom];
    <false>
    }];
    // Example: make current uniform persistently blue
    <private> _texture [=](a___b) "#(rgb,8,8,3)color(0,0,1,1)"; // blue texture
    <player> setObjectTextureGlobal [0, _texture]; // set it on player
    <uniformContainer> <player> <setVariable> ["texture", _texture, <true>]; // store it on uniform

### Additional Information

See also:
:   [setObjectTexture](setObjectTexture "setObjectTexture") [getObjectTextures](getObjectTextures "getObjectTextures") [setObjectMaterial](setObjectMaterial "setObjectMaterial") [forceFlagTexture](forceFlagTexture "forceFlagTexture")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setObjectTextureGlobal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 24, 2016 - 12:13 (UTC)
:   Sometimes it could be necessary to set default material on an object for the texture to take effect:

    <private> _block [=](a___b) <createVehicle> ["Land_VR_Block_02_F", <player> <getPos> [20, <getDir> <player>], [], 0, "CAN_COLLIDE"];
    _block <setObjectMaterialGlobal> [0, "\a3\data_f\default.rvmat"];
    _block setObjectTextureGlobal [0, "#(rgb,8,8,3)color(1,0,0,1)"];

    Courtesy of **[Larrow](offline_stub "User:Larrow")**

[whiztler](offline_stub "User:Whiztler") - [c](offline_stub "Special:Contributions/whiztler")
:   Posted on Sep 13, 2022 - 21:04 (UTC)
:   Following Killzone_Kid's note, a [sleep](sleep "sleep") after the [setObjectMaterialGlobal](setObjectMaterialGlobal "setObjectMaterialGlobal") and before the setObjectTextureGlobal command is sometimes needed to ensure the texture effect is carried out correctly.

    <private> _block [=](a___b) <createVehicle> ["Land_VR_Block_02_F", <player> <getPos> [20, <getDir> <player>], [], 0, "CAN_COLLIDE"];
    _block <setObjectMaterialGlobal> [0, "\a3\data_f\default.rvmat"];
    <sleep> 0.01;
    _block setObjectTextureGlobal [0, "#(rgb,8,8,3)color(1,0,0,1)"];

    Note that you need to run above code in a [scheduled environment](Scheduler "Scheduler").

Retrieved from "<https://community.bistudio.com/wiki?title=setObjectTextureGlobal&oldid=370029>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.06](offline_stub "Category:Introduced with Arma 3 version 1.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")