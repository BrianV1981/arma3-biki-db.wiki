From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Add an AAN overlay to the screen, with one headline and a rolling text on the bottom.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [headline, rollingText] spawn BIS_fnc_AAN

Parameters:
:   headline: [Structured Text](Structured_Text "Structured Text") - main title, shown in bigger size
:   rollingText: [Structured Text](Structured_Text "Structured Text") - bottom text under *headline* scrolling right to left

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [
    <parseText> "<t size='2'>AAN live in Takistan</t>",
    <parseText> "Weather coming up hot and steamy - Takistan shelled again from border area"
    ] <spawn> BIS_fnc_AAN;

### Additional Information

See also:
:   [parseText](parseText "parseText") [BIS_fnc_showAANArticle](BIS_fnc_showAANArticle "BIS fnc showAANArticle")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_AAN&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Triteyker-](offline_stub "User:Triteyker- (page does not exist)") - [c](offline_stub "Special:Contributions/Triteyker-")
:   Posted on Sep 28, 2014 - 19:42 (UTC)
:   Maximum size (added with <t size='x'></t> parameters) for the headline is 2 if you want another, size 1 text under it. Size 2.5 to 3 seems to be the max size for the headline if you don't want it to disappear.  
    Rolling text size has to be 1 or else it disappears entirely. Time in the bottom right is ingame time (see [setDate](setDate "setDate")). Do note that this function cannot center on an object, and additional camera work is required to achieve such effects. It merely adds an overlay to the screen, and the player retains control even with the overlay active.

[Jaffa](offline_stub "User:Jaffa") - [c](offline_stub "Special:Contributions/Jaffa")
:   Posted on Aug 05, 2015 - 22:38 (UTC)
:   To remove the overlay you must close the display from the BIS_AAN UI Namespace variable.
    i.e.

    (<uiNamespace> <getVariable> "BIS_AAN") <closeDisplay> 1;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_AAN&oldid=328448>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Functions](offline_stub "Category:Arma 2: Operation Arrowhead: New Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")