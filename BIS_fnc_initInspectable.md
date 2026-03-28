From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   Initialize inspectable object: add "Inspect" action to the object. When a player activates it, full-screen detail of the objects is shown.

Execution:
:   [call](call "call")

Groups:
:   [Interaction](offline_stub "Category:Function Group: Interaction")

### Syntax

Syntax:
:   [inspectable, textureInfos, fullScreenText, soundName] call BIS_fnc_initInspectable

Parameters:
:   inspectable: [Object](Object "Object") - object on which the action is added
:   textureInfos: can be one of the following:

    * [String](String "String") - texture path
    * [Array](Array "Array") - [texture, index, aspectRatio]:
      + texture: [String](String "String") - texture path
      + index: [Number](Number "Number") - (Optional, default 0) index on which the texture will be mapped on the object using setObjectTexture. Use -1 to ignore.
      + aspectRatio: [Number](Number "Number") - (Optional, default -1) texture aspect ratio. 0.5 means width will be 0.5 of the height. -1 means texture default.
    * [Boolean](Boolean "Boolean") - [true](true "true") to instantly show the *inspectable* full-screen preview (**following params are then ignored**)
:   fullScreenText: [String](String "String") - text to be shown after clicking on READ button. Ideally localized.
:   soundName: [String](String "String") - sound played when entering full-screen preview. Sould be defined in [CfgSounds](Description.ext#CfgSounds "Description.ext").

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [myLeaflet, "#(argb,8,8,3)color(1,0,1,1)", "This is some Magic Pink"] <call> BIS_fnc_initInspectable; // initialize

Example 2:
:   [myLeaflet, <true>] <call> BIS_fnc_initInspectable; // Show preview instantly

### Additional Information

See also:
:   [BIS_fnc_holdActionAdd](BIS_fnc_holdActionAdd "BIS fnc holdActionAdd") [BIS_fnc_holdActionRemove](BIS_fnc_holdActionRemove "BIS fnc holdActionRemove")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_initInspectable&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_initInspectable&oldid=376287>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Interaction](offline_stub "Category:Function Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")