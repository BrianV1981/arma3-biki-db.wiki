From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Switches on remote control of the unit. The command was [GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") prior to [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")). For more info see [Remote Control Tutorial](Remote_Control_Tutorial "Remote Control Tutorial").
    If the drone is remote it will get transferred to the player's PC.

    ⓘ

    See also [remoteControlled](remoteControlled "remoteControlled"), [isRemoteControlling](isRemoteControlling "isRemoteControlling"), and [Example 4](#Example_4) for a getter workaround for earlier game versions.

    ⚠

    Always use [switchCamera](switchCamera "switchCamera") first (when needed) before using remoteControl as doing it after may lead to unpredictable results.

Groups:
:   [Remote Control](offline_stub "Category:Command Group: Remote Control")

### Syntax

Syntax:
:   who remoteControl whom

Parameters:
:   who: [Object](Object "Object") - controlling unit
:   whom: [Object](Object "Object") - controlled unit

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Set player remote control of driver:

    <driver> UAV <switchCamera> "Internal"; // switchCamera required
    <player> remoteControl <driver> UAV;
    // sometimes switchCamera is not needed
    <player> remoteControl <driver> UAV;

Example 2:
:   Return control to player:

    ⚠

    This method will not work if unit is dead, use the method in Example 3 instead

    <objNull> remoteControl <driver> UAV;

Example 3:
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") Return control to player:

    <player> remoteControl <objNull>;

Example 4:
:   A dirty hack to return controlling unit because of the absence of dedicated getter:

    SQF_fnc_remoteControlledBy [=](a___b)
    {
    <params> ["_obj"];
    <if> ([!](__a)<isNull> <objectParent> _obj) <exitWith> { <UAVControl> _obj <select> 0 };
    <private> _res [=](a___b) [<objNull>];
    <isNil>
    {
    <private> _pos [=](a___b) <getPosWorld> _obj;
    <private> _dirUp [=](a___b) [<vectorDirVisual> _obj, <vectorUpVisual> _obj];
    <private> _anim [=](a___b) <animationState> _obj;
    <private> _dummy [=](a___b) "PaperCar" <createVehicleLocal> [0,0,0];
    _obj <moveInAny> _dummy;
    _res [=](a___b) uavControl _dummy;
    _obj <setPosWorld> _pos;
    _obj <setVectorDirAndUp> _dirUp;
    _obj <switchMove> _anim;
    <deleteVehicle> _dummy;
    };
    _res <select> 0
    };

    Usage (could be scheduled or unscheduled):

    0 <spawn>
    {
    <player> remoteControl bob;
    <systemChat> <str> (bob <call> SQF_fnc_remoteControlledBy); // B Alpha 1-1:1 (KK)
    <objNull> remoteControl bob;
    <systemChat> <str> (bob <call> SQF_fnc_remoteControlledBy); // <NULL-object>
    };

### Additional Information

See also:
:   [switchCamera](switchCamera "switchCamera") [selectPlayer](selectPlayer "selectPlayer") [UAVControl](UAVControl "UAVControl") [remoteControlled](remoteControlled "remoteControlled") [isRemoteControlling](isRemoteControlling "isRemoteControlling") [cameraOn](cameraOn "cameraOn") [focusOn](focusOn "focusOn")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=remoteControl&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[TeRp](offline_stub "User:TeRp") - [c](offline_stub "Special:Contributions/TeRp")
:   Posted on Jun 04, 2009 - 18:55 (UTC)
:   You must use [switchCamera](switchCamera "switchCamera") in order to remote control a unit.  
    You can only remoteControl characters, e.g. if yo want to remote control a car, you have to add a driver and use

    <player> remoteControl <driver> someVehicle

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jan 25, 2010 - 14:35 (UTC)
:   [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.05") [1.05](offline_stub "Category:Introduced with Arma 2 version 1.05")

    **Arma 2 v1.05**:

    * You can remoteControl multiple units at the same time.
    * It is not needed to [switchCamera](switchCamera "switchCamera") to the unit to be able to control it - it is needed to be able to fire with.
    * The switchCamera is fixed : the player can't change internal/external/optics view.
    * Do not think about it like a [selectPlayer](selectPlayer "selectPlayer"): it is used to give the control to **the vehicle role the unit is in**.
    * [switchCamera](switchCamera "switchCamera") to the **vehicle** the unit is in; the camera will go depending the role you are remoteControlling.
    * The AI driver won't follow your vehicle move orders.
    * If the player dies, the death screen will appear, not automatically turning back to the player.
    * If you want to stop the remote control, use objNull as remote controller.
    * Example:

    <player> remoteControl <driver> jeep1; // will remoteControl it, you still will have full control of the player
    jeep1 <switchCamera> "internal"; // fix the camera to the vehicle and not to driver jeep1!
    <waitUntil> { [!](__a)(<alive> jeep1) [||](a_or_b) [!](__a)(<alive> <player>) };
    <objNull> remoteControl <driver> jeep1; // removes the remoteControlling
    <player> <switchCamera> "internal"; // returns to the player

[thedawnofallwars](offline_stub "User:Thedawnofallwars") - [c](offline_stub "Special:Contributions/thedawnofallwars")
:   Posted on Sep 17, 2020 - 03:01 (UTC)
:   Far and away the easiest way to check the unit remote controlling an AI through Zeus' Remote Control module is using [BIS_fnc_moduleRemoteControl_owner](offline_stub "BIS fnc moduleRemoteControl owner (page does not exist)")
    This will return the unit in question which you can then run name on to find the controller's name.

    <private> _name [=](a___b) "-";
    _who [=](a___b) _unit <getVariable> ["BIS_fnc_moduleRemoteControl_owner", <objNull>];
    <if> ([!](__a)<isNull> _who) <then>
    {
    _name [=](a___b) <name> _who;
    };

Retrieved from "<https://community.bistudio.com/wiki?title=remoteControl&oldid=373364>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Remote Control](offline_stub "Category:Command Group: Remote Control")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")