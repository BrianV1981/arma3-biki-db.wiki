From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.75") [1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets rain density smoothly over the given transition time. A transition time of zero means an immediate change.
    A rain density of zero is no rain, one is maximum rain. Rain is not possible when [overcast](overcast "overcast") is less than 0.7.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 this command is multiplayer-synchronised:

    * if executed on the server, the changes will propagate globally.
    * if executed on a client, the effect is local, temporary and will soon change to the server setting.

    Minimum [overcast](overcast "overcast") needed for rain in Arma 3 is **0.5**.

    ⚠

    Alternative syntaxes ([Syntax 2](#Syntax_2) and [Syntax 3](#Syntax_3)):

    * set rain particle params. Rain particles params are client-side params and are ignored on dedicated server. Use helper function [BIS_fnc_setRain](BIS_fnc_setRain "BIS fnc setRain") if sync is needed in Multiplayer
    * have a **[local](Multiplayer_Scripting#Locality "Multiplayer Scripting")** [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") effect

Multiplayer:
:   Prior to Arma 3, each client and the server could have different rain values.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax 1

Syntax:
:   time setRain rain

Parameters:
:   time: [Number](Number "Number") - transition time in seconds to the new value
:   rain: [Number](Number "Number") in range 0..1 - new rain value

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

### Syntax 2

Syntax:
:   setRain rainParams

Parameters:
:   rainParams: [Array](Array "Array") of [Anything](Anything "Anything") - custom  [RainParticles](Arma_3__CfgWorlds_Config_Reference#class_RainParticles "Arma 3: CfgWorlds Config Reference") params - see [rainParams](rainParams "rainParams"). Use empty array [] to reset to default config values

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

### Syntax 3

Syntax:
:   setRain config

Parameters:
:   config: [Config](Config "Config") - config path to a custom class, which contains  [RainParticles](Arma_3__CfgWorlds_Config_Reference#class_RainParticles "Arma 3: CfgWorlds Config Reference") class. Use [configNull](configNull "configNull") to reset to default config values

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   60 setRain 1;

Example 2:
:   Force no rain:

    0 setRain 0;
    <forceWeatherChange>;
    999999 setRain 0;

Example 3:
:   See also [BIS_fnc_setRain](BIS_fnc_setRain "BIS fnc setRain") since Arma 3 v2.10:

    0 <setOvercast> 1;
    0 setRain 1;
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
    <call> <BIS_fnc_setRain>;

### Additional Information

See also:
:   [rainParams](rainParams "rainParams") [BIS_fnc_setRain](BIS_fnc_setRain "BIS fnc setRain") [overcast](overcast "overcast") [setOvercast](setOvercast "setOvercast") [rain](rain "rain") [nextWeatherChange](nextWeatherChange "nextWeatherChange") [forceWeatherChange](forceWeatherChange "forceWeatherChange") [setFog](setFog "setFog") [setHumidity](setHumidity "setHumidity")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setRain&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Zapat](offline_stub "User:Zapat (page does not exist)") - [c](offline_stub "Special:Contributions/Zapat")
:   Posted on Dec 15, 2015 - 14:31 (UTC)
:   [setTimeMultiplier](setTimeMultiplier "setTimeMultiplier") does **not** affect transition time.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Nov 16, 2016 - 22:06 (UTC)
:   Using [Example 2](#Example_2) on dedicated server might need additional interference on JIP clients. The reason is that JIP has [rain](rain "rain") value > 0 slowly changing to 0. To force client to sync one can execute this on client:

    <skipTime> 1; <skipTime> -1;

Retrieved from "<https://community.bistudio.com/wiki?title=setRain&oldid=377884>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")