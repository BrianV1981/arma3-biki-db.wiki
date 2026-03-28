From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set overcast to given value smoothly during given time (in seconds). Zero time means immediate change.
    An overcast setting of zero means clear (sunny) weather, and one means storms and rain are very likely. Higher overcast values also result in higher [wind](wind "wind") speeds.

Multiplayer:
:   **Pre Arma 3:** Each client and the server can have differing overcast values.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    In Arma 3 weather values are periodically synchronised with the server.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   time setOvercast overcast

Parameters:
:   time: [Number](Number "Number") - in seconds
:   overcast: [Number](Number "Number") - in range 0..1

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   60 setOvercast 0.5;

### Additional Information

See also:
:   [overcast](overcast "overcast") [nextWeatherChange](nextWeatherChange "nextWeatherChange") [simulSetHumidity](simulSetHumidity "simulSetHumidity")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setOvercast&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hardrock](offline_stub "User:Hardrock") - [c](offline_stub "Special:Contributions/Hardrock")
:   Posted on Aug 04, 2006 - 14:00 (UTC)
:   *Notes from before the conversion:*
    Use [setRain](setRain "setRain") if you want to make sure it rains.

[Ceeeb](offline_stub "User:Ceeeb") - [c](offline_stub "Special:Contributions/Ceeeb")
:   Posted on Apr 20, 2007 - 04:24 (UTC)
:   Only one script command induced weather change (either setOvercast or [setFog](setFog "setFog")) can be happening at a time. Starting a new weather change will immediately halt the current weather change. [SetRain](setRain "setRain") changes are independent and can occur simultaneously to a weather change.

[DnA](offline_stub "User:DnA") - [c](offline_stub "Special:Contributions/DnA")
:   Posted on Aug 14, 2013 - 11:22 (UTC)
:   Arma 3's volumetric clouds cannot be instantly changed (it would take up to a few seconds to do a full recompute). Therefore, *0 setOvercast 0* will not have the desired effect. You can use [skipTime](skipTime "skipTime") to get to the desired cloud coverage.
      
      
    NOTE: To get instant, seamless overcast change to overcast 1 advance the time 24 hours with [skipTime](skipTime "skipTime") while setting overcast transition time to 86400 seconds (24 hours) - [Killzone_Kid](offline_stub "User:Killzone Kid") (12:08, 15 August 2013)

    86400 setOvercast 1;
    <skipTime> 24;
    // to remain on the same date:
    <skipTime> -24;
    86400 setOvercast 1;
    <skipTime> 24;

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 28, 2013 - 11:06 (UTC)
:   With removal of [simulSetHumidity](simulSetHumidity "simulSetHumidity"), in order to add instant cloud cover, execute [simulWeatherSync](simulWeatherSync "simulWeatherSync") with delay (for now):

    <skipTime> -24;
    86400 setOvercast 1;
    <skipTime> 24;
    0 <spawn> {
    <sleep> 0.1;
    <simulWeatherSync>;
    };

    There is slight freeze with simul command.

[Adanteh](offline_stub "User:Adanteh (page does not exist)") - [c](offline_stub "Special:Contributions/Adanteh")
:   Posted on Aug 21, 2015 - 19:58 (UTC)
:   Delay in Arma 3 doesn't work for quick changes. Using 120 setOvercast 1 only reaches full overcast after about 50 minutes.
    Using [setTimeMultiplier](setTimeMultiplier "setTimeMultiplier") does speed up the overcast, but it doesn't render any clouds.
    You will need to [skipTime](skipTime "skipTime") or [forceWeatherChange](forceWeatherChange "forceWeatherChange") to render clouds if you want it to happen within the hour.

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on May 05, 2016 - 00:41 (UTC)
:   Actual transition time is inversely proportional to the [timeMultiplier](timeMultiplier "timeMultiplier"). For example, a time of 7200 (2 hours) and a timeMultiplier of 2 will result in a real-life transition time of 7200 / 2 = 3600 (1 hour).  
    In case of overcast, a timeMultiplier > 1 will cause gradual desyncing of the cloud cover with the [overcast](overcast "overcast") value, so it is advised that you multiply the transition time by the multiplier, i.e. :

    (7200 [*](a___b) <timeMultiplier>) setOvercast 1

Retrieved from "<https://community.bistudio.com/wiki?title=setOvercast&oldid=376723>"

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
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")