From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Changes the wind strength smoothly during the given time (in seconds). A time of zero means there will be an immediate change.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   time setWindStr value

Parameters:
:   time: [Number](Number "Number")
:   value: [Number](Number "Number") - new value in range 0..1

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   60 setWindStr 0.8; // set the wind strength to 0.8 gradually over the next 60 seconds

### Additional Information

See also:
:   [setWind](setWind "setWind") [setWindForce](setWindForce "setWindForce")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setWindStr&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Aug 01, 2022 - 09:39 (UTC)
:   This weird command affects `setFog` by limiting maximum number of fogValue you can have. If you do 0 setWindStr 1, setting any fog with time > 0 will reduce the fog to 0 over provided time. Setting fog instantly with time = 0 will set the desired value properly though. The formula is: max fogValue = 1 - windStr

Retrieved from "<https://community.bistudio.com/wiki?title=setWindStr&oldid=370475>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")