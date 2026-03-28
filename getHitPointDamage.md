From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Return current level of damage in range 0..1 for a specific Hit Point (specified by its config class).
    If you need to get damage of a selection instead of hit point, use [getHit](getHit "getHit").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   vehicle getHitPointDamage hitPointName

Parameters:
:   vehicle : [Object](Object "Object") - vehicle to be queried
:   hitPointName: [String](String "String") - name of the Hit Point class

Return Value:
:   [Number](Number "Number") - before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94"), [Nothing](Nothing "Nothing") was returned when an invalid *selection* was provided (now returns 0)

### Examples

Example 1:
:   <vehicle> <player> getHitPointDamage "hitEngine";

### Additional Information

See also:
:   [setHitPointDamage](setHitPointDamage "setHitPointDamage") [getAllHitPointsDamage](getAllHitPointsDamage "getAllHitPointsDamage") [setHit](setHit "setHit") [getHit](getHit "getHit") [setDamage](setDamage "setDamage") [damage](damage "damage") [getHitIndex](getHitIndex "getHitIndex") [setHitIndex](setHitIndex "setHitIndex")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getHitPointDamage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Joris](offline_stub "User:Joris") - [c](offline_stub "Special:Contributions/Joris")
:   Posted on Nov 25, 2011 - 15:06 (UTC)
:   Common [ObjectRTD](Object "Object") [Take On Helicopters](offline_stub "Category:Take On Helicopters") Hit Points:

    * HitEngine (engine #1)
    * HitEngine2 (engine #2)
    * HitEngine3 (engine #3)
    * HitHRotor (main rotor)
    * HitVRotor (tail rotor)
    * HitBatteries (electrical systems)
    * HitLight (landing light)
    * HitHydraulics (entire hydraulics system)
    * HitTransmission (engine transmission)
    * HitGear (landing gear)
    * HitFuel (all fuel tanks)
    * HitHStabilizerL1 (first left horizontal stabilizer)
    * HitHStabilizerR1 (first right horizontal stabilizer)
    * HitVStabilizer1 (first vertical stabilizer)
    * HitTail (tail boom)
    * HitPitotTube (all pitot tubes)
    * HitStaticPort (all static ports)
    * HitStarter1 (starter for engine #1)
    * HitStarter2 (starter for engine #2)
    * HitStarter3 (starter for engine #3)
    * HitAvionics
    * HitHull
    * HitMissiles
    * HitRGlass
    * HitLGlass
    * HitGlass1
    * HitGlass2
    * HitGlass3
    * HitGlass4
    * HitGlass5
    * HitGlass6

[K.J.](offline_stub "User:K.J.") - [c](offline_stub "Special:Contributions/K.J.")
:   Posted on Mar 04, 2017 - 01:29 (UTC)
:   Note that vehicles with multiple turrets have multiple HitTurret and HitGun classes that can't be distinguished based on the Hitpoint class name. They can only be distinguished by their selection names.
    The selection names do not necessarily correspond to a common nomenclature, especially for mod vehicles. There can also be multiple empty Hitpoint Class names on a vehicle or infantry unit.
    They can be hitpoints for vehicle headlights or be the result of a bad config/model, as hitpoints that have an undefined named selection in their config class or are missing their named selection in the model will result in an empty HitPoint class name.

[X3KJ](offline_stub "User:X3KJ") - [c](offline_stub "Special:Contributions/X3KJ")
:   Posted on Oct 05, 2018 - 23:12 (UTC)
:   Note: Since Arma 3 Tanks DLC, Turrets of vanilla vehicles no longer have identical Hitpoint Classes for multiple Turrets.
    Mod vehicles may still have the old issue, but they produces error messages in RPT if they still do (and thus should be enough motivation to fix them).

Retrieved from "<https://community.bistudio.com/wiki?title=getHitPointDamage&oldid=377769>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Scripting Commands](offline_stub "Category:Take On Helicopters: New Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")