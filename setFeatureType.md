From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Enable/disable object as a feature/landmark. Possible feature types:

    * 0 - Feature disabled
    * 1 - Object is always visible within object view distance
    * 2 - Object is always visible within terrain view distance

    ⚠

    The limit is **500** map/static objects and **200** dynamic objects including config features and auto features (flying helicopters, airplanes).  
    The command returns [false](false "false") if the related limit is reached.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object setFeatureType type

Parameters:
:   object: [Object](Object "Object")
:   type: [Number](Number "Number") - the desired feature type

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if the feature is set, [false](false "false") otherwise (limit reached)

### Examples

Example 1:
:   Set a building to be always rendered:

    building setFeatureType 2;

### Additional Information

See also:
:   [setViewDistance](setViewDistance "setViewDistance") [setObjectViewDistance](setObjectViewDistance "setObjectViewDistance")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setFeatureType&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Oct 10, 2017 - 16:18 (UTC)
:   For world objects, command effect persists **after mission restart**. Map must be reloaded to automatically revert setting.

Retrieved from "<https://community.bistudio.com/wiki?title=setFeatureType&oldid=378060>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")