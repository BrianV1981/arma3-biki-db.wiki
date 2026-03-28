From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Attaches an object to another object.

    * The offset is applied to the object center unless a memory point is provided, in which case the offset will be applied to the memory point position.
    * If no offset is specified, the current offset between the two objects will be used.

    ⓘ

    * All direction commands, such as [setDir](setDir "setDir"), [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp"), etc. for an [attached object](attachedObjects "attachedObjects") should be used **relative** to the reference object's direction (i.e. in model space), e.g _attachedObj <setDir> 0 will make it face the same direction as the reference object, **90** face to the right, **180** face to the back, etc.
    * Attached triggers only follow the direction of the object to which they are attached, not pitch or roll.

Multiplayer:
:   Use _attachedObj <setPosWorld> <getPosWorld> _attachedObj *after* [setDir](setDir "setDir") to synchronise direction properly over the network (see [setDir's page](setDir "setDir") for its MP behaviour).

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object1 attachTo [object2, offset, memPoint, followBoneRotation]

Parameters:
:   object1: [Object](Object "Object") - object to attach
:   object2: [Object](Object "Object") or [Group](Group "Group") - object to attach to; if a group is provided, its [leader](leader "leader") is used
:   offset: [PositionRelative](Position#PositionRelative "Position") - (Optional) the position relative to *object2*'s position
:   memPoint: [String](String "String") - (Optional) see [Selection Translations](ArmA__Armed_Assault__Selection_Translations "ArmA: Armed Assault: Selection Translations") for czech selections names

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
:   followBoneRotation: [Boolean](Boolean "Boolean") - (Optional) follows the memory point's rotation (if attached to one)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> attachTo [car, [0, 0, 1]];

Example 2:
:   <player> attachTo [tank, [0, -1, 0], "Usti hlavne"];

Example 3:
:   Automatic offset:

    ammoCrate attachTo [<player>];

Example 4:
:   To set orientation of attached object use [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") command:  

    [![Sbomber.jpg](/wikidata/images/thumb/c/c6/Sbomber.jpg/300px-Sbomber.jpg)](offline_stub)

    _expl1 [=](a___b) "DemoCharge_Remote_Ammo" <createVehicle> <position> <player>;
    _expl1 attachTo [<player>, [-0.1, 0.1, 0.15], "Pelvis"];
    _expl1 <setVectorDirAndUp> [[0.5, 0.5, 0], [-0.5, 0.5, 0]];
    _expl2 [=](a___b) "DemoCharge_Remote_Ammo" <createVehicle> <position> <player>;
    _expl2 attachTo [<player>, [0, 0.15, 0.15], "Pelvis"];
    _expl2 <setVectorDirAndUp> [[1, 0, 0], [0, 1, 0]];
    _expl3 [=](a___b) "DemoCharge_Remote_Ammo" <createVehicle> <position> <player>;
    _expl3 attachTo [<player>, [0.1, 0.1, 0.15], "Pelvis"];
    _expl3 <setVectorDirAndUp> [[0.5, -0.5, 0], [0.5, 0.5, 0]];

Example 5:
:   [![arma3 attachTo-example-worker-drill-and-radio.png](/wikidata/images/thumb/b/b3/arma3_attachTo-example-worker-drill-and-radio.png/168px-arma3_attachTo-example-worker-drill-and-radio.png)](offline_stub)

    _drill attachTo [_worker, [0.0595885,-0.00950365,-0.13495], "RightForeArmRoll", <true>];
    _drill <setVectorDirAndUp> [[0.536966,-0.00438141,-0.843605],[0.345872,0.913231,0.215406]];
    _radio attachTo [_worker, [-0.100003,0.069064,0.153719], "Spine3", <true>];
    _radio <setVectorDirAndUp> [[-0.144569,-0.48725,0.861354],[0.039712,0.866938,0.497072]];

### Additional Information

See also:
:   [attachedTo](attachedTo "attachedTo") [attachedObjects](attachedObjects "attachedObjects") [detach](detach "detach") [getRelPos](getRelPos "getRelPos") [attachObject](attachObject "attachObject") [attachedObject](attachedObject "attachedObject") [waypointAttachVehicle](waypointAttachVehicle "waypointAttachVehicle") [waypointAttachedVehicle](waypointAttachedVehicle "waypointAttachedVehicle") [lightAttachObject](lightAttachObject "lightAttachObject") [triggerAttachVehicle](triggerAttachVehicle "triggerAttachVehicle") [setVectorDir](setVectorDir "setVectorDir") [setVectorUp](setVectorUp "setVectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") [modelToWorld](modelToWorld "modelToWorld") [BIS_fnc_transformVectorDirAndUp](BIS_fnc_transformVectorDirAndUp "BIS fnc transformVectorDirAndUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=attachTo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[TeaCup](offline_stub "User:TeaCup") - [c](offline_stub "Special:Contributions/TeaCup")
:   Posted on Sep 17, 2011 - 19:20 (UTC)
:   Some objects you cannot attach anything to. To be more precise, you can attach objects to them, but the behaviour is unexpected. For instance:

    SuitcaseObject attachTo [FoldingTableObject, [0,0,0]];

    You would expect the suitcase to jump to the pivot point of the table, and stick to it.  
    Instead, the suitcase will freeze in it is original position. Even if the table is moved, the suitcase will be unaffected: it will not follow the table, it will not even respond to actions it reacted to prior to being attached: pushing, being shot at, etc.. It's just an object frozen in space. In MP it is even weirder, the suitcase would turn invisible.  
    Dodgy objects when it comes to attaching things to them: most in Objects (small), Objects (signs), all of Objects (helpers) categories, etc.

[Pixinger](offline_stub "User:Pixinger (page does not exist)") - [c](offline_stub "Special:Contributions/Pixinger")
:   Posted on Mar 28, 2014 - 16:22 (UTC)
:   If you attach an explosive charge to an object (e.g. ammobox), the charge will not detonate when you simply set the damage to 1. You must detach it before.

    <private> _target [=](a___b) myAmmoBox;
    // create and attach charge
    <private> _charge [=](a___b) "DemoCharge_Remote_Ammo_Scripted" <createVehicle> <position> <player>;
    _charge attachTo [_target, [0, 0, 0.2]];
    _charge <setVectorDirAndUp> [[0.5,0.5,0], [-0.5,0.5,0]];
    // now detonate charge
    <detach> _charge; // Important!
    _charge <setDamage> 1;

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Jun 01, 2014 - 23:00 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.20") [1.20](offline_stub "Category:Introduced with Arma 3 version 1.20")

    attachTo overwrites [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") if attached obj was changed to attach another one.

    _obj attachTo [_logic,[0, 0, 0]];
    _obj <setVectorDirAndUp> [[0, 1, 0], [0, 0, -1]];
    _obj attachTo [_logic, [0, 0, 2]]; // vector no changes
    _obj attachTo [_anotherOne, [0, 0, 0]]; // vector changes to default

[ondrejkuzel](offline_stub "User:Ondrejkuzel") - [c](offline_stub "Special:Contributions/ondrejkuzel")
:   Posted on Sep 25, 2014 - 10:00 (UTC)
:   Attaching an object does not update the accessibility of a place for the AI. The command **should not** be used for positioning large static objects - the AI will simply walk through such objects.

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Sep 01, 2016 - 17:54 (UTC)
:   Using attachTo with objects that have ragdoll physics (such as ammo boxes, containers, etc.) may cause unexpected behaviour.
    When you do so, if the attached object intersect origin object, origin object may gain some **enormous collision properties** even if the collision model for the attached object is not present localy to origin object, until detached.
    Vehicles may start flipping with no mass calculation (ie tank might fly), player object might gain infinite Z-vector velocity on any interaction with terrain relief and other objects.

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Aug 13, 2019 - 12:55 (UTC)
:   When attaching a unit which is playing an animation to a static object, the animation becomes laggy. Presumably because the update frequency of the static object is used.

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on May 10, 2024 - 09:22 (UTC)
:   To find all selection names of vehicle turrets for attachTo, you can use this script:

    <params> ["_veh"];
    <private> _turretSels [=](a___b) [];
    <isNil> { // make sure the code runs unscheduled
    <private> _cfg [=](a___b) <configOf> _veh;
    _veh [=](a___b) <createSimpleObject> [<getModelInfo> _veh [#](a_hash_b) 1, [0,0,0]]; // create a simple object instead of the actual vehicle
    <deleteVehicle> _veh; // mark it for deletion in the next frame
    <private> _turrets [=](a___b) <configProperties> [_cfg [>>](config_greater_greater_name) "Turrets", "isClass _x", <true>];
    <private> _getSelections [=](a___b) {_veh <selectionNames> "memory" <apply> {[[_x](Magic_Variables#x), _veh <selectionPosition> [[_x](Magic_Variables#x), "memory"], _veh <selectionVectorDirAndUp> [[_x](Magic_Variables#x), "memory"]]}};
    <private> _allSelections [=](a___b) <call> _getSelections;
    {
    <private> _gun [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "gun");
    _veh <animate> [_gun, 0.4, <true>];
    <private> _newSels [=](a___b) <call> _getSelections;
    _turretSels <append> (_newSels <-> _allSelections);
    _veh <animate> [_gun, 0, <true>];
    } <forEach> _turrets;
    };
    _turretSels [=](a___b) _turretSels <apply> { [_x](Magic_Variables#x) [#](a_hash_b) 0 };
    _turretSels <arrayIntersect> _turretSels

    Just pass your vehicle to this code, for example, like this:

    [myVehicle] <call> MY_fnc_getTurretSelections; // MY_fnc_getTurretSelections is the above function

    If you simply need the end point of the gun(s), use this code instead:

    <params> ["_veh"];
    <configProperties> [<configOf> _veh [>>](config_greater_greater_name) "Turrets", "isClass _x", <true>] <apply> { <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "gunBeg") };

Retrieved from "<https://community.bistudio.com/wiki?title=attachTo&oldid=377387>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")