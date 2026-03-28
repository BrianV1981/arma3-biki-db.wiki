From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns fatigue of given unit.

Groups:
:   [Stamina System](offline_stub "Category:Command Group: Stamina System")

### Syntax

Syntax:
:   getFatigue unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   <if> (getFatigue <player> [<](a_less_b) 0.5) <then> { <player> <sideChat> "I'm good to go!" };

### Additional Information

See also:
:   [setFatigue](setFatigue "setFatigue") [enableFatigue](enableFatigue "enableFatigue") [getStamina](getStamina "getStamina")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getFatigue&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Apr 05, 2014 - 09:30 (UTC)
:   getFatigue can be applied to remote unit however it will not read the changes made to unit's fatigue with [setFatigue](setFatigue "setFatigue") command. Only natural changes resulting from unit moving will be counted.
    When applied to local unit, it will read resulting value of natural fatigue combined with artificial changes added locally by [setFatigue](setFatigue "setFatigue").
    In short, the server wouldn't know the correct value of remote unit's fatigue if you used [setFatigue](setFatigue "setFatigue") on the unit prior.

Retrieved from "<https://community.bistudio.com/wiki?title=getFatigue&oldid=363589>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Stamina System](offline_stub "Category:Command Group: Stamina System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")