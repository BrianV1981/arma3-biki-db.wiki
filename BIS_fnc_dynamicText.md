From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Shows dynamic opening credits or any type of text.  

    [![BIS fnc dynamicText v2.gif](/wikidata/images/thumb/2/22/BIS_fnc_dynamicText_v2.gif/400px-BIS_fnc_dynamicText_v2.gif)](offline_stub)

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [text, x, y, duration, fadeInTime, deltaY, rscLayer] spawn BIS_fnc_dynamicText

Parameters:
:   text: [String](String "String") - text to display
:   x: [Number](Number "Number") or [Array](Array "Array") - (Optional, default -1)

    * [Number](Number "Number") - Position in x
    * [Array](Array "Array")
      + 0: Position in x
      + 1: Width of the control
:   y: [Number](Number "Number") or [Array](Array "Array") - (Optional, default -1)

    * [Number](Number "Number") - Position in y
    * [Array](Array "Array")
      + 0: Position in y
      + 1: Height of the control
:   duration: [Number](Number "Number") - (Optional, default 4) display duration
:   fadeInTime: [Number](Number "Number") - (Optional, default 1) fade-in time
:   deltaY: [Number](Number "Number") - (Optional, default 0) Y position delta:

    * = 0: Text will not move
    * > 0: Text will move down
    * < 0: Text will move up

    *duration* and the absolute *deltaY* value will influence the movement speed.
:   rscLayer: [Number](Number "Number") - resource layer

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["<t color='#ff0000' size='.8'>Warning!<br />Stop doing what you are doing</t>",-1,-1,4,1,0,789] <spawn> BIS_fnc_dynamicText;

### Additional Information

See also:
:   [BIS_fnc_infoText](BIS_fnc_infoText "BIS fnc infoText") [BIS_fnc_textTiles](BIS_fnc_textTiles "BIS fnc textTiles") [BIS_fnc_typeText](BIS_fnc_typeText "BIS fnc typeText") [BIS_fnc_typeText2](BIS_fnc_typeText2 "BIS fnc typeText2") [BIS_fnc_EXP_camp_SITREP](BIS_fnc_EXP_camp_SITREP "BIS fnc EXP camp SITREP")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_dynamicText&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_dynamicText&oldid=330683>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Functions](offline_stub "Category:Arma 2: Operation Arrowhead: New Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")