From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Edits tone mapping parameters. Settings are stored even if the concerned tone is not the one currently in use.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    This command is not present in Arma 3.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   toneName setToneMappingParams params

Parameters:
:   toneName: [String](String "String") - can be one of:

    * "Arma"
    * "Filmic"
    * "Reinhard"
:   params: [Array](Array "Array") of [Numbers](Number "Number")

    * "Arma" - no parameters
    * "Filmic" - format [shoulderStrength, linearStrength, linearAngle, toeStrength, toeNumerator, toeDenominator, linearWhite, exposureBias]
    * "Reinhard" - format [linearWhite, saturation]

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   "Filmic" setToneMappingParams [0.2, 0.3, 0.2, 0.3, 0.01, 3.750, 6, 4];

Example 2:
:   "Reinhard" setToneMappingParams [0.9, -0.003];

Example 3:
:   // default values
    // "Arma" setToneMappingParams []; // no params for "Arma" tone mapping
    "Filmic" setToneMappingParams [0.153, 0.357, 0.231, 0.1573, 0.011, 3.75, 6, 4]; // Arma 3 uses [0.22, 0.3, 0.1, 0.2, 0.01, 0.3, 11.2, 2] for terrains
    "Reinhard" setToneMappingParams [0.9, 0];

### Additional Information

See also:
:   [setToneMapping](setToneMapping "setToneMapping") [ppEffectAdjust](ppEffectAdjust "ppEffectAdjust") [ppEffectCommit](ppEffectCommit "ppEffectCommit") [ppEffectCommitted](ppEffectCommitted "ppEffectCommitted") [ppEffectCreate](ppEffectCreate "ppEffectCreate") [ppEffectDestroy](ppEffectDestroy "ppEffectDestroy") [Post Process Effects](Post_Process_Effects "Post Process Effects")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setToneMappingParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setToneMappingParams&oldid=351561>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")