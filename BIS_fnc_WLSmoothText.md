From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.86") [1.86](offline_stub "Category:Introduced with Arma 3 version 1.86")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Display given text smoothly.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Warlords](offline_stub "Category:Function Group: Warlords")[GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [text, nbOfLines, duration, color, outline] call BIS_fnc_WLSmoothText

Parameters:
:   text: [String](String "String") - text to display
:   nbOfLines: [Number](Number "Number") - (Optional, default 3) maximum number of lines to be shown at the same time
:   duration: [Number](Number "Number") - (Optional, default 5) on-screen duration
:   color: [Color (RGBA)](Color "Color") - (Optional, default [1,1,1,1]) text color
:   outline: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to outline the text, [false](false "false") not to

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["Hello, hidden FX", 2, 3, [1,0,0,1], <true>] <spawn> BIS_fnc_WLSmoothText; // no sounds, letters appear in a smooth transition

### Additional Information

See also:
:   [Arma 3: Notification](Arma_3__Notification "Arma 3: Notification") [BIS_fnc_titleText](BIS_fnc_titleText "BIS fnc titleText") [BIS_fnc_typeText](BIS_fnc_typeText "BIS fnc typeText") [BIS_fnc_typeText2](BIS_fnc_typeText2 "BIS fnc typeText2")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_WLSmoothText&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_WLSmoothText&oldid=326960>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.86](offline_stub "Category:Introduced with Arma 3 version 1.86")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Warlords](offline_stub "Category:Function Group: Warlords")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")