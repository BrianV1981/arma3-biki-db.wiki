From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns current vision mode of unit's weapon. Vision mode could be one of:

    * 0 - normal vision
    * 1 - night vision
    * 2 - thermal vision

    Alternative syntaxes additionally return FLIR index (see [setCamUseTI](setCamUseTI "setCamUseTI")) of the thermal vision mode (See also  ["VisionModeChanged"](Arma_3__Event_Handlers#VisionModeChanged "Arma 3: Event Handlers") entity event handler)

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax 1

Syntax:
:   currentVisionMode entity

Parameters:
:   entity: [Object](Object "Object") - unit or vehicle. Unit query returns current vision mode of the unit. Vehicle query returns driver seat vision mode

Return Value:
:   [Number](Number "Number") - vision mode

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

### Syntax 2

Syntax:
:   currentVisionMode [entity]

Parameters:
:   entity: [Object](Object "Object") - unit or vehicle. Unit query returns current vision mode of the unit. Vehicle query returns driver seat vision mode

Return Value:
:   [Array](Array "Array") with [vision mode, FLIR index]

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

### Syntax 3

Syntax:
:   vehicle currentVisionMode turretPath

Parameters:
:   vehicle: [Object](Object "Object") - vehicle with vision modes
:   turretPath: [Turret Path](Turret_Path "Turret Path") - path to vehicle's turret. Use [-1] for driver turret, [] for default primary gunner turret

Return Value:
:   [Array](Array "Array") with [vision mode, FLIR index]

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

### Syntax 4

Syntax:
:   unit currentVisionMode weapon

Parameters:
:   unit: [Object](Object "Object") - soldier
:   weapon: [String](String "String") - unit's weapon. Use "" for current weapon

Return Value:
:   [Array](Array "Array") with [vision mode, FLIR index]

### Examples

Example 1:
:   _visionMode [=](a___b) currentVisionMode <gunner> _tank;

Example 2:
:   <if> (currentVisionMode <player> [==](a____b) 1) <then>
    {
    <hint> "nightvision active";
    };

Example 3:
:   <private> _detailedVisionMode [=](a___b) currentVisionMode [<gunner> _tank];
    _detailedVisionMode <params> ["_mode", "_flirIndex"];

Example 4:
:   <private> _detailedGunnerVisionMode [=](a___b) _tank currentVisionMode [0];

Example 5:
:   <private> _detailedWeaponVisionMode [=](a___b) <player> currentVisionMode "";

### Additional Information

See also:
:   [disableNVGEquipment](disableNVGEquipment "disableNVGEquipment") [disableTIEquipment](disableTIEquipment "disableTIEquipment") [camUseNVG](camUseNVG "camUseNVG") [setCamUseTI](setCamUseTI "setCamUseTI") [currentMagazine](currentMagazine "currentMagazine") [currentWeapon](currentWeapon "currentWeapon") [currentMuzzle](currentMuzzle "currentMuzzle") [currentWeaponMode](currentWeaponMode "currentWeaponMode") [currentZeroing](currentZeroing "currentZeroing") [magazinesTurret](magazinesTurret "magazinesTurret") [weaponsTurret](weaponsTurret "weaponsTurret")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=currentVisionMode&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Apr 29, 2016 - 21:31 (UTC)
:   🕖

    This information is **obsolete** as of Arma 3 v2.08.

    The return value is somewhat erratic for UAVs. For example, if you are connected to a UAV, with the turret set to thermal vision and PIP feed enabled, "currentVisionMode gunner _uav" returns 2 when controlling the turret, but returns 0 after releasing control, even thought the PIP feed is still in thermal mode. WIth nightvision, it will return 1 whether or not you are controlling the turret, but if you switch from 1st to 3rd person before releasing control, then it returns 0 afterwards...

Retrieved from "<https://community.bistudio.com/wiki?title=currentVisionMode&oldid=377605>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")