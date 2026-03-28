From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Process an animation of the object. If [animate](animate "animate") uses class name from [CfgModels](CfgModels "CfgModels") *Animations*, animateSource uses name defined by the *source* property. AnimationSources can animate multiple [animate](animate "animate") Animations. AnimationSource is defined in [CfgVehicles](offline_stub "Category:CfgVehicles")' [AnimationSources](Model_Config#AnimationSources "Model Config") (see [Arma 3: createVehicle/vehicles](Arma_3__createVehicle_vehicles "Arma 3: createVehicle/vehicles")).

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    It is recommended that animateSource command is used instead of [animate](animate "animate") whenever is possible, as it is more efficient and optimized for MP

    ⚠

    Mixing animateSource command with [animate](animate "animate") command to animate the same part may produce some undefined behaviour.

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")

### Syntax

Syntax:
:   object animateSource [source, phase, speed]

Parameters:
:   object: [Object](Object "Object")
:   source: [String](String "String") - common source
:   phase: [Number](Number "Number") - wanted animation phase
:   speed: [Boolean](Boolean "Boolean") or [Number](Number "Number") - (Optional, default [false](false "false"))

    * [Boolean](Boolean "Boolean") - when set to [true](true "true"), animation is instant
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") [Number](Number "Number") > 0 is treated as config speed value multiplier. Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") values <= 0 will instantly reset animation to initPhase.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   house animateSource ["Door_1_source", 1, <true>];

Example 2:
:   Create UGV and manipulate its turret (Not possible to do with [animate](animate "animate") command. See [Arma 3: createVehicle/vehicles](Arma_3__createVehicle_vehicles "Arma 3: createVehicle/vehicles") for reference)

    ugv [=](a___b) "B_UGV_01_F" <createVehicle> (<player> <getRelPos> [5, 0]);
    ugv <addAction> ["Show Turret",
    {
    ugv animateSource ["Turret", 0];
    ugv animateSource ["MainTurret", <rad> 0, <true>];
    ugv animateSource ["MainGun", <rad> 0, <true>];
    }];
    ugv <addAction> ["Hide Turret", { ugv animateSource ["Turret", 1] }];
    ugv <addAction> ["Turret Left", { ugv animateSource ["MainTurret", <rad> 90] }];
    ugv <addAction> ["Turret Right", { ugv animateSource ["MainTurret", <-><rad> 90] }];
    ugv <addAction> ["Turret Up", { ugv animateSource ["MainGun", <rad> 30] }];
    ugv <addAction> ["Turret Down", { ugv animateSource ["MainGun", <-><rad> 20] }];

Example 3:
:   barGate animateSource ["Door_1_sound_source", 1]; // Open
    barGate animateSource ["Door_1_sound_source", 0]; // Close

Example 4:
:   Open/close Bar Gate automatically:

    // Bar Gate init
    <if> (<isServer>) <then>
    {
    <private> _gateTrigger [=](a___b) <createTrigger> ["EmptyDetector", <getPosWorld> [this](Magic_Variables#this_2), <false>];
    _gateTrigger <setVariable> ["BarGateObj", [this](Magic_Variables#this_2)];
    _gateTrigger <setTriggerActivation> ["ANYPLAYER", "PRESENT", <true>];
    _gateTrigger <setTriggerArea> [5, 25, <getDir> [this](Magic_Variables#this_2), <true>];
    _gateTrigger <setTriggerStatements>
    [
    "this",
    "thisTrigger getVariable 'BarGateObj' animateSource ['Door_1_sound_source', 1]",
    "thisTrigger getVariable 'BarGateObj' animateSource ['Door_1_sound_source', 0]"
    ];
    };

### Additional Information

See also:
:   [animationSourcePhase](animationSourcePhase "animationSourcePhase") [setFaceAnimation](setFaceAnimation "setFaceAnimation") [animate](animate "animate") [animationPhase](animationPhase "animationPhase") [animateDoor](animateDoor "animateDoor") [doorPhase](doorPhase "doorPhase") [animationNames](animationNames "animationNames")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=animateSource&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=animateSource&oldid=353025>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")