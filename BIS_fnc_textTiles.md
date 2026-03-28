From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![BIS fnc textTiles.gif](/wikidata/images/thumb/2/24/BIS_fnc_textTiles.gif/400px-BIS_fnc_textTiles.gif)](offline_stub)

    Shows an animated text with background tiles.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [content, position, tileSize, duration, fadeInOutTime, tileTransparency] spawn BIS_fnc_textTiles

Parameters:
:   content: [String](String "String") or [Structured Text](Structured_Text "Structured Text")

    * [String](String "String") - path to texure
    * [Structured Text](Structured_Text "Structured Text") - formatted text
:   position: [Boolean](Boolean "Boolean") or [Array](Array "Array") (optional, default [0, 0, 1, 1])

    * [Boolean](Boolean "Boolean") - [true](true "true") to use *mission area* set in the layout options, [false](false "false") for full screen
    * [Array](Array "Array") - screen space coordinates in format [x, y, w, h]
:   tileSize: [Number](Number "Number") or [Array](Array "Array") (optional, default 10 ([10,10])

    * [Number](Number "Number") - tile size in screen space coordinates. Tile will be square
    * [Array](Array "Array") - tile size in screen space coordinates in format [w, h]
:   duration: [Number](Number "Number") - (optional, default 5) duration in seconds
:   fadeInOutTime: [Number](Number "Number") or [Array](Array "Array") - (optional, default 0) duration of the fade effect in seconds

    * [Array](Array "Array") - format [fadeIn, fadeOut]
    * [Number](Number "Number") - duration of the fadeIn/Out effect
:   tileTransparency: [Number](Number "Number") - (optional, default 0.3) transparency or alpha value of the tiles. 0 means invisible and 1 fully visible

Return Value:
:   [Boolean](Boolean "Boolean") - returns always [true](true "true")

### Examples

Example 1:
:   [<parseText> "<t font='PuristaBold' size='1.6'>MyMission</t><br />by Username", <true>, <nil>, 7, 0.7, 0] <spawn> BIS_fnc_textTiles;

Example 2:
:   ["path\to\image.paa"] <spawn> BIS_fnc_textTiles;

### Additional Information

See also:
:   [BIS_fnc_dynamicText](BIS_fnc_dynamicText "BIS fnc dynamicText") [BIS_fnc_infoText](BIS_fnc_infoText "BIS fnc infoText") [BIS_fnc_typeText](BIS_fnc_typeText "BIS fnc typeText") [BIS_fnc_typeText2](BIS_fnc_typeText2 "BIS fnc typeText2") [BIS_fnc_EXP_camp_SITREP](BIS_fnc_EXP_camp_SITREP "BIS fnc EXP camp SITREP")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_textTiles&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_textTiles&oldid=349016>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")