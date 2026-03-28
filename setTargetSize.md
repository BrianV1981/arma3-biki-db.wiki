From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

⚠

Only available in [Development](Arma_3__Steam_Branches#Arma_3 "Arma 3: Steam Branches") branch(es) until its release with Arma 3 patch **v2.22**.

### Description

Description:
:   Sets target size (see irTargetSize and others from vehicle config) override on vehicle.
    Returns the previously active values. Note if the array is empty, it will only return the previous/current values, and not set new ones. So this also functions as a getter.

Groups:
:   [Uncategorised](offline_stub "Category:Command Group: Uncategorised")

### Syntax

Syntax:
:   vehicle setTargetSize [(visualTargetSize, irTargetSize, radarTargetSize)]

Parameters:
:   vehicle: [Object](Object "Object") - A transport vehicle
:   visualTargetSize: [Number](Number "Number") - -1 to disable override and use config values. Otherwise value between 0-2
:   irTargetSize: [Number](Number "Number")
:   radarTargetSize: [Number](Number "Number")

Return Value:
:   [visualTargetSize, irTargetSize, radarTargetSize] [Array](Array "Array") - the values before setting new sizes

### Examples

Example 1:
:   _previous [=](a___b) <vehicle> <player> setTargetSize [0,0,0];

Example 2:
:   _sizes [=](a___b) <vehicle> <player> setTargetSize [];

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setTargetSize&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setTargetSize&oldid=378199>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Development Branch](offline_stub "Category:Arma 3: Scripting Commands: Development Branch")
* [Command Group: Uncategorised](offline_stub "Category:Command Group: Uncategorised")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")