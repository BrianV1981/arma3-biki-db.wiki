From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set units' stamina (seconds until depletion)

Groups:
:   [Stamina System](offline_stub "Category:Command Group: Stamina System")

### Syntax

Syntax:
:   unit setStamina stamina

Parameters:
:   unit: [Object](Object "Object")
:   stamina: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> setStamina 42;

### Additional Information

See also:
:   [setStaminaScheme](setStaminaScheme "setStaminaScheme") [getStamina](getStamina "getStamina") [enableStamina](enableStamina "enableStamina") [setFatigue](setFatigue "setFatigue") [getFatigue](getFatigue "getFatigue") [Arma 3: Stamina](Arma_3__Stamina "Arma 3: Stamina")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setStamina&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2015-12-30 - 01:50 (UTC)

[Molaron](offline_stub "User:Molaron (page does not exist)")
:   "setStamina" has the same effect as "setFatigue".

:   Posted on 2018-12-26 - 11:34 (UTC)

[demellion](offline_stub "User:Demellion")
:   Note that setStamina will not be able to exceed a 100% stamina value given by the engine. It will minimize to a maximum possible value, similar to application of the old command [setFatigue](setFatigue "setFatigue") in a range of **0..1**. Example:

    <getStamina> <player>; // 8.58
    <getFatigue> <player>; // 0
    <player> setStamina 50; // This will be minimized to 8.58 on next unit simulation cycle.

Retrieved from "<https://community.bistudio.com/wiki?title=setStamina&oldid=369292>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Stamina System](offline_stub "Category:Command Group: Stamina System")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")