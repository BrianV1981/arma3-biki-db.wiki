From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets how much ammunition (compared to a full state defined by the vehicle type) the vehicle has. Note that the ammo will be added only to [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") turrets. To check locality of turret use [turretLocal](turretLocal "turretLocal").

Groups:
:   [Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   vehicleName setVehicleAmmo value

Parameters:
:   vehicleName: [Object](Object "Object")
:   value: [Number](Number "Number") in range 0..1 - 0: empty, 1: full

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> setVehicleAmmo 0;

Example 2:
:   _vehicle setVehicleAmmo 1;

### Additional Information

See also:
:   [setVehicleAmmoDef](setVehicleAmmoDef "setVehicleAmmoDef") [ammo](ammo "ammo") [setAmmo](setAmmo "setAmmo") [setAmmoCargo](setAmmoCargo "setAmmoCargo") [turretLocal](turretLocal "turretLocal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setVehicleAmmo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ceeeb](offline_stub "User:Ceeeb")
:   This command does not add magazines to vehicle weapons that normally start with more than one magazine. It can however, remove these magazines.




[Bon_Inf*](offline_stub "User:Bon Inf*")
:   A2:OA v1.59 - Magazines of vehicle turrets are also refilled by this command.




[.kju](offline_stub "User:.kju")
:   * If you 'unit/vehicle setVehicleAmmo 0;' an unit/vehicle first, you cannot refill it with 'unit/vehicle setVehicleAmmo 1;'.
    * You need to execute where the unit is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting").
    * You need to execute on the [effectiveCommander](effectiveCommander "effectiveCommander") of a vehicle.




[Galzohar](offline_stub "User:Galzohar")
:   * In Arma 3, using this command seems correctly rearm the vehicle and its turrets in all situations (tested with beta 0.72).




[Killzone_Kid](offline_stub "User:Killzone Kid")
:   * In Arma 3, when using this on a player, this command can only reduce the number of magazine in relation to the current ammo quantity of the unit. For example if player has 8 magazines, [player](player "player") setVehicleAmmo 0.5; will leave unit with 4 mags. Executing [player](player "player") setVehicleAmmo 0.5; again will leave unit with 2 mags. [player](player "player") setVehicleAmmo 0.5; again -> 1 mag. [player](player "player") setVehicleAmmo 0; will remove all mags. If player had 10 mags with 30 bullets in each, [player](player "player") setVehicleAmmo 0.01; will leave player with loaded mag with 3 bullets in it (300 x 0.01 = 3)
:   Posted on 2014-12-20 - 21:55 (UTC)

[Actium](offline_stub "User:Actium")
:   This command does not operate *compared to a full state defined by the vehicle type*, but rather relative to a vehicle's current magazine loadout. To get the former behaviour use [setVehicleAmmoDef](setVehicleAmmoDef "setVehicleAmmoDef"), which utilizes the vehicles default magazine loadout (i.e. its CfgVehicles magazines[] values).

Retrieved from "<https://community.bistudio.com/wiki?title=setVehicleAmmo&oldid=376973>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")