From Bohemia Interactive Community

(Redirected from [createUnit group](index "createUnit group"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.34") [1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Create a unit of the provided [CfgVehicles](offline_stub "Category:CfgVehicles") class.

    ⚠

    The unit will not be created if the passed group does not exist (a.k.a [grpNull](grpNull "grpNull"));
    this can happen if [createGroup](createGroup "createGroup") fails because the **group limit has been reached** (see [createGroup](createGroup "createGroup") for respective game limits).

    |  | [Syntax 1](#Syntax_1) | [Syntax 2](#Syntax_2) |
    | --- | --- | --- |
    | Group's locality | the provided group *can* be non-[local](Multiplayer_Scripting#Locality "Multiplayer Scripting"), but a warning will be logged | the provided group **must** be [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") |
    | Unit's [side](side "side") | using a classname from a different side than the provided group will result in the unit itself being of a (config-defined) side inside a group of another side - see [Example 6](#Example_6) for more information | using a classname from a different side than the provided group will result in the unit being of the same side as the provided group |
    | Other | the unit's init code will execute after a slight delay if the provided group is not local | this syntax does **not** return a reference to the created unit (see [Example 7](#Example_7)) |

    [![Armed Assault](/wikidata/images/thumb/e/ef/Logo_A1_black.png/48px-Logo_A1_black.png)](offline_stub "Armed Assault")

    [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.34") [1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34") [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") This command was sometimes bugged in Operation Flashpoint or Armed Assault; an additional [join](join "join") may solve the problem.  
    However, some commands such as [setUnitPos](setUnitPos "setUnitPos") only work if run before the [join](join "join").

Multiplayer:
:   It is recommended to create the unit where the group is **[local](Multiplayer_Scripting#Locality "Multiplayer Scripting")** - use [remoteExec](remoteExec "remoteExec") if needed.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   group createUnit [type, position, markers, placement, special]

Parameters:
:   group: [Group](Group "Group") - existing group new unit will join; if the group is not [local](local "local"), a warning will be logged
:   type: [String](String "String") - classname of unit to be created as per [CfgVehicles](CfgVehicles "CfgVehicles")
:   position: [Object](Object "Object"), [Group](Group "Group") or [Position](Position "Position") or [Position2D](Position#Introduction "Position") - location where to create the unit. In case of [Group](Group "Group"), the [group](group "group") [leader](leader "leader")'s position is used. The Z component of the position is ignored and the unit is always placed on the surface.
:   markers: [Array](Array "Array") - placement markers
:   placement: [Number](Number "Number") - placement radius
:   special: [String](String "String") - unit placement special, one of:

    * "NONE" - The unit will be created at the first available free position nearest to given position
    * "FORM" - Not implemented, currently functions the same as "NONE"
    * "CAN_COLLIDE" - The unit will be created exactly at the provided position
    * "CARGO" - The unit will be created in cargo of the group's vehicle, regardless of the passed position (see [Example 5](#Example_5)). If group has no vehicle or there is no cargo space available, the unit will be placed according to "NONE". "CARGO" placement excludes cargo positions with personal FFV turrets. To check available cargo space use:

    |  |  |
    | --- | --- |
    | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34") FFV | <private> _hasCargo [=](a___b) { <isNull> ([_x](Magic_Variables#x) <select> 0) } <count> (<fullCrew> [_veh, "cargo", <true>]) [>](a_greater_b) 0; |
    | before | _hasCargo [=](a___b) _veh <emptyPositions> "CARGO" [>](a_greater_b) 0; |

Return Value:
:   [Object](Object "Object") - the created unit

### Alternative Syntax

Syntax:
:   type createUnit [position, group, init, skill, rank]

Parameters:
:   type: [String](String "String") - classname of unit to be created as per [CfgVehicles](CfgVehicles "CfgVehicles")
:   position: [Object](Object "Object"), [Group](Group "Group") or [Position](Position "Position") or [Position2D](Position#Introduction "Position") - location at which the unit is created. In case of [Group](Group "Group") position of the [group](group "group") [leader](leader "leader") is used
:   group: [Group](Group "Group") - existing group the new unit will join
:   init: [String](String "String") - (Optional, default "") unit init statement, similar to unit init field in the editor. The code placed in unit init will run upon unit creation for every client on network, present and future.
    The code itself receives the reference to the created unit via local variable [this](Magic_Variables#this_2 "Magic Variables").

    ⚠

    * Do not use global effect commands in a unit's *init* as it runs on every client (local effect ones are OK, e.g [setIdentity](setIdentity "setIdentity")).
    * Do not use local variables inside the init code as they are not available in multiplayer.
:   skill: [Number](Number "Number") - (Optional, default 0.5) unit [skill](skill "skill")
:   rank: [String](String "String") - (Optional, default "PRIVATE") unit [rank](rank "rank")

Return Value:
:   ⚠

    **[Nothing](Nothing "Nothing")** - this syntax does **not** return a unit reference! See [Example 7](#Example_7) for a workaround.

### Examples

Example 1:
:   _unit [=](a___b) <group> <player> createUnit ["B_RangeMaster_F", <position> <player>, [], 0, "NONE"];

Example 2:
:   "B_RangeMaster_F" createUnit [<position> <player>, <group> <player>];

Example 3:
:   "B_RangeMaster_F" createUnit [<getMarkerPos> "barracks", _groupAlpha];

Example 4:
:   "B_RangeMaster_F" createUnit [
    <getMarkerPos> "marker_1",
    _groupAlpha,
    "loon1 = this; this addWeapon 'BAF_L85A2_RIS_SUSAT'",
    0.6,
    "corporal"
    ];

Example 5:
:   _veh [=](a___b) "O_Quadbike_01_F" <createVehicle> (<player> <getRelPos> [10, 0]);
    _grp [=](a___b) <createVehicleCrew> _veh;
    _unit [=](a___b) _grp createUnit [<typeOf> <driver> _veh, _grp, [], 0, "CARGO"];

Example 6:
:   Creating a unit from a different side may lead to issues:

    _grp [=](a___b) <createGroup> <east>;
    <hint> <str> <side> _grp; // EAST
    _ap [=](a___b) _grp createUnit ["C_man_p_beggar_F", <position> <player>, [], 0, "NONE"];
    <hint> <str> <side> _ap; // CIV, not EAST
    // workaround
    [_ap] <joinSilent> _grp;
    <hint> <str> <side> _ap; // EAST

Example 7:
:   Reference the created unit through a global variable:

    _myUnit [=](a___b) "B_RangeMaster_F" createUnit [<position> <player>, <group> <player>]; // wrong - this syntax does not return a reference
    "B_RangeMaster_F" createUnit [<position> <player>, <group> <player>, "myUnit = this"]; // correct - the unit is myUnit (NOT _myUnit!)

### Additional Information

See also:
:   [createCenter](createCenter "createCenter") [createGroup](createGroup "createGroup") [createVehicle](createVehicle "createVehicle") [setVehiclePosition](setVehiclePosition "setVehiclePosition") [create3DENEntity](create3DENEntity "create3DENEntity")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createUnit&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[oOKexOo](offline_stub "User:OOKexOo") - [c](offline_stub "Special:Contributions/oOKexOo")
:   Posted on Dec 08, 2018 - 21:57 (UTC)
:   Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.86") [1.86](offline_stub "Category:Introduced with Arma 3 version 1.86"): If you want to place a module with createUnit, you have to ensure that the module gets activated automatically by setting **[BIS_fnc_initModules](BIS_fnc_initModules "BIS fnc initModules")_disableAutoActivation** to [false](false "false"), *e.g*:

    <private> _grp [=](a___b) <createGroup> <sideLogic>;
    "ModuleSmokeWhite_F" createUnit [
    <getPos> <player>,
    _grp,
    "this setVariable ['BIS_fnc_initModules_disableAutoActivation', false, true];"
    ];

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Mar 18, 2019 - 19:31 (UTC)
:   Alt Syntax is the older syntax and differs in functionality from the main, newer syntax. The main difference is that the older syntax **does not** return unit reference.
    This is because the unit created with Alt Syntax is created strictly where passed [group](group "group") is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting").
    This means that if the group is remote the unit will be created on the different client than the one the command was executed on and therefore it is not possible to return created unit reference immediately.
    In contrast, the newer syntax allows creating units in remote groups while returning unit reference immediately, which could be unsafe and the appropriate warning is logged into *.rpt* file: Warning: Adding units to a remote group is not safe. Please use [setGroupOwner](setGroupOwner "setGroupOwner") to change the group owner first.  
      
    Another very important difference is that the older syntax (Alt Syntax) will create unit of the same [side](side "side") as the side of the [group](group "group") passed as argument.
    For example, if the group is WEST and the unit faction is OPFOR of type, say "O_Soldier_GL_F", the unit created will be on the WEST side as well.
    In contrast, newer syntax will create the same unit on the EAST side in the WEST group, which will be treated as hostile by other group members and eliminated.

    ⚠

    Beware that in MP if unit is created in remote group with older syntax, the unit init will execute on calling client sometime in the future, after the unit is created on remote client, therefore the following code will fail:

    // real example of the bad code
    "O_Soldier_AR_F" createUnit [<position> <player>, someRemoteGroup, "thisUnit = this"];
    <publicVariable> "thisUnit";
    <hint> <str> <isNil> "thisUnit"; // true!
    // the unit reference is nil because init statement has not been executed on this client yet

[fusselwurm](offline_stub "User:Fusselwurm") - [c](offline_stub "Special:Contributions/fusselwurm")
:   Posted on Jun 19, 2020 - 10:13 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.98") [1.98](offline_stub "Category:Introduced with Arma 3 version 1.98") note that even when setting the *placement special* parameter to "NONE", 3DEN-placed objects are being ignored when looking for a free position.
    In other words: units will spawn within editor-placed rocks or under houses.

Retrieved from "<https://community.bistudio.com/wiki?title=createUnit&oldid=377516>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")