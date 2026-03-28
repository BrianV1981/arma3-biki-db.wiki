From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.75") [1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Activates given object animation. Animation is defined in CfgModels [animations](Model_Config#Animations "Model Config") class. Class names listed in CfgVehicles [AnimationSources](Model_Config#AnimationSources "Model Config") bound to "Proxy" controller can also be animated with animate command (see [Arma 3: createVehicle/vehicles](Arma_3__createVehicle_vehicles "Arma 3: createVehicle/vehicles")).

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    * It is recommended that [animateSource](animateSource "animateSource") command is used instead of animate whenever is possible, as it is more efficient and optimised for multiplayer
    * Since Arma 3 v1.58 animation names can be obtained with [animationNames](animationNames "animationNames")

    ⚠

    Mixing [animateSource](animateSource "animateSource") command with animate command to animate the same part may produce some undefined behaviour.

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")

### Syntax

Syntax:
:   object animate [animationName, phase, speed]

Parameters:
:   object: [Object](Object "Object")
:   animationName: [String](String "String") - name of the animation. This is the class-name of the animation defined in the config
:   phase: [Number](Number "Number") - range 0 (start point of the animation) to 1 (end point of the animation). The speed, in which the animation is processed, is defined in the addon's config.cpp and cannot be changed during running missions
:   speed: [Boolean](Boolean "Boolean") or (since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")) [Number](Number "Number") - (Optional, default [false](false "false")) when [true](true "true") animation is instant; [Number](Number "Number") > 0 is treated as config speed value multiplier

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _building animate ["maindoor", 1];

Example 2:
:   _building animate ["Door_1_rot", 1, <true>];

Example 3:
:   Create Offroad and add flashing police light bar:

    offroad [=](a___b) "C_Offroad_01_F" <createVehicle> (<player> <getRelPos> [5, 0]);
    offroad animate ["HidePolice", 0];
    offroad animate ["BeaconsStart", 1];

### Additional Information

See also:
:   [animationPhase](animationPhase "animationPhase") [setFaceAnimation](setFaceAnimation "setFaceAnimation") [animateSource](animateSource "animateSource") [animationSourcePhase](animationSourcePhase "animationSourcePhase") [animateDoor](animateDoor "animateDoor") [doorPhase](doorPhase "doorPhase") [animationNames](animationNames "animationNames")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=animate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Mikero](offline_stub "User:Mikero") - [c](offline_stub "Special:Contributions/Mikero")
:   Posted on Aug 23, 2007 - 22:50 (UTC)
:   Animations can be used on existing game models such as houses that have doors eg. The general syntax is

    house animate ["dvere1", 1]

    to 'open' the door and

    house animate ["dvere1", 0]

    to 'close' it. Whether used on Oem addons, or official ones, an internal working knowledge (via config.cpp) of the model's animated name(s) is required.  
      
    'open' and 'close' are visual perceptions of the state of the model, and are a design decision of the p3d. Open does not, necessarily mean, 1, and close does not mean 0.  
    '0' and '1' are better seen as FULLY_OFF and FULLY_ON  
    If a door is initially closed in the model, FULLY_ON, will open it. If it is initialy OPEN visually, in the model, FULLY_ON will close it.  
      
    initphase = 1; (in config cpp) does not alter open and close meanings, all it does is set the model to the 'on' (rather than 'off') state to begin with. Whether on means open or close visually is a p3d design decision.

[Tyger](offline_stub "User:Tyger") - [c](offline_stub "Special:Contributions/Tyger")
:   Posted on Dec 06, 2008 - 08:23 (UTC)
:   Also, to animate the object called "Bar Gate" in ArmA, use the following:

    myGate animate ["Bargate",1]

    to close it, and

    myGate animate ["Bargate", 0]

    to open it.

[RageBone](offline_stub "User:RageBone (page does not exist)") - [c](offline_stub "Special:Contributions/RageBone")
:   Posted on Feb 16, 2016 - 21:33 (UTC)
:   "Bargate" was exchanged with "Door_1_rot" at one point:

    <object> animate ["Bargate", 0]; // doesn't work

    <object> animate ["Door_1_rot", 0]; // works

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Mar 14, 2016 - 00:34 (UTC)
:   To animate bargate use [animateSource](animateSource "animateSource"):

    bargate <animateSource> ["Door_1_source", 1];

[SteveStevenson](offline_stub "User:SteveStevenson (page does not exist)") - [c](offline_stub "Special:Contributions/SteveStevenson")
:   Posted on Nov 25, 2017 - 20:55 (UTC)
:   For pop-up targets, you can keep the target down (until you tell it to pop up) with:

    target1 animate ["terc", 1];

    When you're ready for the target to pop up, you can use:

    target1 animate ["terc", 0];

    With this setting, the target will return to its usual behavior of going down when hit and automatically popping back up again. To make the target stay down after being hit, add the following line:

    target1 <addEventHandler> ["HitPart", { target1 animate ["terc", 1]; }];

Retrieved from "<https://community.bistudio.com/wiki?title=animate&oldid=349061>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")