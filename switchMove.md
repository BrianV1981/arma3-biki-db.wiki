From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Immediately applies given animation to the unit. For a smooth transition from the current animation (by connecting animations successively, e.g CurrentAnim -> Intermediate1 -> Intermediate2 -> TargetAnim), use [playMove](playMove "playMove") or [playMoveNow](playMoveNow "playMoveNow").

    ⓘ

    see [Category:Moves](offline_stub "Category:Moves") for respective games animations.

    This command first resets the unit's animation states (including aiming state, gesture state, etc.) then puts the unit in the first frame of the animation (therefore showing no transition).
    If an invalid animation is provided, the unit's animations will be reset but no new animation will be played (see [Example 3](#Example_3)).

    ⓘ

    It is a good practice to always use [playMoveNow](playMoveNow "playMoveNow") after switchMove to make sure the animation plays correctly when using the first syntax:

    _unit switchMove "myMove";
    _unit <playMoveNow> "myMove";

    The alternative syntax does this automatically.

Multiplayer:
:   This command has a global effect when executed locally to the unit and will synchronise properly for JIP.
    In this case the animation on the executing machine is immediate while on remote machines it will be transitional.
    In order for the animation to change immediately on every PC in multiplayer, use global remote execution (see [Example 2](#Example_2)).
    When the argument is remote, the animation change on the executing PC is only temporary.

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")

### Syntax

Syntax:
:   person switchMove moveName

Parameters:
:   person: [Object](Object "Object") - unit
:   moveName: [String](String "String") - animation state (see [animationState](animationState "animationState"))

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Alternative Syntax

Syntax:
:   person switchMove [moveName, time, blendFactor, resetAim]

Parameters:
:   person: [Object](Object "Object") - unit
:   moveName: [String](String "String") - entry from "CfgMovesMaleSdr" >> "states" or "CfgGesturesMale" >> "states"
:   time: [Number](Number "Number") - (Optional, default 0) normalized time, in range 0..1, where 0 = beginning of the animation, and 1 = end of the animation
:   blendFactor: [Number](Number "Number") - (Optional, default 1) how much to blend the current animation with the new animation, in range 0..1, where 0 = current animation, and 1 = new animation. When 1 is used, the switching is instant (not smooth), similar to the first syntax.
:   resetAim: [Boolean](Boolean "Boolean") - (Optional, default true) whether the aim/head direction should be reset after switching

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Prone:

    <player> switchMove "AmovPpneMstpSrasWrflDnon";

Example 2:
:   Sit player immediately and globally:

    [<player>, "AmovPsitMstpSlowWrflDnon"] <remoteExec> ["switchMove"];

Example 3:
:   Resets unit's animation:

    _unit switchMove "";

Example 4:
:   // Create a dummy agent that copies your moves
    ai1 [=](a___b) <createAgent> [<typeOf> <player>, <getPosATL> <player>, [], 0, "NONE"];
    ai1 <disableAI> "ALL";
    <onEachFrame>
    {
    ai1 <setAnimSpeedCoef> <getAnimSpeedCoef> <player>;
    ai1 <setVectorDir> <vectorDir> <player>;
    <private> _m [=](a___b) <animationState> <player>;
    <private> _g [=](a___b) <gestureState> <player>;
    <private> _i [=](a___b) <getUnitMovesInfo> <player>;
    <private> _a [=](a___b) <getUnitMovesInfo> ai1;
    <if> (<animationState> ai1 [!=](a____b) _m [||](a_or_b) <abs>(_i[#](a_hash_b)1 <-> _a[#](a_hash_b)1) [>](a_greater_b) 0.1) <then>
    {
    ai1 switchMove [_m, _i[#](a_hash_b)0, _i[#](a_hash_b)3, <false>];
    };
    <if> ((<gestureState> ai1 [!=](a____b) _g [||](a_or_b) <abs>(_i[#](a_hash_b)6 <-> _a[#](a_hash_b)6) [>](a_greater_b) 0.1) [&&](a____b) (_g [!=](a____b) "<none>" [&&](a____b) _g <find> "_player" [<](a_less_b) 0)) <then>
    {
    ai1 <switchGesture> [_g, _i[#](a_hash_b)5, _i[#](a_hash_b)8, <false>];
    };
    }

### Additional Information

See also:
:   [switchGesture](switchGesture "switchGesture") [playMove](playMove "playMove") [playMoveNow](playMoveNow "playMoveNow") [switchAction](switchAction "switchAction") [playAction](playAction "playAction") [playActionNow](playActionNow "playActionNow") [animationState](animationState "animationState") [getUnitMovesInfo](getUnitMovesInfo "getUnitMovesInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=switchMove&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hurricane](offline_stub "User:Hurricane") - [c](offline_stub "Special:Contributions/Hurricane")
:   Posted on Mar 25, 2007 - 23:48 (UTC)
:   In some cases the movement won't stay. I.e. AI hostages that put their hands behind their heads (_hostage switchMove "AmovPercMstpSsurWnonDnon") won't hold their hands up, unless you first use [disableAI](disableAI "disableAI") "autoTarget" on them. They mostly put their hands down because they 'noticed' unknown objects.

[Killswitch](offline_stub "User:Killswitch") - [c](offline_stub "Special:Contributions/Killswitch")
:   Posted on Aug 03, 2008 - 22:43 (UTC)
:   This command will not cause an [AnimChanged](ArmA__Event_Handlers#AnimChanged "ArmA: Event Handlers") or [AnimDone](ArmA__Event_Handlers#AnimDone "ArmA: Event Handlers") event. However, [playMove](playMove "playMove") will.

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Nov 12, 2016 - 20:11 (UTC)
:   When using this command on the [player](player "player") unit outside [unscheduled](Scheduler#Unscheduled_Environment "Scheduler") UI contexts, it will cause a minor camera glitch for a single frame.  
    For example, [Draw3D](Arma_3__Mission_Event_Handlers#Draw3D "Arma 3: Mission Event Handlers") and [KeyDown](displayAddEventHandler "displayAddEventHandler") are UI contexts and so are not affected by the glitch, but [EachFrame](Arma_3__Mission_Event_Handlers#EachFrame "Arma 3: Mission Event Handlers") and [scheduled](Scheduler#Scheduled_Environment "Scheduler") scripts are not UI contexts and are affected by the glitch.

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Aug 08, 2021 - 15:59 (UTC)
:   If the animation you're trying to use with this command has no connection/interpolation to the unit's base animation (usually "AmovPercMstpSrasWrflDnon"), the move might not play using switchMove alone. In such cases you have to do this:

    _unit switchMove _move; _unit <playMoveNow> _move;

    This must run in **[unscheduled environment](Scheduler "Scheduler")** (see [isNil](isNil "isNil"))  
    Alternatively, just use the second syntax:

    _unit switchMove [_move];

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Nov 04, 2025 - 09:44 (UTC)
:   You can loop an animation using a function like this (it's recommended to do ai disableAI "ANIM" first)

    // TAG_fnc_loopAnim
    <params> ["_unit", "_anim"];
    // remove old EH
    _unit <removeEventHandler> ["AnimStateChanged", _unit <getVariable> ["TAG_AnimStateChangedEH", -1]];
    <private> _EH [=](a___b) -1;
    // if anim is empty, just stop looping
    <if> (_anim [!=](a____b) "") <then>
    {
    _EH [=](a___b) _unit <addEventHandler> ["AnimStateChanged", {
    <params> ["_unit", "_anim"];
    <systemChat> "mainFired";
    <private> _loopedAnim [=](a___b) _unit <getVariable> ["TAG_LoopedAnim", ""];
    <if> (<alive> _unit [&&](a____b) _anim [!=](a____b) _loopedAnim) <then> {
    _unit switchMove [_loopedAnim, 0, 0, <false>];
    };
    }];
    };
    _unit <setVariable> ["TAG_AnimStateChangedEH", _EH];
    _unit <setVariable> ["TAG_LoopedAnim", _anim];
    // start the anim
    _unit switchMove [_anim, 0, 0, <false>];

To use the function:

// start looping
[testUnit, "HubSittingChairUA_move1"] <call> TAG_fnc_loopAnim;
// stop looping
[testUnit, ""] <call> TAG_fnc_loopAnim;

Retrieved from "<https://community.bistudio.com/wiki?title=switchMove&oldid=378108>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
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