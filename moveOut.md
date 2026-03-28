From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Moves the soldier out of the vehicle.
      
      
    Notes:

    * Works for both AI and player entities
    * AI unit gets back in - unless is under player command or combined with other sqf commands ([orderGetIn](orderGetIn "orderGetIn") false, [allowGetIn](allowGetIn "allowGetIn") false or [leaveVehicle](leaveVehicle "leaveVehicle"))
    * Respects the vehicle's lock state (same as [action "Eject"](Arma_3__Actions#Eject "Arma 3: Actions")) - unlike [doGetOut](doGetOut "doGetOut"), [commandGetOut](commandGetOut "commandGetOut"). It will work for [player](player "player") entities regardless though
    * Still executes when the vehicle is moving/flying (same as [action "Eject"](Arma_3__Actions#Eject "Arma 3: Actions")) - unlike [doGetOut](doGetOut "doGetOut"), [commandGetOut](commandGetOut "commandGetOut")
    * Without vehicle's position's get out animation - unlike [action eject](Arma_3__Actions#Eject "Arma 3: Actions"), [doGetOut](doGetOut "doGetOut"), [commandGetOut](commandGetOut "commandGetOut")
    * Immediately - unlike [action eject](Arma_3__Actions#Eject "Arma 3: Actions"), [doGetOut](doGetOut "doGetOut"), [commandGetOut](commandGetOut "commandGetOut")
    * Works also on dead units (same as [action "Eject"](Arma_3__Actions#Eject "Arma 3: Actions") (but one after another)) - unlike [doGetOut](doGetOut "doGetOut"), [commandGetOut](commandGetOut "commandGetOut")
    * Does not work for UAV crew
    * Does not work for [remoteControlled](remoteControl "remoteControl") units
    * Works on [unconscious](setUnconscious "setUnconscious") (same as [action "Eject"](Arma_3__Actions#Eject "Arma 3: Actions") (but one after another)) - unlike [doGetOut](doGetOut "doGetOut"), [commandGetOut](commandGetOut "commandGetOut") (unless AI under player command)

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")

### Syntax

Syntax:
:   moveOut soldier

Parameters:
:   soldier: [Object](Object "Object") - unit (only a living unit before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06"))

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### Alternative Syntax

Syntax:
:   soldier moveOut vehicle

Parameters:
:   soldier: [Object](Object "Object") - unit
:   vehicle: [Object](Object "Object") - vehicle could be [objNull](objNull "objNull"), in this case the command is identical to the main syntax.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   { <if> (<lifeState> [_x](Magic_Variables#x) [==](a____b) "UNCONSCIOUS") <then> { moveOut [_x](Magic_Variables#x) } } <forEach> <crew> <cursorTarget>;

Example 2:
:   Move out player just before he dies:

    <player> <addEventHandler> [
    "HandleDamage",
    <format> [
    'if (switch (_this select 1) do {
    case "": { _this select 2 >= 1 };
    case "head": {_this select 2 >= %1};
    case "body": {_this select 2 >= %2};
    default {false};
    }) then {moveOut player}',
    <getNumber> (<configFile> [>>](config_greater_greater_name) "CfgFirstAid" [>>](config_greater_greater_name) "CriticalHeadHit"),
    <getNumber> (<configFile> [>>](config_greater_greater_name) "CfgFirstAid" [>>](config_greater_greater_name) "CriticalBodyHit")
    ]
    ];

### Additional Information

See also:
:   ["Eject" action](Arma_3__Actions#Eject "Arma 3: Actions") [doGetOut](doGetOut "doGetOut") [commandGetOut](commandGetOut "commandGetOut") [leaveVehicle](leaveVehicle "leaveVehicle") [moveInDriver](moveInDriver "moveInDriver") [moveInGunner](moveInGunner "moveInGunner") [moveInCommander](moveInCommander "moveInCommander") [moveInTurret](moveInTurret "moveInTurret") [moveInCargo](moveInCargo "moveInCargo") [isTurnedOut](isTurnedOut "isTurnedOut")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=moveOut&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Aug 07, 2020 - 08:53 (UTC)
:   This seems no longer true in Arma 3:  
    *Does not work on dead [crew](crew "crew") - Use [setPos](setPos "setPos") family of commands to move dead units out soon after they became dead. After awhile dead unit's group becomes [grpNull](grpNull "grpNull") and it cannot be moved out at all.*

Retrieved from "<https://community.bistudio.com/wiki?title=moveOut&oldid=349641>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")