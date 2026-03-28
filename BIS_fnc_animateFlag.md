From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Smoothly animates given flag from current position on the flag pole to the given position. When flag animation is done, the [scripted event handler](Arma_3__Scripted_Event_Handlers "Arma 3: Scripted Event Handlers") ["FlagAnimationDone"](Arma_3__Scripted_Event_Handlers#BIS_fnc_animateFlag "Arma 3: Scripted Event Handlers") is called.

Execution:
:   [call](call "call")

Multiplayer:
:   The effect is global, MP compatible and its effect is persistent.

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [flag, phase, instant] call BIS_fnc_animateFlag

Parameters:
:   flag: [Object](Object "Object") - [flag](flag "flag") object of the type "FlagCarrier"
:   phase: [Number](Number "Number") - desired animation phase 0..1 (0 - bottom of the flag pole, 1 - top of the flag pole)
:   instant (Optional, default [false](false "false")):

    * [Boolean](Boolean "Boolean") - when [true](true "true"), animation is instant ("FlagAnimationDone" EH is not called in this case)
    * [Number](Number "Number") - animation duration multiplier

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [flag1, 0] <call> BIS_fnc_animateFlag;

Example 2:
:   // Adding the "FlagAnimationDone" EH
    <private> _eh [=](a___b) [[<](a_less_b)yourflag[>](a_greater_b), "FlagAnimationDone", { /* your code */ }] <call> <BIS_fnc_addScriptedEventHandler>;

### Additional Information

See also:
:   [flag](flag "flag") [flagOwner](flagOwner "flagOwner") [setFlagOwner](setFlagOwner "setFlagOwner") [setFlagSide](setFlagSide "setFlagSide") [setFlagTexture](setFlagTexture "setFlagTexture") [flagSide](flagSide "flagSide") [flagTexture](flagTexture "flagTexture") [setFlagAnimationPhase](setFlagAnimationPhase "setFlagAnimationPhase") [flagAnimationPhase](flagAnimationPhase "flagAnimationPhase") [Arma 3: Flag Textures](Arma_3__Flag_Textures "Arma 3: Flag Textures")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_animateFlag&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Dec 12, 2016 - 20:02 (UTC)
:   Flag Demo (<https://www.youtube.com/watch?v=sJtQfRML0cc>)

    fnc_addFlagAction [=](a___b)
    {
    [_this](Magic_Variables#this) <addAction>
    [
    "Pull The Cord",
    {
    <player> <playAction> "PutDown";
    <sleep> 0.5;
    [[_this](Magic_Variables#this) <select> 0, <flagAnimationPhase> ([_this](Magic_Variables#this) <select> 0) [+](_) 0.2, 0.2] <call> BIS_fnc_animateFlag;
    [_this](Magic_Variables#this) <select> 0 <removeAction> ([_this](Magic_Variables#this) <select> 2);
    },
    "",
    10,
    <true>,
    <true>,
    "",
    "_this distance2D _target < 2"
    ];
    };
    <private> _flag [=](a___b) <createVehicle> ["Flag_BI_F", <player> <getRelPos> [10, 0], [], 0, "CAN_COLLIDE"];
    [_flag, 0, <true>] <call> BIS_fnc_animateFlag;
    _flag <call> fnc_addFlagAction;
    [
    _flag,
    "FlagAnimationDone",
    {
    <if> ([_this](Magic_Variables#this) <select> 1 [>](a_greater_b) 0.9) <exitWith>
    {
    [[_this](Magic_Variables#this) <select> 0, "FlagAnimationDone"] <call> <BIS_fnc_removeAllScriptedEventHandlers>;
    <removeAllActions> ([_this](Magic_Variables#this) <select> 0);
    };
    [_this](Magic_Variables#this) <select> 0 <call> fnc_addFlagAction;
    }
    ]
    <call> <BIS_fnc_addScriptedEventHandler>;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_animateFlag&oldid=364735>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")