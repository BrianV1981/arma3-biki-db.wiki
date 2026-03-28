From Bohemia Interactive Community

(Redirected from [setFog array](index "setFog array"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Smoothly change the fog over given time (in seconds). See also [fogParams](fogParams "fogParams").

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    This command is MP synchronised, if executed on server, the changes will propagate globally. If executed on client effect is temporary as it will soon change to the server setting.

Multiplayer:
:   Before Arma 3, server and clients could have each a different (local) fog value.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   time setFog fog

Parameters:
:   time: [Number](Number "Number") - transition time to the new value
:   fog: [Number](Number "Number") - fog density in range 0..1

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

### Alternative Syntax

Syntax:
:   time setFog [fogValue, fogDecay, fogBase]

Parameters:
:   time: [Number](Number "Number") - transition time to the new value
:   fogValue: [Number](Number "Number") - normal [fog](fog "fog") value that represents fog density at *fogBase* level, in range 0..1
:   fogDecay: [Number](Number "Number") - decay of fog density with altitude, in range -1..1; a negative value means a "ceiling" fog
:   fogBase: [Number](Number "Number") - base altitude ([ASL](Position#PositionASL "Position")) of fog (in meters), in range -5000..5000

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   15 setFog 0.5;

Example 2:
:   Force no fog:

    0 setFog 0;
    // forceWeatherChange; // change is immediate
    999999 setFog 0;

Example 3:
:   // Arma 3 examples:
    0 setFog [1, 0.01, 0];
    0 setFog [1, -1, 70]; // mountain fog, starts from 70m ASL and thickens the higher you climb
    0 setFog [1, 1, 60]; // valley fog, starts from 60m ASL and thickens the lower you descend
    0 setFog [1, 1, 0]; // fooooog on the waaaater

### Additional Information

See also:
:   [Arma 3: Improved Fog](Arma_3__Improved_Fog "Arma 3: Improved Fog") [fog](fog "fog") [fogParams](fogParams "fogParams") [fogForecast](fogForecast "fogForecast") [nextWeatherChange](nextWeatherChange "nextWeatherChange") [forceWeatherChange](forceWeatherChange "forceWeatherChange") [setRain](setRain "setRain")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setFog&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ceeeb](offline_stub "User:Ceeeb") - [c](offline_stub "Special:Contributions/Ceeeb")
:   Posted on Apr 20, 2007 - 04:25 (UTC)
:   Only one script command induced weather change (either [setOvercast](setOvercast "setOvercast") or setFog) can be happening at a time.
    Starting a new weather change will immediately halt the current weather change.
    [setRain](setRain "setRain") changes are independent and can occur simultaneously to a weather change.

[Zapat](offline_stub "User:Zapat (page does not exist)") - [c](offline_stub "Special:Contributions/Zapat")
:   Posted on Dec 15, 2015 - 14:32 (UTC)
:   [setTimeMultiplier](setTimeMultiplier "setTimeMultiplier") DOES affect transition time.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jan 10, 2019 - 10:23 (UTC)
:   A little information about how Alt Syntax works.
    The *fogValue* is normal [fog](fog "fog") value that could be set independently with original setFog command.
    *fogBase* is the ASL altitude at which the fog will start. 0 is the sea level. *fogDecay* is how defined the fog start is. The more defined, the denser is the fog.
    1 (or -1) are the max values. If it is positive the fog will be generated below *fogBase* line, if negative, above it.
    If *fogDecay* is small, the fog will transition more smoothly from no fog to full fog, and because of that it will cross *fogBase* line by quite a lot, depending on how small is *fogDecay* value.
    Current values of *fogDecay* and *fogBase* can be retrieved with [fogParams](fogParams "fogParams").

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Jul 05, 2022 - 05:29 (UTC)
:   Few notes about network behavior of the fog:

    * Fog is the only weather parameter that is *almost* properly network-synchronized by the engine. You can rely on it for both connected players and JIP players without jumping through hoops like other weather commands.
    * *time* is not synchronized over the network exactly, fog values changes will be linear over time where you run the command, while network-synced *time* will be non-linear, but in the end fog is still will be somewhat close between clients and servers, so its not much of a game breaker.
    * Say fog all 0 on both server and client, instantly setting fog on the server with 0 setFog 1 or even 0 setFog [1,1,1] will not set it instantly on clients, but rather interpolate it there over few seconds (~10-15), non-linearly (slower the closer it gets to server values)
    * Setting *fogValue* to values above 1 is allowed where you run the command, but network sync will still clamp it to 1, so if you do 0 setFog 100, clients will still interpolate *fogValue* to 1, including JIP, so make sure you don't set it above 1 if you expect consistent values between server and client for some calculations.

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Aug 01, 2022 - 09:43 (UTC)
:   Be aware that this command is affected by [setWindStr](setWindStr "setWindStr") and [windStr](windStr "windStr")! Max fogValue = 1 - windStr, so if you do 0 <setWindStr> 1, setting any fog with time>0 will actually set fog to 0! Doing instant fog changes with time=0 strangely still works though.

Retrieved from "<https://community.bistudio.com/wiki?title=setFog&oldid=370471>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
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