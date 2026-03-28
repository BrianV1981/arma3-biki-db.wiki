From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the unit's identity.

    ⓘ

    * When executed on server, the identity will be [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") compatible.
    * Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92"), this function was [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting").

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [object, face, speaker, pitch, callsign, name, glasses] call BIS_fnc_setIdentity

Parameters:
:   object: [Object](Object "Object")
:   face: [String](String "String") - (Optional, default "") face from [CfgFaces](Arma_3__CfgIdentities#Faces "Arma 3: CfgIdentities")
:   speaker: [String](String "String") - (Optional, default "") speaker from [CfgVoice](Arma_3__CfgIdentities#Speakers "Arma 3: CfgIdentities")
:   pitch: [String](String "String") - (Optional, default -1) speaker pitch (1 is normal pitch, 2 = chipmunk, 0.5 = Darth Vader, etc)
:   callsign: [String](String "String") - (Optional, default "") callsign

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
:   name: [String](String "String") - (Optional, default "") unit name

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
:   glasses: [String](String "String") - (Optional, default [nil](nil "nil")) glasses from [CfgGlasses](Arma_3__CfgGlasses "Arma 3: CfgGlasses") - use "" to remove glasses

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [<player>, "Kerry", "Male01ENGB", 1.05, "Big Daddy"] <call> BIS_fnc_setIdentity;

Example 2:
:   [bob, <nil>, <nil>, 1.6, <nil>, "Miki Maus", "G_Shades_Black"] <call> BIS_fnc_setIdentity;

### Additional Information

See also:
:   [BIS_fnc_setUnitInsignia](BIS_fnc_setUnitInsignia "BIS fnc setUnitInsignia") [setFace](setFace "setFace") [setIdentity](setIdentity "setIdentity") [setSpeaker](setSpeaker "setSpeaker") [face](face "face")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setIdentity&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setIdentity&oldid=373727>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")