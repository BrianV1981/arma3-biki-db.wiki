From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns true if all given units are able to fire at given position with given magazineType.

Groups:
:   [Artillery](offline_stub "Category:Command Group: Artillery")

### Syntax

Syntax:
:   pos inRangeOfArtillery [units, magazineType]

Parameters:
:   pos: [Position](Position "Position")
:   units: [Array](Array "Array") of [Objects](Object "Object") - array of units.
:   magazineType: [String](String "String") - **case-sensitive**

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _isInRange [=](a___b) <getMarkerPos> "myTarget" inRangeOfArtillery [[myArty], "32Rnd_155mm_Mo_shells"];

### Additional Information

See also:
:   [getArtilleryAmmo](getArtilleryAmmo "getArtilleryAmmo") [commandArtilleryFire](commandArtilleryFire "commandArtilleryFire") [doArtilleryFire](doArtilleryFire "doArtilleryFire") [enableEngineArtillery](enableEngineArtillery "enableEngineArtillery") [getArtilleryComputerSettings](getArtilleryComputerSettings "getArtilleryComputerSettings") [shownArtilleryComputer](shownArtilleryComputer "shownArtilleryComputer") [getArtilleryETA](getArtilleryETA "getArtilleryETA")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=inRangeOfArtillery&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Jul 10, 2015 - 19:46 (UTC)
:   Using an empty artillery vehicle will return false.

Retrieved from "<https://community.bistudio.com/wiki?title=inRangeOfArtillery&oldid=347548>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Artillery](offline_stub "Category:Command Group: Artillery")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")