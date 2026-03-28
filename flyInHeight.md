From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the flying altitude for aircraft relatively to the ground surface. Avoid too low altitudes, as helicopters and planes won't evade trees and obstacles on the ground. The default flying altitude is 100 meters. The minimum height is 20 meters.

    ⓘ

    Height measurement is relative to the pilot and can be approximated with <ASLToAGL> <eyePos> <driver> _aircraft;.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   aircraft flyInHeight altitude

Parameters:
:   aircraft: [Object](Object "Object")
:   altitude: [Number](Number "Number") - flying altitude in meters

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   aircraft flyInHeight [altitude, forced]

Parameters:
:   aircraft: [Object](Object "Object")
:   altitude: [Number](Number "Number") - flying altitude in meters
:   forced: [Boolean](Boolean "Boolean") - [true](true "true") to force altitude in all cases, [false](false "false") to behave like main syntax

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _helicopter flyInHeight 40;

Example 2:
:   // for altitudes below 10m
    _helicopter flyInHeight 5; // helicopter will land
    _helicopter flyInHeight [5, <true>]; // helicopter will hover at 5m altitude
    // on a landed helicopter
    _helicopter flyInHeight 50; // helicopter will not move until a waypoint is added
    _helicopter flyInHeight [50, <true>]; // helicopter will start to rise immediately

### Additional Information

See also:
:   [flyInHeightASL](flyInHeightASL "flyInHeightASL")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=flyInHeight&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hardrock](offline_stub "User:Hardrock") - [c](offline_stub "Special:Contributions/Hardrock")
:   Posted on Aug 04, 2006 - 12:50 (UTC)
:   *Notes from before the conversion:*  
    From [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.80") [1.80](offline_stub "Category:Introduced with Operation Flashpoint version 1.80") - flyInHeight now affects not only helicopters, but also planes.

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Dec 16, 2008 - 01:34 (UTC)
:   A flyInHeight of 0 will keep the chopper pinned to the ground, even when the engines have been started.

[Jtgibson](offline_stub "User:Jtgibson") - [c](offline_stub "Special:Contributions/Jtgibson")
:   Posted on Apr 11, 2009 - 00:53 (UTC)
:   [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

    If a helo has no waypoints, it will assume a low hover without regard to this setting.

    ⚠

    This comment does not apply to the [alternative syntax](#Syntax_2).

[OverlordZorn](offline_stub "User:OverlordZorn") - [c](offline_stub "Special:Contributions/OverlordZorn")
:   Posted on Aug 01, 2025 - 17:11 (UTC)
:   As of 2.20:
      
    - when altitude is greater or equal 10, collision avoidance will maintain priority and the rotary airframe stays around 20~35 meters ATL, depending on nearby objects.
      
    - when altitude is lower then 10, for example, 9.99999, it seems that collision avoidance is disabled and the airframe will maintain the desired ATL.

Retrieved from "<https://community.bistudio.com/wiki?title=flyInHeight&oldid=376081>"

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
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")