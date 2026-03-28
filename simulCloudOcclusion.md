From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Returns clouds occlusion between two given points.

Problems:
:   [![Eden Editor](/wikidata/images/thumb/0/0a/edenEditor_logo.png/48px-edenEditor_logo.png)](offline_stub "Eden Editor")

    SimulWeather seems to be disabled in [Eden Editor](offline_stub "Category:Eden Editor") and scenario preview.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   simulCloudOcclusion [pos1, pos2]

Parameters:
:   pos1: [Position](Position "Position")
:   pos2: [Position](Position "Position")

Return Value:
:   * [Number](Number "Number") - (0 - no clouds, 1 - full clouds)
    * [Nothing](Nothing "Nothing") - If arguments are incorrect
    * [Boolean](Boolean "Boolean") - Returns [false](false "false") if simulWeather is disabled

### Examples

Example 1:
:   <private> _posPlayer [=](a___b) <getPos> <player>;
    <private> _posAbovePlayer [=](a___b) [+](_)_posPlayer; _posAbovePlayer <set> [2,200];
    simulCloudOcclusion [_posPlayer, _posAbovePlayer];

### Additional Information

See also:
:   [setSimulWeatherLayers](setSimulWeatherLayers "setSimulWeatherLayers") [simulCloudDensity](simulCloudDensity "simulCloudDensity") [simulInClouds](simulInClouds "simulInClouds")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=simulCloudOcclusion&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 8 August, 2014 - 12:17

[Waffle SS.](offline_stub "User:Waffle SS.")
:   The **simulCloudOcclusion** command is not recognized on dedicated servers, and will produce an error. If you use this command, it **cannot** be anywhere within a script that is run on the dedicated server, or the entire script will halt. To get around this, you can use:

    <if> [!](__a)<isDedicated> <then> {[] <execVM> "simulCloudOcclusionScript.sqf"};

Retrieved from "<https://community.bistudio.com/wiki?title=simulCloudOcclusion&oldid=369177>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")