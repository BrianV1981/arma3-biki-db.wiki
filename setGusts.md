From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Changes the gusts value smoothly during the given time (in seconds). A time of zero means there will be an immediate change.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   time setGusts value

Parameters:
:   time: [Number](Number "Number")
:   value: [Number](Number "Number") in range 0..1

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   60 setGusts 0.75;

### Additional Information

See also:
:   [gusts](gusts "gusts") [wind](wind "wind") [setWind](setWind "setWind")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setGusts&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Jul 06, 2022 - 04:17 (UTC)
:   Unlike most of weather commands, this one does not set gusts instantly but on next frame (in 2 frames in practice), so running it multiple times will overwrite each other. [setRainbow](setRainbow "setRainbow") has same behavior. In order to set gusts to some value and then have it change to another over time, you need to first do 0 setGusts 0 and then 100 setGusts 1 after 2 frames. Example:

    // Initial gusts you want
    0 setGusts 0;
    // A thread to wait for 2 frames
    (<diag_frameNo> [+](_) 2) <spawn> {
    <waitUntil> {
    // Code in braces is not executed until wanted frame is reached because of lazy evaluation
    <diag_frameNo> [>=](a_greater__b) [_this](Magic_Variables#this) [&&](a____b) {
    100 setGusts 1;
    <true>; // positive condition result to end waitUntil and spawned thread
    };
    };
    };

Retrieved from "<https://community.bistudio.com/wiki?title=setGusts&oldid=376959>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")