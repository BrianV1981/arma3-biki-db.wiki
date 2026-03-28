From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   A helper function for setting [rainParams](rainParams "rainParams") in multiplayer. The call to the function could be placed in [init.sqf](Event_Scripts#init.sqf "Event Scripts") to sync [rainParams](rainParams "rainParams") between all clients and JIP. Alternatively execute on server.

Execution:
:   [call](call "call")

Groups:
:   [Environment](offline_stub "Category:Function Group: Environment")

### Syntax

Syntax:
:   rainParams [call](call "call") BIS_fnc_setRain

Parameters:
:   rainParams: [Array](Array "Array") or [Config](Config "Config") - custom  [RainParticles](Arma_3__CfgWorlds_Config_Reference#class_RainParticles "Arma 3: CfgWorlds Config Reference") params, see [rainParams](rainParams "rainParams"). Use empty array [] or [configNull](configNull "configNull") to reset to default values

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   0 <setOvercast> 1;
    0 <setRain> 1;
    0 <setFog> 0.1; // snow affects visibility at distance
    <setHumidity> 0.9; // don't want to see dust clouds
    <enableEnvironment> [<false>, <true>]; // don't want to see snakes and butterflies either
    <forceWeatherChange>;
    [
    "a3\data_f\snowflake4_ca.paa", // rainDropTexture - 4 means it has 4 flakes in it. Other available textures: snowflake8_ca.paa, snowflake16_ca.paa
    4, // texDropCount - 4 because we are using texture with 4 flakes. Change to 8 or 16 in accordance with other textures used
    0.01, // minRainDensity
    25, // effectRadius
    0.05, // windCoef
    2.5, // dropSpeed
    0.5, // rndSpeed
    0.5, // rndDir
    0.07, // dropWidth
    0.07, // dropHeight
    [1, 1, 1, 0.5], // dropColor
    0.0, // lumSunFront
    0.2, // lumSunBack
    0.5, // refractCoef
    0.5, // refractSaturation
    <true>, // snow
    <false> // dropColorStrong
    ]
    <call> BIS_fnc_setRain;

### Additional Information

See also:
:   [rainParams](rainParams "rainParams") [setRain](setRain "setRain")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setRain&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setRain&oldid=370247>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Environment](offline_stub "Category:Function Group: Environment")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")
* [Functions: Server Execution](offline_stub "Category:Functions: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")