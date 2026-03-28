From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Sets Render Target's visual effect (Picture-in-Picture).

    | Mode | Description | Parameters |
    | --- | --- | --- |
    | 0 | Normal | [0] |
    | 1 | Night Vision | [1] |
    | 2 | Thermal Imaging | [2] |
    | 3 | [Color Correction](Post_Process_Effects#ColorCorrections "Post Process Effects") | [3, enabled, brightness, contrast, offset, blend [r,g,b,a], lerp [r,g,b,a], rgb [r,g,b,a]] |
    | 7 | Alt. Thermal Imaging 1 (Inverted) | [7] |
    | 8 | Alt. Thermal Imaging 2 (Green) | [8] |
    | 9..70 | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") Alt. Thermal Imaging 3..64 | *[n]* |

Groups:
:   [Camera Control](offline_stub "Category:Command Group: Camera Control")

### Syntax

Syntax:
:   name setPiPEffect [effect, optionalParam1, optionalParam2, ...]

Parameters:
:   name : [String](String "String") - render surface reference from [Render To Texture](Procedural_Textures#Render_To_Texture "Procedural Textures")
:   effect : [Number](Number "Number") - effect type
:   optionalParamN: [Number](Number "Number") - (Optional) parameters based on selected effect

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   "rendersurface" setPiPEffect [0];

Example 2:
:   "rendertarget0" setPiPEffect [3, 1, 1.0, 1.0, 0.0, [0.0, 1.0, 0.0, 0.25], [1.0, 0.0, 1.0, 1.0], [0.199, 0.587, 0.114, 0.0]];

Example 3:
:   <private> _cam [=](a___b) "camera" <camCreate> (<player> <modelToWorld> [0,-5,2]);
    _cam <cameraEffect> ["internal", "back", "rtt"];
    "rtt" setPiPEffect [2];
    <with> <uiNamespace> <do> {
    <private> _pic [=](a___b) <findDisplay> 46 <ctrlCreate> ["RscPicture", -1];
    _pic <ctrlSetPosition> [0,0,1,1];
    _pic <ctrlCommit> 0;
    _pic <ctrlSetText> "#(argb,512,512,1)r2t(rtt,1.0)";
    };

Example 4:
:   Black & White:

    "rtt" setPiPEffect [3, 1, 1.0, 0.4, 0, [0,0,0,0], [1,1,1,0], [1,1,1,1]];

### Additional Information

See also:
:   [Procedural Textures](Procedural_Textures "Procedural Textures") [camCreate](camCreate "camCreate") [cameraEffect](cameraEffect "cameraEffect") [Post Process Effects](Post_Process_Effects "Post Process Effects")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setPiPEffect&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jul 09, 2017 - 20:04 (UTC)
:   If Color Corrections effect has been used, going back to Normal will have no effect. In order to unset Color Corrections, set the 2nd param in it (enable) to 0.

Retrieved from "<https://community.bistudio.com/wiki?title=setPiPEffect&oldid=351291>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Scripting Commands](offline_stub "Category:Take On Helicopters: New Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Camera Control](offline_stub "Category:Command Group: Camera Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")