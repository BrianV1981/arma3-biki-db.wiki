From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Orders one or multiple units to get out from the vehicle (silently). Same as [commandGetOut](commandGetOut "commandGetOut") with latter being shown via radio chat.
      
      
    Notes:

    * Works for both AI and player entities
    * AI unit gets back in - unless is under player command or combined with other sqf commands ([orderGetIn](orderGetIn "orderGetIn") false, [allowGetIn](allowGetIn "allowGetIn") false or [leaveVehicle](leaveVehicle "leaveVehicle"))
    * Ignores vehicle's lock state - unlike [action "Eject"](Arma_3_Actions#Eject "Arma 3 Actions") and [moveOut](moveOut "moveOut")
    * AI waits for execution until vehicle has stopped/is no longer flying (unclear if any timeout exists for order to be discarded) - unlike [action "Eject"](Arma_3_Actions#Eject "Arma 3 Actions") and [moveOut](moveOut "moveOut")
    * Plays the vehicle's position's get out animation (same as [action "Eject"](Arma_3_Actions#Eject "Arma 3 Actions")) - unlike [moveOut](moveOut "moveOut")
    * When execute for multiple units, it waits till the action is completed, before the next to take his turn (same as [action "Eject"](Arma_3_Actions#Eject "Arma 3 Actions")) - unlike [moveOut](moveOut "moveOut")
    * AI gets back into formation afterwards
    * Works only on alive units - unlike [action "Eject"](Arma_3_Actions#Eject "Arma 3 Actions") (one after another) or [moveOut](moveOut "moveOut") (instantly)
    * Does not work on [unconscious](setUnconscious "setUnconscious") - unless the AI is under player command. Unlike [moveOut](moveOut "moveOut") or [action "Eject"](Arma_3_Actions#Eject "Arma 3 Actions") (but one after another))

Multiplayer:
:   This command is only effective when used on local units. When used on a remote unit, this command will create radio dialogue on the machine the unit is local to, but the unit will not leave the vehicle.

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")

### Syntax

Syntax:
:   doGetOut units

Parameters:
:   units: [Object](Object "Object") or [Array](Array "Array") of [Objects](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   doGetOut _unitOne;

Example 2:
:   doGetOut [_unitOne,_unitTwo];

### Additional Information

See also:
:   [commandGetOut](commandGetOut "commandGetOut") [moveOut](moveOut "moveOut") [leaveVehicle](leaveVehicle "leaveVehicle")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=doGetOut&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=doGetOut&oldid=310022>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")