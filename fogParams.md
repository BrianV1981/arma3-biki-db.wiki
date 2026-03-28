From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   A getter for [setFog](setFog "setFog") (Alt Syntax). Returns extended params for the fog

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   fogParams

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number") - in [setFog](setFog "setFog") format: [fogValue, fogDecay, fogBase]

### Examples

Example 1:
:   <private> _fog [=](a___b) fogParams;

### Additional Information

See also:
:   [setFog](setFog "setFog") [fog](fog "fog") [fogForecast](fogForecast "fogForecast") [rainParams](rainParams "rainParams")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=fogParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Sep 23, 2023 - 06:51 (UTC)
:   To return a position (ASL Height)'s approx. fog level

    <private> _getFogPowerASL [=](a___b) {
    fogParams <params> ["_fogPower","_fogDecay","_fogHeight"] ;
    <private> _height [=](a___b) [_this](Magic_Variables#this) <-> _fogHeight;
    (_fogPower [*](a___b) 0.5 [^](a___b) (_height [*](a___b) _fogDecay [/](a___b) 2.45) <max> 0)
    };
    (<AGLToASL> (<positionCameraToWorld> [0,0,0]) [#](a_hash_b) 2) <call> _getFogPowerASL;

    Note that, this could return >1 value if fogDecay is not 0.

Retrieved from "<https://community.bistudio.com/wiki?title=fogParams&oldid=353028>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")