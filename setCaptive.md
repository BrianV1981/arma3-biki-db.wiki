From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Mark a unit as captive. If unit is a vehicle, commander is marked. A captive unit:

    * is seen as belonging to the [civilian](civilian "civilian") [Side](Side "Side")
    * will not be fired upon
    * will still shoot at its real side's enemies
    * will make its killer earn/lose [score](score "score")/[rating](rating "rating") as usual
    * will not get its weapons removed (see [removeAllWeapons](removeAllWeapons "removeAllWeapons"))
    * will not trigger "detected by" conditions for its original [Side](Side "Side").

    ⓘ

    The number used as status can be retrieved by [captiveNum](captiveNum "captiveNum") to keep track of the captivity status at a finer resolution (e.g. handcuffed, grouped, etc).

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Sides](offline_stub "Category:Command Group: Sides")

### Syntax

Syntax:
:   unitName setCaptive status

Parameters:
:   unitName: [Object](Object "Object")
:   status: [Boolean](Boolean "Boolean") - [true](true "true") means [captive](captive "captive")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

### Alternative Syntax

Syntax:
:   unitName setCaptive statusNumber

Parameters:
:   unitName: [Object](Object "Object")
:   statusNumber: [Number](Number "Number") - zero means non-captive, a non-zero value means [captive](captive "captive"); see [captiveNum](captiveNum "captiveNum")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldier1 setCaptive <true>;
    <side> _soldier1; // returns civilian
    <side> <group> _soldier1; // returns e.g blufor

Example 2:
:   _soldier1 setCaptive 1;
    <captive> _soldier1; // returns true
    _soldier1 setCaptive 42;
    <captive> _soldier1; // returns true
    _soldier1 setCaptive 0;
    <captive> _soldier1; // returns false

### Additional Information

See also:
:   [captive](captive "captive") [captiveNum](captiveNum "captiveNum")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setCaptive&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Talkingtoaj](offline_stub "User:Talkingtoaj") - [c](offline_stub "Special:Contributions/Talkingtoaj")
:   Posted on Jan 01, 2011 - 13:11 (UTC)
:   If you change a unit from captive to no longer captive (for example, to "reveal" an undercover unit), enemy units that already have prior knowledge of the unit as a captive will only partially engage, making it very easy for the undercover unit. This seems to be a bug.
    However other enemy unit the unit later encounters will engage freely with full force.

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Nov 19, 2017 - 10:58 (UTC)
:   **[Talkingtoaj](offline_stub "User:Talkingtoaj")**'s note does not apply to Arma 3 anymore (earlier than 1.76)  
    A captive unit will immediately be shot (after a normal "human" reaction time from the AI)

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Apr 26, 2022 - 01:15 (UTC)
:   In **A3 2.08.149102**, entering an empty vehicle with the same [side](side "side") as the player as defined in <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _vehicleClassname [>>](config_greater_greater_name) "side" will briefly switch the side of the vehicle to the side of the player soldier (specifically, while the get in animation is playing), even if captive. Once exiting the vehicle, it will retain that side until the player enters a new vehicle or, seemingly arbitrarily, moves more than 100 meters away from the vehicle <player> <distance> _vehicle [>](a_greater_b) 100. If the player gets within 100 meters of the vehicle without entering a new vehicle, it will again switch to the players side. This is probably a bug, in my opinion

Retrieved from "<https://community.bistudio.com/wiki?title=setCaptive&oldid=338620>"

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
* [Command Group: Sides](offline_stub "Category:Command Group: Sides")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")