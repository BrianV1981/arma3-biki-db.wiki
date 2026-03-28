From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Types a structured text on the screen, letter by letter, cursor blinking.  

    [![BIS fnc typeText.gif](/wikidata/images/thumb/f/fe/BIS_fnc_typeText.gif/400px-BIS_fnc_typeText.gif)](offline_stub)

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [stringLines, posX, posY, rootFormat] spawn BIS_fnc_typeText

Parameters:
:   stringLines:

    * [Array](Array "Array") of [Strings](String "String") - array containing lines of text with same structured text formatting.
    * [Array](Array "Array") of [Arrays](Array "Array") format [text, format, blinkCount]:
      + text: [String](String "String") - (Optional, default "")
      + format: [String](String "String") - (Optional, default "<t align = 'center' shadow = '1' size = '0.7'>%1</t><br/>")
      + blinkCount: [Number](Number "Number") - (Optional, default 5) number of cursor blinks after text typing
:   posX: [Number](Number "Number") - (Optional, default 0)
:   posY: [Number](Number "Number") - (Optional, default 0)
:   rootFormat: [String](String "String") - (Optional, default "<t>%1</t>") the parent format

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [
    [
    ["CAMP ROGAIN,", "<t align = 'center' shadow = '1' size = '0.7' font='PuristaBold'>%1</t>"],
    ["RESUPPLY POINT", "<t align = 'center' shadow = '1' size = '0.7'>%1</t><br/>"],
    ["10 MINUTES LATER ...", "<t align = 'center' shadow = '1' size = '1.0'>%1</t>", 15]
    ]
    ] <spawn> BIS_fnc_typeText;

Example 2:
:   [
    [
    ["Hello there...", <nil>, 30]
    ],
    0, <safeZoneY> [+](_) <safeZoneH> [/](a___b) 2
    ] <spawn> BIS_fnc_typeText;

### Additional Information

See also:
:   [BIS_fnc_dynamicText](BIS_fnc_dynamicText "BIS fnc dynamicText") [BIS_fnc_infoText](BIS_fnc_infoText "BIS fnc infoText") [BIS_fnc_textTiles](BIS_fnc_textTiles "BIS fnc textTiles") [BIS_fnc_typeText2](BIS_fnc_typeText2 "BIS fnc typeText2")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_typeText&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_typeText&oldid=329328>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")