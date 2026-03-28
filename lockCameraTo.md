From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Lock/Unlock stabilized camera to target. Works only on turrets which have optic mode selected with [direction stabilization enabled](directionStabilizationEnabled "directionStabilizationEnabled").

    ⓘ

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") the command also works with non-stabilized turrets (such as main turret of a tank). See [syntax 2](#Alternative_Syntax).

    ⓘ

    The command is local to the **turret** gunner, not the vehicle.

Groups:
:   [Camera Control](offline_stub "Category:Command Group: Camera Control")

### Syntax

Syntax:
:   vehicle lockCameraTo [target, turretPath]

Parameters:
:   vehicle: [Object](Object "Object") - UAV
:   target: [Object](Object "Object") or [PositionASL](Position#PositionASL "Position") - use [objNull](objNull "objNull") to unlock
:   turretPath: [Turret Path](Turret_Path "Turret Path") - path to the turret with required camera

Return Value:
:   [Nothing](Nothing "Nothing")

    ⚠

    * This syntax only works with stabilized turrets.
    * When using this syntax, if target is out of possible view, the turret will move to its limit and get stuck there, with blocked input.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

### Alternative Syntax

Syntax:
:   vehicle lockCameraTo [target, turretPath, temporary]

Parameters:
:   vehicle: [Object](Object "Object") - UAV
:   target: [Object](Object "Object") or [PositionASL](Position#PositionASL "Position") - use [objNull](objNull "objNull") to unlock
:   turretPath: [Turret Path](Turret_Path "Turret Path") - path to the turret with required camera
:   temporary: [Boolean](Boolean "Boolean") - if set to [true](true "true"), the engine will automatically remove the lock-on once the turret reaches its target.
    If the target is out of turret's reach, once the turret reaches its  [limits](getTurretLimits "getTurretLimits") the lock-on will be released.

Return Value:
:   [Nothing](Nothing "Nothing")

    ⓘ

    This syntax also works with non-stabilized turrets, unlike [Syntax 1](#Syntax_1).

### Examples

Example 1:
:   uav lockCameraTo [<cursorObject>, [0,0]];

Example 2:
:   uav lockCameraTo [<objNull>, [0,0]]; // unlocks the turret

Example 3:
:   <vehicle> <player> lockCameraTo [enemyTarget, <vehicle> <player> <unitTurret> <player>, <false>];

### Additional Information

See also:
:   [lockedCameraTo](lockedCameraTo "lockedCameraTo") [camTarget](camTarget "camTarget") [camSetTarget](camSetTarget "camSetTarget") [camPrepareTarget](camPrepareTarget "camPrepareTarget") [directionStabilizationEnabled](directionStabilizationEnabled "directionStabilizationEnabled") [enableDirectionStabilization](enableDirectionStabilization "enableDirectionStabilization")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=lockCameraTo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Commy2](offline_stub "User:Commy2") - [c](offline_stub "Special:Contributions/Commy2")
:   Posted on Apr 10, 2015 - 06:54 (UTC)
:   The vehicle has to have a stabilized optic for this command to work with ASL position.

Retrieved from "<https://community.bistudio.com/wiki?title=lockCameraTo&oldid=377889>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Camera Control](offline_stub "Category:Command Group: Camera Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")