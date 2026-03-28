From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![BIS fnc typeText2.gif](/wikidata/images/thumb/e/e3/BIS_fnc_typeText2.gif/400px-BIS_fnc_typeText2.gif)](offline_stub)

    Types a structured text on the screen, letter by letter, cursor blinking. Note that line returns are manual, unlike [BIS_fnc_typeText](BIS_fnc_typeText "BIS fnc typeText").

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [stringLines, posX, posY, alignBottom, rootFormat, abortParams, abortCond, playSounds] call BIS_fnc_typeText2

Parameters:
:   stringLines:

    * [Array](Array "Array") of [Strings](String "String") - array containing lines of text with same structured text formatting.
    * [Array](Array "Array") of [Array](Array "Array") of [Strings](String "String") [text, format, color]
      + text: [String](String "String") - (Optional, default "")
      + format: [String](String "String") - (Optional, default "align = 'center' size = '0.7'") a linebreak is defined as "<br/>" **and this only!**
      + color: [String](String "String") - (Optional, default "#ffffff")
:   posX: [Number](Number "Number") - (Optional, default 0)
:   posY: [Number](Number "Number") - (Optional, default 0)
:   alignBottom: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true"))
:   rootFormat: [String](String "String") - (Optional, default "<t>%1</t>")
:   abortParams: [Array](Array "Array") - (Optional, default [])
:   abortCond: [Code](Code "Code") - (Optional, default { <false> })
:   playSounds: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true"))

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [
    [
    ["CAMP ROGAIN, ", "align = 'center' shadow = '1' size = '0.7' font='PuristaBold'"],
    ["RESUPPLY POINT", "align = 'center' shadow = '1' size = '0.7'", "#aaaaaa"],
    ["", "<br/>"], // line break
    ["10 MINUTES LATER...", "align = 'center' shadow = '1' size = '1.0'"]
    ]
    ] <spawn> BIS_fnc_typeText2;

Example 2:
:   [
    ["Hello there"],
    <safeZoneX>, <safeZoneH> [/](a___b) 2,
    <true>,
    "<t font='PuristaBold'>%1</t>",
    [],
    { <false> },
    <true>
    ] <spawn> BIS_fnc_typeText2;

### Additional Information

See also:
:   [BIS_fnc_dynamicText](BIS_fnc_dynamicText "BIS fnc dynamicText") [BIS_fnc_infoText](BIS_fnc_infoText "BIS fnc infoText") [BIS_fnc_textTiles](BIS_fnc_textTiles "BIS fnc textTiles") [BIS_fnc_typeText](BIS_fnc_typeText "BIS fnc typeText") [BIS_fnc_EXP_camp_SITREP](BIS_fnc_EXP_camp_SITREP "BIS fnc EXP camp SITREP")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_typeText2&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_typeText2&oldid=349484>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")