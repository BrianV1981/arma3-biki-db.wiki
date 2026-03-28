From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Displays multiple lines of text in given order.  
    [![BIS fnc EXP camp SITREP.gif](/wikidata/images/1/13/BIS_fnc_EXP_camp_SITREP.gif)](offline_stub)

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Campaign](offline_stub "Category:Function Group: Campaign")[GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [line1, line2, lineX] spawn BIS_fnc_EXP_camp_SITREP

Parameters:
:   line#: [Array](Array "Array") - lines to be displayed, format [text, fadeInTime, waitTime, fadeOutTime]:

    * 0: text: [String](String "String") - text to be displayed
    * 1: fadeInTime: [Number](Number "Number") - (Optional, default 2) fade-in duration in seconds
    * 2: waitTime: [Number](Number "Number") - (Optional, default 1) how many seconds to wait before showing the next line
    * 3: fadeOutTime: [String](String "String") - (Optional, default 2) fade-out duration in seconds. It is only used by the last line. Fades all other lines as well

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if successful, [false](false "false") if not

### Examples

Example 1:
:   [["line1", 4, 5], ["line2", 3, 5, 8]] <spawn> BIS_fnc_EXP_camp_SITREP;

### Additional Information

See also:
:   [BIS_fnc_dynamicText](BIS_fnc_dynamicText "BIS fnc dynamicText") [BIS_fnc_infoText](BIS_fnc_infoText "BIS fnc infoText") [BIS_fnc_textTiles](BIS_fnc_textTiles "BIS fnc textTiles") [BIS_fnc_typeText2](BIS_fnc_typeText2 "BIS fnc typeText2")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_EXP_camp_SITREP&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_EXP_camp_SITREP&oldid=337428>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Campaign](offline_stub "Category:Function Group: Campaign")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")