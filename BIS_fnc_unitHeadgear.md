From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Randomise headgear and facewear of a character.

    ⚠

    If the randomization is disabled, only strings parameters will be processed, array will be ignored and considered as false.

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")

### Syntax

Syntax:
:   [unit, headgear, facewear] call BIS_fnc_unitHeadgear

Parameters:
:   unit: [Object](Object "Object")
:   headgear: [Boolean](Boolean "Boolean"), [String](String "String") or [Array](Array "Array") - (Optional, default [false](false "false")) can be one of:

    * [Boolean](Boolean "Boolean") - if [false](false "false"), change nothing to the headgear
    * [String](String "String") - valid Headgear class or a valid class from [Description.ext CfgUnitTemplates](Description.ext#CfgUnitTemplates "Description.ext")
    * [Array](Array "Array") - headgear list with individual probability
:   facewear: [Boolean](Boolean "Boolean"), [String](String "String") or [Array](Array "Array") - (Optional, default [false](false "false")) can be one of:

    * [Boolean](Boolean "Boolean") - if [false](false "false"), change nothing to the facewear
    * [String](String "String") - valid facewear class or a valid class from [Description.ext CfgUnitTemplates](Description.ext#CfgUnitTemplates "Description.ext")
    * [Array](Array "Array") - facewear list with individual probability

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done

### Examples

Example 1:
:   [[this](Magic_Variables#this_2)] <call> BIS_fnc_unitHeadgear; // headgear and face wear, same as [this, [], []]
    [[this](Magic_Variables#this_2), [], []] <call> BIS_fnc_unitHeadgear; // headgear only
    [[this](Magic_Variables#this_2), <nil>, []] <call> BIS_fnc_unitHeadgear; // facewear only
    [[this](Magic_Variables#this_2), "myTemplate"] <call> BIS_fnc_unitHeadgear; // class defined in Description.ext - CfgUnitTemplates

### Additional Information

See also:
:   [Description.ext - CfgUnitTemplates](Description.ext#CfgUnitTemplates "Description.ext") [addGoggles](addGoggles "addGoggles") [addHeadgear](addHeadgear "addHeadgear")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_unitHeadgear&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_unitHeadgear&oldid=336872>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")