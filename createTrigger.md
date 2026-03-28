From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Creates a [trigger](Trigger "Trigger") of the given type and at the given position. The type must be a class name in *CfgNonAIVehicles* or *CfgVehicles* with `simulation = detector`. An array containing all units that have activated the trigger is available via <list> triggerobj. Since triggers are **[Objects](Object "Object")**, commands such as [getPosASL](getPosASL "getPosASL"), [setPosASL](setPosASL "setPosASL"), [deleteVehicle](deleteVehicle "deleteVehicle") etc. work on them.

    ⚠

    Triggers are always created on the road surface (AGL) at provided x, y coordinates. The z param is ignored. In order to place the trigger with a custom z, use a 'setPosXXX' command after trigger creation.

    ⓘ

    Since Arma 3 v1.54 triggers can be disabled/enabled using [enableSimulation](enableSimulation "enableSimulation") command.

    Triggers are created with default parameters:

    * a: 50
    * b: 50
    * c: -1
    * angle: 0
    * rectangular: false
    * activationBy: None
    * activationType: Present
    * repeating: false
    * timeoutMin: 0
    * timeoutMid: 0
    * timeoutMax: 0
    * interruptable: true
    * type: None
    * text: ""
    * name: ""
    * expCond: "this"
    * expActiv: ""
    * expDesactiv: ""
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.98") [1.98](offline_stub "Category:Introduced with Arma 3 version 1.98") interval: 0.5

Groups:
:   [Triggers](offline_stub "Category:Command Group: Triggers")

### Syntax

Syntax:
:   createTrigger [type, position, makeGlobal]

Parameters:
:   type: [String](String "String") - usually "EmptyDetector"
:   position: [Position2D](Position#Introduction "Position"), [Position3D](Position#Introduction "Position") or [Object](Object "Object") (see the note in description)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.44") [1.44](offline_stub "Category:Introduced with Arma 3 version 1.44")
:   makeGlobal: [Boolean](Boolean "Boolean") - (Optional - default [true](true "true")) locality flag

    * [true](true "true") - trigger is global [GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")
    * [false](false "false") - trigger is local [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Return Value:
:   [Object](Object "Object") - created trigger

### Examples

Example 1:
:   _trg [=](a___b) createTrigger ["EmptyDetector", <getPos> <player>];
    _trg <setTriggerArea> [5, 5, 0, <false>];
    _trg <setTriggerActivation> ["CIV", "PRESENT", <true>];
    _trg <setTriggerStatements> ["this", "hint 'Civilian near player'", "hint 'no civilian near'"];

Example 2:
:   Open/close Bar Gate automatically:

    //--- init of the Bar Gate
    <if> (<isServer>) <then>
    {
    _gateTrigger [=](a___b) createTrigger ["EmptyDetector", <getPosWorld> [this](Magic_Variables#this_2), <false>];
    _gateTrigger <setVariable> ["BarGateObj", [this](Magic_Variables#this_2)];
    _gateTrigger <setTriggerActivation> ["ANYPLAYER", "PRESENT", <true>];
    _gateTrigger <setTriggerArea> [5, 25, <getDir> [this](Magic_Variables#this_2), <true>];
    _gateTrigger <setTriggerStatements>
    [
    "this",
    "thisTrigger getVariable ""BarGateObj"" animateSource [""Door_1_sound_source"", 1]",
    "thisTrigger getVariable ""BarGateObj"" animateSource [""Door_1_sound_source"", 0]"
    ];
    };

### Additional Information

See also:
:   [setTriggerActivation](setTriggerActivation "setTriggerActivation") [setTriggerArea](setTriggerArea "setTriggerArea") [setTriggerStatements](setTriggerStatements "setTriggerStatements") [setTriggerText](setTriggerText "setTriggerText") [setTriggerTimeout](setTriggerTimeout "setTriggerTimeout") [setTriggerType](setTriggerType "setTriggerType") [setEffectCondition](setEffectCondition "setEffectCondition") [setSoundEffect](setSoundEffect "setSoundEffect") [setMusicEffect](setMusicEffect "setMusicEffect") [setTitleEffect](setTitleEffect "setTitleEffect") [deleteVehicle](deleteVehicle "deleteVehicle") [synchronizeWaypoint](synchronizeWaypoint "synchronizeWaypoint") [synchronizeTrigger](synchronizeTrigger "synchronizeTrigger") [createGuardedPoint](createGuardedPoint "createGuardedPoint") [triggerInterval](triggerInterval "triggerInterval") [setTriggerInterval](setTriggerInterval "setTriggerInterval") [enableSimulation](enableSimulation "enableSimulation") [simulationEnabled](simulationEnabled "simulationEnabled")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createTrigger&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[TeaCup](offline_stub "User:TeaCup") - [c](offline_stub "Special:Contributions/TeaCup")
:   Posted on Mar 06, 2013 - 14:15 (UTC)
:   Calling [list](list "list") immediately after creating a trigger this way (and setting up activation, area, statements, timeout, etc..), will return <null> instead of an array. It seems the trigger needs about 1 second to initialise, after which it will behave as expected: returning an array of all the objects inside the trigger (the ones matching the criteria), or an empty array.

Retrieved from "<https://community.bistudio.com/wiki?title=createTrigger&oldid=370090>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Triggers](offline_stub "Category:Command Group: Triggers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")