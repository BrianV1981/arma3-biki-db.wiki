From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Animates a door on a vehicle. Animation is defined in config file in [CfgVehicles](CfgVehicles "CfgVehicles") ->  [AnimationSources](Model_Config#AnimationSources "Model Config"). Wanted animation phase is set with phase param. This command works only on animation sources with "door" controller. Door_L in the example below can be animated with animateDoor but not CargoRamp_Open: heli animateDoor ["Door_L", 1];

    ⚠

    animateDoor phase param will be rounded: anything >0.5 will be rounded to 1 and <=0.5 will be rounded to 0. Therefore it is not possible to open a door half way with this command

      

    ```
    class AnimationSources
    {
    	class CargoRamp_Open
    	{
    		source = "user";
    		animPeriod = 5;
    		initPhase = 0;
    	};
    	class Door_L
    	{
    		source = "door";
    		animPeriod = 1.6;
    	};
    };
    ```

    To animate doors or other sources that have "user" controller, use [animate](animate "animate") command, or even better, [animateSource](animateSource "animateSource") (recommended). Sources with "hit" controller can be animated with [setHitPointDamage](setHitPointDamage "setHitPointDamage") command applied to the name contained in hitpoint property. For availability of animation sources and their controller types see: [Arma 3: createVehicle/vehicles](Arma_3__createVehicle_vehicles "Arma 3: createVehicle/vehicles")

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")

### Syntax

Syntax:
:   object animateDoor [doorname, phase, instant]

Parameters:
:   object: [Object](Object "Object")
:   doorname: [String](String "String")
:   phase: [Number](Number "Number")
:   instant: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) when [true](true "true") and phase is either 0 or 1, door will change phase instantaneously

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Taru animateDoor ["Door_1_source", 1];

Example 2:
:   Open left front door on Ifrit instantly:

    Ifrit animateDoor ["Door_LF", 1, <true>];

### Additional Information

See also:
:   [doorPhase](doorPhase "doorPhase") [setFaceAnimation](setFaceAnimation "setFaceAnimation") [animate](animate "animate") [animationPhase](animationPhase "animationPhase") [animateSource](animateSource "animateSource") [animationSourcePhase](animationSourcePhase "animationSourcePhase") [animationNames](animationNames "animationNames")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=animateDoor&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=animateDoor&oldid=347589>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")