From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Limits or sets **[local](local "local") [player](player "player")-controlled** vehicle's speed through cruise control.

    ⓘ

    * this command only works on CarX, TankX, ShipX simulation vehicles
    * this command is implemented using a PID controller overwriting the vehicle's thrust/brakes input

    | Speed Limiter | Cruise Control |
    | --- | --- |
    | * the vehicle does not accelerate by itself * manually accelerating is required to move forward * accelerating beyond set speed limit is restricted by the PID controller * applying brakes does not disable Speed Limiter * behaviour:   + if the speed is over 120% the set limit, the vehicle will apply 100% of braking and limit acceleration to 0%   + if the speed is below 80% the set limit, the acceleration and braking are untouched   + between 80 and 120%, the PID controller limits the acceleration and applies brakes if required | * the vehicle accelerates by itself * manually accelerating is possible * accelerating above set speed limit is possible * applying brakes disables Cruise Control * behaviour:   + if the speed is over 120% the set limit, the vehicle will apply 100% of braking   + if the speed is below 80% the set limit, the vehicle will apply 100% of acceleration   + between 80 and 120%, the PID controller manages the speed |

    ⚠

    This command should only be called to *change* values and **not** be called every frame, as it resets the PID controller.

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")[Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   vehicle setCruiseControl [speed, autoThrust]

Parameters:
:   vehicle: [Object](Object "Object") - the vehicle to limit; [local](local "local") [player](player "player")'s vehicle (<vehicle> <player>)
:   speed: [Number](Number "Number") - desired/top speed in km/h. 0 to disable any setting. Only positives values are valid, negative values will make the vehicle unable to move forward
:   autoThrust: [Boolean](Boolean "Boolean")

    * [true](true "true") - Cruise Control: the vehicle will maintain this speed until brakes is applied or driver dies or leaves the vehicle
    * [false](false "false") - Speed Limiter: the vehicle will not accelerate above set speed

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <vehicle> <player> setCruiseControl [50, <true>]; // sets cruise control to 50 km/h

Example 2:
:   <vehicle> <player> setCruiseControl [5, <false>]; // limits player's vehicle speed to 5 km/h

### Additional Information

See also:
:   [getCruiseControl](getCruiseControl "getCruiseControl") [limitSpeed](limitSpeed "limitSpeed") [forceSpeed](forceSpeed "forceSpeed") [setAirplaneThrottle](setAirplaneThrottle "setAirplaneThrottle")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setCruiseControl&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setCruiseControl&oldid=377946>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")