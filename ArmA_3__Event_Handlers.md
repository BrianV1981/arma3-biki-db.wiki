From Bohemia Interactive Community

(Redirected from [ArmA 3: Event Handlers](index "ArmA 3: Event Handlers"))  

Category: [Event Handlers](offline_stub "Category:Event Handlers")

An Event Handler (abbreviated to EH) allows you to automatically monitor and then execute custom code upon particular events being triggered.  
See also [Event Scripts](Event_Scripts "Event Scripts") for special event triggered scripts.

**Main Categories**

1. [Basic Event Handlers](#Basic_Event_Handlers)
2. [Multiplayer Event Handlers](#Multiplayer_Event_Handlers)
3. [Mission Event Handlers](#Mission_Event_Handlers)
4. [Curator Event Handlers](#Curator_Event_Handlers)
5. [UserAction Event Handlers](#UserAction_Event_Handlers)
6. [Projectile Event Handlers](#Projectile_Event_Handlers)
7. [Group Event Handlers](#Group_Event_Handlers)
8. [Game UI Event Handlers](#Game_UI_Event_Handlers)
9. [Control/Display UI Event Handlers](#Control/Display_UI_Event_Handlers)
10. [Music Event Handlers](#Music_Event_Handlers)
11. [Eden Editor](#Eden_Editor)
12. [Public Variable Broadcast Event](#Public_Variable_Broadcast_Event)
13. [Weapon Muzzle Config Events](#Weapon_Muzzle_Config_Events)
14. [Ammo Config Events](#Ammo_Config_Events)
15. [BI Scripted Events](#BI_Scripted_Events)

## Basic Event Handlers

The object-based Event Handler is always executed on the computer where it was added.

Commands:

* [addEventHandler](addEventHandler "addEventHandler")
* [removeEventHandler](removeEventHandler "removeEventHandler")
* [removeAllEventHandlers](removeAllEventHandlers "removeAllEventHandlers")

### AnimChanged

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered every time a new animation is started. This EH is only triggered for the 1st animation state in a sequence.

[this](Magic_Variables#this_2) <addEventHandler> ["AnimChanged", {
<params> ["_unit", "_anim"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* anim: [String](String "String") - name of the anim that is started

### AnimDone

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered every time an animation is finished. Triggered for all animation states in a sequence.

[this](Magic_Variables#this_2) <addEventHandler> ["AnimDone", {
<params> ["_unit", "_anim"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* anim: [String](String "String") - name of the anim that has been finished

### AnimStateChanged

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered every time an animation state changes. Triggered for all animation states in a sequence.

[this](Magic_Variables#this_2) <addEventHandler> ["AnimStateChanged", {
<params> ["_unit", "_anim"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* anim: [String](String "String") - name of the anim that has been started

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Assembled

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when weapon that is moved out of the world is assembled again. EH should be attached to the entity.

[this](Magic_Variables#this_2) <addEventHandler> ["Assembled", {
<params> ["_entity", "_unit", "_primaryBag", "_secondaryBag"];
}];

* entity: [Object](Object "Object") - weapon this event is assigned to
* unit: [Object](Object "Object") - person who assembled the weapon
* primaryBag: [Object](Object "Object") - first backpack object which was entity disassembled into (just before it is deleted)
* secondaryBag: [Object](Object "Object") - second backpack object which was entity disassembled into (just before it is deleted)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Attached

Triggered after an object has been attached to another object (see [attachTo](attachTo "attachTo")).

[this](Magic_Variables#this_2) <addEventHandler> ["Attached", {
<params> ["_attachedObj", "_parentObj", "_isReattach", "_offset", "_memoryPointIndex", "_followBoneRotation"];
}];

* attachedObj: [Object](Object "Object")
* parentObj: [Object](Object "Object")
* isReattach: [Boolean](Boolean "Boolean") - [true](true "true") if attachedObj was already attached to parentObj, e.g. if only the offset was changed
* offset: [Array](Array "Array") format [PositionRelative](PositionRelative "PositionRelative")
* memoryPointIndex: [Number](Number "Number")
* followBoneRotation: [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### CargoLoaded

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a vehicle is loaded into another vehicle ([ViV](setVehicleCargo "setVehicleCargo")).  
It can be added to either the transport vehicle, or the cargo vehicle, and will fire for both cases.

[this](Magic_Variables#this_2) <addEventHandler> ["CargoLoaded", {
<params> ["_parentVehicle", "_cargoVehicle"];
}];

* parentVehicle: [Object](Object "Object") - the transport (parent) vehicle
* cargoVehicle: [Object](Object "Object") - the cargo (child) vehicle

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### CargoUnloaded

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a vehicle is unloaded from another vehicle ([ViV](setVehicleCargo "setVehicleCargo")).  
It can be added to either the transport vehicle, or the cargo vehicle, and will fire for both cases.

[this](Magic_Variables#this_2) <addEventHandler> ["CargoUnloaded", {
<params> ["_parentVehicle", "_cargoVehicle"];
}];

* parentVehicle: [Object](Object "Object") - the transport (parent) vehicle
* cargoVehicle: [Object](Object "Object") - the cargo (child) vehicle

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

### ContainerClosed

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when player finished accessing cargo container.
This event handler is similar to [InventoryClosed](#InventoryClosed) EH, but needs to be assigned to the container rather than the player.  
**Note:** will trigger only for the unit opening container.

[this](Magic_Variables#this_2) <addEventHandler> ["ContainerClosed", {
<params> ["_container", "_unit"];
}];

* container: [Object](Object "Object") - cargo container.
* unit: [Object](Object "Object") - unit who accessed the container

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

### ContainerOpened

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when cargo container is accessed by player.
This event handler is similar to [InventoryOpened](#InventoryOpened) EH, but needs to be assigned to the container rather than the player and cannot be overridden.  
**Note:** will trigger only for the unit opening container.

[this](Magic_Variables#this_2) <addEventHandler> ["ContainerOpened", {
<params> ["_container", "_unit"];
}];

* container: [Object](Object "Object") - cargo container
* unit: [Object](Object "Object") - unit who accessed the container

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

### ControlsShifted

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when control of a vehicle is shifted (pilot->co-pilot, co-pilot->pilot), usually when user performs an [action](action "action") such as  [TakeVehicleControl](action_Arma_3_Actions_List#TakeVehicleControl "action/Arma 3 Actions List"),  [SuspendVehicleControl](action_Arma_3_Actions_List#SuspendVehicleControl "action/Arma 3 Actions List"),  [UnlockVehicleControl](action_Arma_3_Actions_List#UnlockVehicleControl "action/Arma 3 Actions List"),  [LockVehicleControl](action_Arma_3_Actions_List#LockVehicleControl "action/Arma 3 Actions List"), or when [enableCopilot](enableCopilot "enableCopilot") command is used. This event handler will always fire on the PC where [action](action "action") is triggered as well as where the vehicle is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") at the time. When control of the vehicle is shifted, the locality of the vehicle changes to the locality of the new controller. For example, if helicopter is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") to the server and co-pilot takes controls, the helicopter changes locality to co-pilot PC.
This means that if "ControlsShifted" EH was added on both server and client, "Take Controls" action will trigger EH on both, client and server PC, but subsequent co-pilot "Release Controls" action will trigger only on co-pilot's PC, because vehicle will be local to co-pilot at this point. There is also a slightly better mission version of  [ControlsShifted](Arma_3__Mission_Event_Handlers#ControlsShifted "Arma 3: Mission Event Handlers") event handler.

[this](Magic_Variables#this_2) <addEventHandler> ["ControlsShifted", {
<params> ["_vehicle", "_activeCoPilot", "_oldController"];
}];

* vehicle: [Object](Object "Object") - vehicle which controls were shifted
* activeCoPilot: [Object](Object "Object") - co-pilot unit which controls vehicle after this event. [objNull](objNull "objNull") if co-pilot is not controlling the vehicle
* oldController: [Object](Object "Object") - unit who controlled vehicle before this event

### Dammaged

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the unit is damaged. In ArmA works with all vehicles not only men like in OFP.

**Notes:**

* The typo is "intentional": it is Da**mm**aged with two "m".
* If simultaneous damage occured (e.g. via grenade) EH might be triggered several times.
* The Dammaged EH will not necessarily fire if only minor damage occurred (e.g. firing a bullet at a tank), even though the damage increased.

[this](Magic_Variables#this_2) <addEventHandler> ["Dammaged", {
<params> ["_unit", "_hitSelection", "_damage", "_hitPartIndex", "_hitPoint", "_shooter", "_projectile"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* hitSelection: [String](String "String") - name of the selection where the unit was damaged
* damage: [Number](Number "Number") - resulting level of damage
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68") hitPartIndex: [Number](Number "Number") - hit index of the hit selection
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68") hitPoint: [String](String "String") - hit point Cfg name
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70") shooter: [Object](Object "Object") - shooter reference (to get instigator use [getShotParents](getShotParents "getShotParents") on projectile)
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70") projectile: [Object](Object "Object") - the projectile that caused damage

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

### Deleted (Entity)

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered just before the assigned entity is deleted.

[this](Magic_Variables#this_2) <addEventHandler> ["Deleted", {
<params> ["_entity"];
}];

* entity: [Object](Object "Object") - object the event handler is assigned to

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Detached

Triggered after an object has been detached from its parent object (see [detach](detach "detach")). Does not fire if the parent object was deleted.

[this](Magic_Variables#this_2) <addEventHandler> ["Detached", {
<params> ["_attachedObj", "_parentObj"];
}];

* attachedObj: [Object](Object "Object")
* parentObj: [Object](Object "Object")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

### Disassembled

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when entity such as weapon/backpack gets disassembled. EH should be attached to the entity.

[this](Magic_Variables#this_2) <addEventHandler> ["Disassembled", {
<params> ["_entity", "_primaryBag", "_secondaryBag", "_unit"];
}];

* entity: [Object](Object "Object") - weapon this event is assigned to (just before is is moved out of the world)
* primaryBag: [Object](Object "Object") - first backpack object which was entity disassembled into
* secondaryBag: [Object](Object "Object") - second backpack object which was entity disassembled into
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") unit: [Object](Object "Object") - person who disassembled the weapon

### Engine

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the engine of the unit is turned on/off.

ⓘ

Although the event is global, on clients (non-server) and applied to remote vehicles, it will fire only if the vehicle is closer than about 6 km from the camera.
Should the vehicle be far away, it will fire as soon as the camera and vehicle are close enough together, alongside the [isEngineOn](isEngineOn "isEngineOn") flag change.

[this](Magic_Variables#this_2) <addEventHandler> ["Engine", {
<params> ["_vehicle", "_engineState"];
}];

* vehicle: [Object](Object "Object") - vehicle the event handler is assigned to
* engineState: [Boolean](Boolean "Boolean") - true when the engine is turned on, false when turned off

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

### EpeContact

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when object collision (PhysX) is in progress.

[this](Magic_Variables#this_2) <addEventHandler> ["EpeContact", {
<params> ["_object1", "_object2", "_selection1", "_selection2", "_force", "_reactVect", "_worldPos"];
}];

* object1: [Object](Object "Object") - object with attached handler
* object2: [Object](Object "Object") - object which is colliding with object1
* selection1: [String](String "String") - selection of object1 which is colliding - not in use at this moment, empty string is always returned
* selection2: [String](String "String") - selection of object2 which is colliding - not in use at this moment, empty string is always returned
* force: [Number](Number "Number") - force of collision
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") reactVect: [Array](Array "Array") - impact reaction force vector
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") worldPos: [PositionWorld](PositionWorld "PositionWorld") - point of impact in world coordinates

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

### EpeContactEnd

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when object collision (PhysX) ends.

[this](Magic_Variables#this_2) <addEventHandler> ["EpeContactEnd", {
<params> ["_object1", "_object2", "_selection1", "_selection2", "_force"];
}];

* object1: [Object](Object "Object") - object with attached handler
* object2: [Object](Object "Object") - object which is colliding with object1
* selection1: [String](String "String") - selection of object1 which is colliding - not in use at this moment, empty string is always returned
* selection2: [String](String "String") - selection of object2 which is colliding - not in use at this moment, empty string is always returned
* force: [Number](Number "Number") - force of collision

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

### EpeContactStart

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when object collision (PhysX) starts.

[this](Magic_Variables#this_2) <addEventHandler> ["EpeContactStart", {
<params> ["_object1", "_object2", "_selection1", "_selection2", "_force", "_reactForce", "_worldPos"];
}];

* object1: [Object](Object "Object") - object with attached handler
* object2: [Object](Object "Object") - object which is colliding with object1
* select1: [String](String "String") - selection of object1 which is colliding - not in use at this moment, empty string is always returned
* select2: [String](String "String") - selection of object2 which is colliding - not in use at this moment, empty string is always returned
* force: [Number](Number "Number") - force of collision
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") reactForce: [Array](Array "Array") - impact reaction force vector
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") worldPos: [PositionWorld](PositionWorld "PositionWorld") - point of impact in world coordinates

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.76") [0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")

### Explosion

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a vehicle or unit is damaged by a nearby explosion.
It can be assigned to a remote unit or vehicle but will only fire on the PC where EH is added and explosion is local, i.e. it really needs to be added on every PC and JIP and will fire only where the explosion is originated.

[this](Magic_Variables#this_2) <addEventHandler> ["Explosion", {
<params> ["_vehicle", "_damage", "_explosionSource"];
}];

* vehicle: [Object](Object "Object") - object the event handler is assigned to
* damage: [Number](Number "Number") - damage inflicted to the object
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") explosionSource: [Object](Object "Object") - the exploding object (NOT the shooter) - may be [objNull](objNull "objNull") in some cases

ⓘ

This event will fire even for tiniest of explosion damage (which appears as 0 damage argument), while [HitPart (Entity)](#HitPart_(Entity)) could ignore such damage and not fire.

Example of such event would be a tank firing AP round and hitting ground a meter away from the vehicle, it does not produce an explosion yet its [indirectHit](CfgAmmo_Config_Reference#indirectHit "CfgAmmo Config Reference") could still cause tiny amount of damage to weak hit points (car wheels, headlights, etc.).

In such case you might not get any [HitPart (Entity)](#HitPart_(Entity)) event fires, get some [HandleDamage](#HandleDamage) events if target is local, and get this Explosion event.

### Fired

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the unit fires a weapon.  
This EH will not trigger if a unit fires out of a vehicle. For those cases an EH has to be attached to that particular vehicle.
When "Manual Fire" is used, the *gunner* is [objNull](objNull "objNull") if gunner is not present or the *gunner* is not the one who fires.
To check if "Manual Fire" is on, use [isManualFire](isManualFire "isManualFire"). The actual shot instigator could be retrieved with [getShotParents](getShotParents "getShotParents") command.

⚠

**Special multiplayer behaviour:** When added to a remote unit or vehicle, this EH will only fire if said entity is within range of the camera.

That range is determined by the fired ammo's highest visibleFire and audibleFire config value.

In case of units, muzzle attachment coefficients are applied too.

[this](Magic_Variables#this_2) <addEventHandler> ["Fired", {
<params> ["_unit", "_weapon", "_muzzle", "_mode", "_ammo", "_magazine", "_projectile", "_gunner"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* weapon: [String](String "String") - fired weapon
* muzzle: [String](String "String") - muzzle that was used
* mode: [String](String "String") - current mode of the fired weapon
* ammo: [String](String "String") - ammo used
* magazine: [String](String "String") - magazine name which was used
* projectile: [Object](Object "Object") - object of the projectile that was shot out
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") gunner: [Object](Object "Object") - gunner whose weapons are firing.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

### FiredMan

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the unit fires a weapon. This EH must be attached to a soldier and unlike with "Fired" EH, it will fire regardless of whether the soldier is on foot or firing vehicle weapon.
For [remoteControled](remoteControl "remoteControl") unit use "Fired" EH instead.

⚠

**Special multiplayer behaviour:** When added to a remote unit or vehicle, this EH will only fire if said entity is within range of the camera.

That range is determined by the fired ammo's highest visibleFire and audibleFire config value.

In case of units, muzzle attachment coefficients are applied too.

[this](Magic_Variables#this_2) <addEventHandler> ["FiredMan", {
<params> ["_unit", "_weapon", "_muzzle", "_mode", "_ammo", "_magazine", "_projectile", "_vehicle"];
}];

* unit: [Object](Object "Object") - unit the event handler is assigned to (the instigator)
* weapon: [String](String "String") - fired weapon
* muzzle: [String](String "String") - muzzle that was used
* mode: [String](String "String") - current mode of the fired weapon
* ammo: [String](String "String") - ammo used
* magazine: [String](String "String") - magazine name which was used
* projectile: [Object](Object "Object") - object of the projectile that was shot out
* vehicle: [Object](Object "Object") - vehicle, if weapon is vehicle weapon, otherwise [objNull](objNull "objNull")

### FiredNear

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a weapon is fired somewhere *near* the unit or vehicle. It is also triggered if the unit itself is firing.  
When "Manual Fire" is used, the *gunner* is [objNull](objNull "objNull") if gunner is not present or the *gunner* is not the one who fires.
To check if "Manual Fire" is on, use [isManualFire](isManualFire "isManualFire"). The actual shot instigator can be retrieved with [getShotParents](getShotParents "getShotParents") command.  
[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.30") [1.30](offline_stub "Category:Introduced with Arma 3 version 1.30 (page does not exist)") Works with thrown weapons (using the "Throw" weapon) like grenades.

[this](Magic_Variables#this_2) <addEventHandler> ["FiredNear", {
<params> ["_unit", "_firer", "_distance", "_weapon", "_muzzle", "_mode", "_ammo", "_gunner"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* firer: [Object](Object "Object") - object which fires a weapon near the unit
* distance: [Number](Number "Number") - distance in meters between the *unit* and *firer* (max. distance ~69m)
* weapon: [String](String "String") - fired weapon
* muzzle: [String](String "String") - muzzle that was used
* mode: [String](String "String") - current mode of the fired weapon
* ammo: [String](String "String") - ammo used
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") gunner: [Object](Object "Object") - gunner, whose weapons are fired

### Fuel

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the vehicle's fuel status changes between non-empty and empty or between empty and non-empty.

[this](Magic_Variables#this_2) <addEventHandler> ["Fuel", {
<params> ["_vehicle", "_hasFuel"];
}];

* vehicle: [Object](Object "Object") - vehicle the event handler is assigned to
* hasFuel: [Boolean](Boolean "Boolean") - false when has no fuel, true when has some fuel

### Gear

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the unit lowers/retracts the landing gear, whether it is a helicopter or a plane.
Also triggered for helicopters in landing mode, regardless if they have retractable gear or not.

ⓘ

Not to be confused with *[InventoryOpened](Arma_3__Event_Handlers#InventoryOpened "Arma 3: Event Handlers")* and *[InventoryClosed](Arma_3__Event_Handlers#InventoryClosed "Arma 3: Event Handlers")* events, *Gear* fires when the landing gear state on an aircraft has changed.

[this](Magic_Variables#this_2) <addEventHandler> ["Gear", {
<params> ["_vehicle", "_gearState"];
}];

* vehicle: [Object](Object "Object") - vehicle the event handler is assigned to
* gearState: [Boolean](Boolean "Boolean") - true when the gear is lowered, false when retracted

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### GestureChanged

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered every time a new gesture is played.

[this](Magic_Variables#this_2) <addEventHandler> ["GestureChanged", {
<params> ["_unit", "_gesture"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* gesture: [String](String "String") - name of the gesture that has started playing

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### GestureDone

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered every time a gesture is finished.

[this](Magic_Variables#this_2) <addEventHandler> ["GestureDone", {
<params> ["_unit", "_gesture"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* gesture: [String](String "String") - name of the gesture that has been finished

### GetIn

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a unit enters the vehicle to which this EH has been added. This EH is triggered by moveInXXXX commands and "GetInXXXX" [actions](action "action"), but not upon a seat change within the same vehicle.

In vehicles with multi-turret setup, entering any turret will show "gunner" for position.

[this](Magic_Variables#this_2) <addEventHandler> ["GetIn", {
<params> ["_vehicle", "_role", "_unit", "_turret"];
}];

* vehicle: [Object](Object "Object") - vehicle the event handler is assigned to
* role: [String](String "String") - can be either "driver", "gunner", "commander" or "cargo"
* unit: [Object](Object "Object") - unit that entered the vehicle
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.36") [1.36](offline_stub "Category:Introduced with Arma 3 version 1.36") turret: [Array](Array "Array") - turret path

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

### GetInMan

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a unit enters a vehicle. Similar to "GetIn" but must be assigned to a unit and not vehicle.
Persistent on respawn if assigned where unit was [local](Multiplayer_Scripting#Locality "Multiplayer Scripting"). This EH is triggered by moveInXXXX commands and "GetInXXXX" [actions](action "action").

[this](Magic_Variables#this_2) <addEventHandler> ["GetInMan", {
<params> ["_unit", "_role", "_vehicle", "_turret"];
}];

* unit: [Object](Object "Object") - unit the event handler is assigned to
* role: [String](String "String") - can be either "driver", "gunner", "commander" or "cargo"
* vehicle: [Object](Object "Object") - vehicle the unit entered
* turret: [Array](Array "Array") - turret path

### GetOut

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a unit gets out from the vehicle to which this EH has been added.
This EH is triggered by [moveOut](moveOut "moveOut"), "GetOut" & "Eject" [actions](action "action"), if an [alive](alive "alive") [crew](crew "crew") member disconnects or is deleted, but not upon a seat change within the same vehicle.

[this](Magic_Variables#this_2) <addEventHandler> ["GetOut", {
<params> ["_vehicle", "_role", "_unit", "_turret", "_isEject"];
}];

* vehicle: [Object](Object "Object") - vehicle the event handler is assigned to
* role: [String](String "String") - can be either "driver", "gunner", "commander" or "cargo"
* unit: [Object](Object "Object") - unit that left the vehicle
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.36") [1.36](offline_stub "Category:Introduced with Arma 3 version 1.36") turret: [Array](Array "Array") - turret path
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") isEject: [Boolean](Boolean "Boolean") - [true](true "true") if unit used 'Eject' action

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

### GetOutMan

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a unit exits a vehicle. Similar to "GetOut" but must be assigned to a unit and not vehicle.
Persistent on respawn if assigned where unit was [local](Multiplayer_Scripting#Locality "Multiplayer Scripting"). This EH is triggered by [moveOut](moveOut "moveOut") and "GetOut" & "Eject" [actions](action "action").

[this](Magic_Variables#this_2) <addEventHandler> ["GetOutMan", {
<params> ["_unit", "_role", "_vehicle", "_turret", "_isEject"];
}];

* unit: [Object](Object "Object") - unit the event handler is assigned to
* role: [String](String "String") - can be either "driver", "gunner", "commander" or "cargo"
* vehicle: [Object](Object "Object") - vehicle that the unit left
* turret: [Array](Array "Array") - turret path
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") isEject: [Boolean](Boolean "Boolean") - [true](true "true") if unit used 'Eject' action

### HandleDamage

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when the unit is damaged and fires for each damaged selection separately
Works with all vehicles.
This EH can accept a remote unit as argument however it will only fire when the unit is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") to the PC this event handler was added on.
For example, you can add this event handler to one particular vehicle on every PC.
When this vehicle gets hit, only EH on PC where the vehicle is currently [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") will fire.

If the provided code returns a numeric value, this value will overwrite the default damage of given selection after processing.
If no value is returned, the default damage processing will be done - this allows for safe stacking of this event handler.
Only the return value of the last added "HandleDamage" EH is considered.

⚠

A return value of 0 will make the unit **invulnerable** if damage is not scripted in other ways (i.e using [setDamage](setDamage "setDamage") and/or [setHit](setHit "setHit") for additional damage handling).
The return value is the hit zone's **absolute damage value**, **not** the damage to be *added* to it.

**Notes:**

* Multiple "HandleDamage" EHs can be added to the same unit. If multiple EHs return damage value for custom damage handling, only last returned value will be considered by the engine.

EHs that do not return value can be safely added after EHs that do return value.

* You can save the last event as timestamp ([diag_tickTime](diag_tickTime "diag tickTime")) onto the unit, as well as the current health of the unit/its selections, with [setVariable](setVariable "setVariable") and query it on each "HandleDamage" event with [getVariable](getVariable "getVariable") to define a system how to handle the "HandleDamage" event.
* "HandleDamage" will continue to trigger even if the unit is already dead.
* "HandleDamage" is persistent. If you add it to the [player](player "player") object, it will continue to exist after player respawned.
* "HandleDamage" can trigger "twice" per damage event. Once for direct damage, once for indirect damage (explosive damage). This can happen even in the same frame, but is unlikely.
* Use [setMissionOptions](setMissionOptions "setMissionOptions") to filter out no damage calls or fake head hit.

Additional [Celery's explanation (Updated by ShadowRanger for Arma 3)](https://forums.bistudio.com/forums/topic/205515-handledamage-event-handler-explained/).

[this](Magic_Variables#this_2) <addEventHandler> ["HandleDamage", {
<params> ["_unit", "_selection", "_damage", "_source", "_projectile", "_hitPartIndex", "_instigator", "_hitPoint", "_directHit", "_context"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* selection: [String](String "String") - name of the selection where the unit was damaged.
  + "" for overall structural damage
  + "?" for unknown selections
* damage: [Number](Number "Number") - resulting level of damage for the selection
* source: [Object](Object "Object") - the source unit that caused the damage
* projectile: [String](String "String") - classname of the projectile that caused inflicted the damage. ("" for unknown, such as fall damage)
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50") hitPartIndex: [Number](Number "Number") - hit part index of the hit point, -1 otherwise
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") instigator: [Object](Object "Object") - person who pulled the trigger
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68") hitPoint: [String](String "String") - hit point Cfg name
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") directHit: [Boolean](Boolean "Boolean") - [true](true "true") for direct projectile damage, [false](false "false") for explosion splash damage and all other kinds of damage like fall damage, fire damage, collision damage, etc.
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.16") [2.16](offline_stub "Category:Introduced with Arma 3 version 2.16") context: [Number](Number "Number") - some additional context for the event:

0 : TotalDamage - total damage adjusted before iteration through hitpoints
  
1 : HitPoint - some hit point processed during iteration
  
2 : LastHitPoint - the last hitpoint from iteration is processed
  
3 : FakeHeadHit - head hit that is added/adjusted
  
4 : TotalDamageBeforeBleeding - total damage is adjusted before calculating bleeding

ⓘ

Between an unknown version (confirmed in Arma 3 v1.70) until v1.78 HandleDamage event triggered for every selection of a vehicle, no matter if the section was damaged or not.

### HandleHeal

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when unit starts healing process (player using heal action on self or other unit, scripted [action](action "action") or AI heals after being ordered or on its own).
This event handler must be added to the 'injured' (could be added to Init field in editor) and in multiplayer will trigger only on PC where 'healer' is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting"). If code returns anything but [true](true "true"), engine side healing follows, otherwise healing is aborted.

⚠

When AI unit is ordered (or acts at own accord) to heal at a medical vehicle and the event handler returns [true](true "true"), the healing is canceled but AI will try again and again and again. The event handler in this case will fire every second until AI unit is healed by other means.

**NOTE**: This Event Handler was broken before Arma 3 v2.18.

[this](Magic_Variables#this_2) <addEventHandler> ["HandleHeal", {
[_this](Magic_Variables#this) <spawn> {
<params> ["_injured", "_healer", "_isMedic", "_atVehicle", "_action"];
<private> _damage [=](a___b) <damage> _injured;
<if> (_injured [==](a____b) _healer) <then>
{
<waitUntil> { <damage> _injured [!=](a____b) _damage };
<if> (<damage> _injured [<](a_less_b) _damage) <then>
{
_injured <setDamage> 0;
};
};
};
}];

[this](Magic_Variables#this_2) <addEventHandler> ["HandleHeal", {
<params> ["_injured", "_healer", "_isMedic", "_atVehicle", "_action"];
}];

* injured: [Object](Object "Object") - unit EH is attached to
* healer: [Object](Object "Object") - unit that does the healing (could be the same unit as 'injured')
* isMedic: [Boolean](Boolean "Boolean") - true when healer is 'Medic'
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") atVehicle: [Object](Object "Object") - when healing at medical vehicle, this is the vehicle
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") action: [String](String "String") - the action that triggered the event handler, for example "SoldierHealSelf"

### HandleIdentity

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered whenever an entity is created. Can be used in scripts if EH is added immediately after unit is created in [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler").
Doesn't trigger for editor placed units. Does not work in Multiplayer. If EH scope returns [true](true "true"), the default engine identity application is overridden.

bob [=](a___b) <group> <player> <createUnit> [<typeOf> <player>, <position> <player>, [], 0, "NONE"];
bob <addEventHandler> ["HandleIdentity", {
<params> ["_unit"];
<hint> <str> _unit;
}];

* unit: [Object](Object "Object") - object the event handler is assigned to

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

### HandleRating

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when engine adds rating to overall rating of the unit, usually after a kill or a friendly kill.
If EH code returns [Number](Number "Number"), this will override default engine behaviour and the resulting value added will be the one returned by EH code.

[this](Magic_Variables#this_2) <addEventHandler> ["HandleRating", {
<params> ["_unit", "_rating"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* rating: [Number](Number "Number") - rating to be added

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

### HandleScore

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when engine adds score to overall score of the unit, usually after a kill.
If the EH code returns [Nothing](Nothing "Nothing") or [true](true "true"), the default engine scoreboard update (score, vehicle kills, infantry kills, etc) is applied, if it returns [false](false "false"), the engine update is cancelled. To add or modify score, use [addScore](addScore "addScore") and [addScoreSide](addScoreSide "addScoreSide") commands.
For remote units like players, the event does not persist after respawn, and must be re-added to the new unit.  
**Note:** MP only.

[this](Magic_Variables#this_2) <addEventHandler> ["HandleScore", {
<params> ["_unit", "_object", "_score"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* object: [Object](Object "Object") - object for which score was awarded
* score: [Number](Number "Number") - score to be added

### Hit

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the unit is hit/damaged.

Is *not* always triggered when unit is killed by a hit.  
Most of the time only the [killed](#Killed) event handler is triggered when a unit dies from a hit.  
The hit EH will not necessarily fire if only minor damage occurred (e.g. firing a bullet at a tank), even though the damage increased.  
Does not fire when a unit is set to allowDamage false.

[this](Magic_Variables#this_2) <addEventHandler> ["Hit", {
<params> ["_unit", "_source", "_damage", "_instigator"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* source: [Object](Object "Object") - object that caused the damage – contains *unit* in case of collisions
* damage: [Number](Number "Number") - level of damage caused by the hit
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") instigator: [Object](Object "Object") - person who pulled the trigger

### HitPart (Entity)

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the object it was added to gets damaged.
It returns the position and component that was hit on the object within a nested array, this is because the model may have more than one selection name for the hit component (i.e. a single piece of geometry can be simultaneously part of multiple, overlapping named selections).

While you can add "HitPart" handler to a remote unit, the respective [addEventHandler](addEventHandler "addEventHandler") command must be executed on the shooter's PC and will only fire on shooter's PC as well.
The event will not fire if the shooter is not local, even if the target itself is local.
Additionally, if the unit gets damaged by any means other than ammunition or explosions, such as fall damage and burning, "HitPart" will not fire.
Because of this, this event handler is most suitable for when the shooter needs feedback on his shooting, such as target practicing or hitmarker creation.

This EH returns an array of arrays. Each sub-array contains data for the part that was hit as usually multiple parts are hit at the same time (see [HitPart Sample](HitPart_Sample "HitPart Sample")). The structure of the sub-arrays is listed below.

[this](Magic_Variables#this_2) <addEventHandler> ["HitPart", {
{
[_x](Magic_Variables#x) <params> [
"_target", "_shooter", "_projectile", "_position", "_velocity",
"_selection", "_ammo", "_vector", "_radius", "_surfaceType",
"_isDirect", "_instigator"
];
} <forEach> [_this](Magic_Variables#this);
}];

* target: [Object](Object "Object") - object that was damaged
* shooter: [Object](Object "Object") - Unit or vehicle that inflicted the damage. If injured by a vehicle collision, the target itself is returned, or [objNull](objNull "objNull") in case of explosions. In case of explosives that were planted by someone (e.g. satchel charges), that unit is returned.
* projectile: [Object](Object "Object") - object that was fired
* position: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position") - position the bullet impacted
* velocity: [Vector3D](Vector3D "Vector3D") - 3D speed at which the bullet impacted
* selection: [Array](Array "Array") - array of [Strings](String "String") with named selection of the object that were hit, in the FireGeometry LOD
* ammo:
  + [Array](Array "Array") in format [hitValue, indirectHitValue, indirectHitRange, explosiveDamage, ammoClassName] - If the damage was directly or indirectly inflicted by a projectile. Hit and damage values are derived from the projectile's [CfgAmmo](CfgAmmo_Config_Reference "CfgAmmo Config Reference") class, and do not match the actual damage inflicted, which is usually lower due to armor and other factors.
  + [Array](Array "Array") in format [impulseValue, 0, 0, 0] - if the damage was inflicted by a vehicle collision
* vector: [Vector3D](Vector3D "Vector3D") - Vector that is orthogonal (perpendicular) to the surface struck. For example, if a wall was hit, the vector would be pointing out of the wall at a 90 degree angle.
* radius: [Number](Number "Number") - radius (size) of component hit
* surfaceType: [String](String "String") - surface type struck
* isDirect: [Boolean](Boolean "Boolean") - [true](true "true") if object was directly hit, [false](false "false") if it was hit by indirect / splash damage
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") instigator: [Object](Object "Object") - shot instigator

ⓘ

See [HitPart (Projectile)](#HitPart_(Projectile)) for a similar event handler that is attached to the projectile instead of the entity.

ⓘ

This event does not fire when miniscule explosive damage is dealt to the target entity, but the [Explosion](#Explosion) event will still fire.

### IncomingMissile

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a unit fires a missile or rocket at the target. For projectiles fired by players this EH only triggers for guided missiles that have locked onto the target.

[this](Magic_Variables#this_2) <addEventHandler> ["IncomingMissile", {
<params> ["_target", "_ammo", "_vehicle", "_instigator", "_missile"];
}];

* target: [Object](Object "Object") - object the event handler is assigned to
* ammo: [String](String "String") - ammo type that was fired on the target
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42") vehicle: [Object](Object "Object") - vehicle that fired the weapon. In case of soldier, unit is returned
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") instigator: [Object](Object "Object") - person who pulled the trigger
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") missile: [Object](Object "Object") - the incoming missile

### Init (Entity)

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered whenever an entity is created. Cannot be used in scripts, only inside class Eventhandlers in config.

⚠

It is recommended to use the [PostInit](#PostInit) event handler instead of this one when setting entity textures ([setObjectTexture](setObjectTexture "setObjectTexture"), [BIS_fnc_initVehicle](BIS_fnc_initVehicle "BIS fnc initVehicle") etc) to avoid networking issues.

e.g:

```
init = "params ['_entity'];";
```

<params> ["_entity"];

* entity: [Object](Object "Object") - object the event handler is assigned to

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")

### InventoryClosed

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the unit closes inventory. Said unit can be non-local when adding the EH, but **must** be local for the EH to trigger.

[this](Magic_Variables#this_2) <addEventHandler> ["InventoryClosed", {
<params> ["_unit", "_container"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* container: [Object](Object "Object") - connected container or weaponholder

// Delete dropped items when inventory closed
<player> <addEventHandler> ["InventoryClosed", {
<params> ["_unit", "_container"];
<if> (_container <isKindOf> "WeaponHolder") <then>
{
<deleteVehicle> _container;
};
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")

### InventoryOpened

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when unit opens inventory. Said unit can be non-local when adding the EH, but **must** be local for the EH to trigger. End EH main scope with [true](true "true") to override the opening of the inventory in case you wish to handle it yourself:

// Create and open an ammo box when "Inventory" button is pressed
<player> <addEventHandler> ["InventoryOpened", {
<player> <removeAllEventHandlers> "InventoryOpened";
_box [=](a___b) "Box_NATO_Ammo_F" <createVehicle> [0,0,0];
_box <setPosASL> (<player> <modelToWorldVisualWorld> [0,1.5,0.5]);
<player> <action> ["Gear", _box];
<true>; // <-- inventory override
}];

To return all nearby containers use [nearSupplies](nearSupplies "nearSupplies") command.

[this](Magic_Variables#this_2) <addEventHandler> ["InventoryOpened", {
<params> ["_unit", "_primaryContainer", "_secondaryContainer"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* primaryContainer: [Object](Object "Object") - connected container or weaponholder
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") secondaryContainer: [Object](Object "Object") - second connected container or weaponholder or [objNull](objNull "objNull")

### Killed

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the unit is killed.

[this](Magic_Variables#this_2) <addEventHandler> ["Killed", {
<params> ["_unit", "_killer", "_instigator", "_useEffects"];
}];

* unit: [Object](Object "Object") - the object the event handler is assigned to
* killer: [Object](Object "Object") - the object that killed the unit. Contains the unit itself in case of collisions.
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") instigator: [Object](Object "Object") - the person who pulled the trigger
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68") useEffects: [Boolean](Boolean "Boolean") - same as *useEffects* in [setDamage](setDamage "setDamage") alt syntax

### LandedStopped

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when an AI pilot would get out usually. Not executed for player.

[this](Magic_Variables#this_2) <addEventHandler> ["LandedStopped", {
<params> ["_plane", "_airportID", "_airportObject"];
}];

* plane: [Object](Object "Object") - object the event handler is assigned to
* airportID: [Number](Number "Number") - ID of the airport (-1 for anything else)
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") airportObject: [Object](Object "Object") - airport object in the event of a [Dynamic Airport](Arma_3__Dynamic_Airport_Configuration "Arma 3: Dynamic Airport Configuration"), otherwise [objNull](objNull "objNull")

### LandedTouchDown

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a plane (AI or player) touches the ground.

[this](Magic_Variables#this_2) <addEventHandler> ["LandedTouchDown", {
<params> ["_plane", "_airportID", "_airportObject"];
}];

* plane: [Object](Object "Object") - object the event handler is assigned to
* airportID: [Number](Number "Number") - ID of the airport (-1 for anything else)
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") airportObject: [Object](Object "Object") - airport object in the event of a [Dynamic Airport](Arma_3__Dynamic_Airport_Configuration "Arma 3: Dynamic Airport Configuration"), otherwise [objNull](objNull "objNull")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

### Landing

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when an AI pilot (or auto-pilot) is preparing for landing. The exact moment of triggering coincides with lowering of the gear ("Gear" EH)

[this](Magic_Variables#this_2) <addEventHandler> ["Landing", {
<params> ["_plane", "_airportID", "_isCarrier"];
}];

* plane: [Object](Object "Object") - object the event handler is assigned to
* airportID: [Number](Number "Number") or [Object](Object "Object") - ID of the airport or aircraft carrier object
* isCarrier: [Boolean](Boolean "Boolean") - true if landing on aircraft carrier

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

### LandingCanceled

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when AI pilot landing is cancelled (for example new order received to land elsewhere).
The exact moment of triggering coincides with retracting of the gear ("Gear" EH).  
**Note**: Does not trigger if player switches off auto-pilot. Canceled is spelled with one L

[this](Magic_Variables#this_2) <addEventHandler> ["LandingCanceled", {
<params> ["_plane", "_airportID", "_isCarrier"];
}];

* plane: [Object](Object "Object") - object the event handler is assigned to
* airportID: [Number](Number "Number") or [Object](Object "Object") - ID of the airport or aircraft carrier object (-1 no airport)
* isCarrier: [Boolean](Boolean "Boolean") - [true](true "true") if landing on aircraft carrier

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### LeaningChanged

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a soldier leaning factor is changed between -1 (extreme left), 0 (not leaning) and 1 (extreme right)

[this](Magic_Variables#this_2) <addEventHandler> ["LeaningChanged", {
<params> ["_unit", "_newLeaning", "_oldLeaning"];
}];

* unit: [Object](Object "Object") - soldier
* newLeaning: [Number](Number "Number") from -1 to 1
* oldLeaning: [Number](Number "Number") from -1 to 1

### Local (Entity)

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when locality of object in MP is changed. The event handler only triggers on the computers that are directly involved in change of locality.
So if EH is added to every computer on network, it will only trigger on 2 computers, on the computer that receives ownership of the object (new owner), in which case [_this](Magic_Variables#this "Magic Variables") [select](select "select") 1 will be [true](true "true"),
and on the computer from which ownership is transferred (old owner), in which case [_this](Magic_Variables#this "Magic Variables") [select](select "select") 1 will be [false](false "false").

[this](Magic_Variables#this_2) <addEventHandler> ["Local", {
<params> ["_entity", "_isLocal"];
}];

* entity: [Object](Object "Object") - the object that changed locality
* isLocal: [Boolean](Boolean "Boolean") - if the object is local on given computer

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### MagazineReloading

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a magazine is removed from a weapon manually or via script. Does NOT trigger on [Reloaded](#Reloaded) event.

[this](Magic_Variables#this_2) <addEventHandler> ["MagazineReloading", {
<params> ["_unit", "_weapon", "_muzzle", "_magazine", "_magazineClass", "_ammoCount", "_magazineID", "_magazineCreator"];
}];

* unit: [Object](Object "Object") - unit or vehicle to which EH is assigned
* weapon: [String](String "String") - weapon that got unloaded
* muzzle: [String](String "String") - weapon's muzzle that got unloaded
* magazine: [Array](Array "Array") - magazine info in format [magazineClass, ammoCount, magazineID, magazineCreator], where:
  + magazineClass: [String](String "String") - class name of the magazine
  + ammoCount: [Number](Number "Number") - amount of ammo in magazine
  + magazineID: [Number](Number "Number") - global magazine id
  + magazineCreator: [Number](Number "Number") - owner of the magazine creator

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### MagazineUnloaded

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a magazine is removed from a weapon manually or via script. Does NOT trigger on [Reloaded](#Reloaded) event.

[this](Magic_Variables#this_2) <addEventHandler> ["MagazineUnloaded", {
<params> ["_unit", "_weapon", "_muzzle", "_magazine", "_magazineClass", "_ammoCount", "_magazineID", "_magazineCreator"];
}];

* unit: [Object](Object "Object") - unit or vehicle to which EH is assigned
* weapon: [String](String "String") - weapon that got unloaded
* muzzle: [String](String "String") - weapon's muzzle that got unloaded
* magazine: [Array](Array "Array") - magazine info in format [magazineClass, ammoCount, magazineID, magazineCreator], where:
  + magazineClass: [String](String "String") - class name of the magazine
  + ammoCount: [Number](Number "Number") - amount of ammo in magazine
  + magazineID: [Number](Number "Number") - global magazine id
  + magazineCreator: [Number](Number "Number") - owner of the magazine creator

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

### OpticsModeChanged

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers everytime a local unit changes optic mode. This could be either through the [setOpticsMode](setOpticsMode "setOpticsMode") command or by the player switching to the next optic mode using e.g `NUM /` or `Ctrl` + ![Right Mouse Button](/wikidata/images/thumb/8/84/mouse-button-right.png/32px-mouse-button-right.png "Right Mouse Button").

[this](Magic_Variables#this_2) <addEventHandler> ["OpticsModeChanged", {
<params> ["_unit", "_opticsClass", "_newMode", "_oldMode", "_isADS"];
}];

* unit: [Object](Object "Object") - the unit
* opticsClass: [String](String "String")
* newMode: [String](String "String")
* oldMode: [String](String "String")
* isADS: [Boolean](Boolean "Boolean") - if the new view is GUNNER

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

### OpticsSwitch

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers at the start of the camera transition from GUNNER to INTERNAL/EXTERNAL and vice-versa.
So anytime the right mouse button is pressed and there is a GUNNER view available or are currently in it, this triggers.
Works in vehicles and FFV as well. See also [cameraView](cameraView "cameraView").

[this](Magic_Variables#this_2) <addEventHandler> ["OpticsSwitch", {
<params> ["_unit", "_isADS"];
}];

* unit: [Object](Object "Object") - the unit
* isADS: [Boolean](Boolean "Boolean") - if the new view is GUNNER

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")

### PathCalculated

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a path has been calculated for the unit. Works for both agents and normal AI units.   
Note that paths to far destinations are typically calculated in segments.
When the unit completes a segment, a new path is calculated and this is continued until the unit reaches its destination.

[this](Magic_Variables#this_2) <addEventHandler> ["PathCalculated", {
<params> ["_unit", "_path"];
}];

* unit: [Object](Object "Object") - the unit/agent for which the path was calculated
* path: [Array](Array "Array") - the array of positions representing the path (PositionASL)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

### PeriscopeElevationChanged

Fires every frame during periscope elevation animation.

[this](Magic_Variables#this_2) <addEventHandler> ["PeriscopeElevationChanged", {
<params> ["_vehicle", "_turret", "_elevation", "_direction", "_userIsBlocked"];
}];

* vehicle: [Object](Object "Object") - the vehicle this EH is assigned to
* turret: [Array](Array "Array") - the turret which periscope is changing elevation
* elevation: [Number](Number "Number") - current periscope elevation (changes with each simulation). See also [periscopeElevation](periscopeElevation "periscopeElevation"), [elevatePeriscope](elevatePeriscope "elevatePeriscope")
* direction: [Number](Number "Number") - 1: moves up, 0: stopped, -1: moves down; when direction returns 0, this also means the event handler fired for the last time for this elevation.
* userIsBlocked: [Boolean](Boolean "Boolean") - whether or not the user ability to override is blocked. See also [periscopeElevation](periscopeElevation "periscopeElevation"), [elevatePeriscope](elevatePeriscope "elevatePeriscope")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### PostInit

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered whenever an entity is created and initialized. Cannot be used in scripts, only inside class Eventhandlers in config.

⚠

It is recommended to use this event handler instead of the [Init](#Init) one when setting entity textures ([setObjectTexture](setObjectTexture "setObjectTexture"), [BIS_fnc_initVehicle](BIS_fnc_initVehicle "BIS fnc initVehicle") etc) to avoid networking issues.

e.g:

```
postInit = "params ['_entity'];";
```

```
postinit = "params ['_entity']; if (local _entity) then { [_entity, '', [], false] call BIS_fnc_initVehicle };";
```

<params> ["_entity"];

* entity: [Object](Object "Object") - object the event handler is assigned to

### PostReset

**Obsolete** - triggers after PP effects have been reset by the engine.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.56") [0.56](offline_stub "Category:Introduced with Arma 3 version 0.56")

### Put

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a unit puts an item in a container.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") This event handler can be added to a container.

[this](Magic_Variables#this_2) <addEventHandler> ["Put", {
<params> ["_unit", "_container", "_item"];
}];

* unit: [Object](Object "Object") - unit who put the item in the container
* container: [Object](Object "Object") - the container into which the item was placed (vehicle, box, etc.)
* item: [String](String "String") - the class name of the moved item

ⓘ

This EH could also trigger when unit replaces magazine in weapon with another magazine from unit containers (uniform, vest, backpack) during reload.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

### PylonChanged

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when an aircraft's pylon changes magazine type:

<vehicle> <player> <addEventHandler> ["PylonChanged", {
<params> ["_vehicle", "_pylonIndex", "_oldMagazine", "_newMagazine"];
}];

* vehicle: [Object](Object "Object")
* pylonIndex: [Number](Number "Number")
* oldMagazine: [String](String "String")
* newMagazine: [String](String "String")

⚠

This event generally triggers **twice** for a swap, first unload then load, e.g:

// [myVehicle, 1, "oldMagClass", ""]
// [myVehicle, 1, "", "newMagClass"]

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

### Reloaded

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a weapon is reloaded with a new magazine. For more information see: [Reloaded](Arma_3__Event_Handlers_Reloaded "Arma 3: Event Handlers/Reloaded")

[this](Magic_Variables#this_2) <addEventHandler> ["Reloaded", {
<params> ["_unit", "_weapon", "_muzzle", "_newMagazine", "_oldMagazine"];
}];

* unit: [Object](Object "Object") - unit or vehicle to which EH is assigned
* weapon: [String](String "String") - weapon that got reloaded
* muzzle: [String](String "String") - weapon's muzzle that got reloaded
* newMagazine: [Array](Array "Array") - new magazine info
* oldMagazine: [Array](Array "Array") or [Nothing](Nothing "Nothing") - old magazine info

### Respawn

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a unit respawns.

[this](Magic_Variables#this_2) <addEventHandler> ["Respawn", {
<params> ["_unit", "_corpse"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* corpse: [Object](Object "Object") - object the event handler was assigned to, aka the corpse/unit player was previously controlling

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

### RopeAttach

Triggered when a rope is attached to an object.  
In the case of sling loading, this event handler must be assigned to the helicopter and will trigger for each attached rope.

[this](Magic_Variables#this_2) <addEventHandler> ["RopeAttach", {
<params> ["_object1", "_rope", "_object2"];
}];

* object1: [Object](Object "Object") - object to which the event handler is assigned.
* rope: [Object](Object "Object") - the rope being attached between object 1 and object 2.
* object2: [Object](Object "Object") - the object that is being attached to object 1 via rope.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

### RopeBreak

Triggered when a rope is detached from an object.  
In the case of sling loading, this event handler must be assigned to the helicopter and will trigger for each detached rope.

[this](Magic_Variables#this_2) <addEventHandler> ["RopeBreak", {
<params> ["_object1", "_rope", "_object2"];
}];

* object1: [Object](Object "Object") - object to which the event handler is assigned.
* rope: [Object](Object "Object") - the rope that connected object 1 and object 2.
* object2: [Object](Object "Object") - the object that was connected to object 1 with a rope.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

### SeatSwitched

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when unit changes seat within vehicle. EH returns both units switching seats.
If switching seats with an empty seat, one of the returned units will be [objNull](objNull "objNull").
The new position can be obtained with [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole").
This EH must be assigned to a vehicle.

[this](Magic_Variables#this_2) <addEventHandler> ["SeatSwitched", {
<params> ["_vehicle", "_unit1", "_unit2"];
}];

* vehicle: [Object](Object "Object") - vehicle to which the event handler is assigned.
* unit1: [Object](Object "Object") - unit switching seat.
* unit2: [Object](Object "Object") - unit switching seat.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

### SeatSwitchedMan

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when unit changes seat within vehicle. EH returns both units switching seats.
If switching seats with an empty seat, one of the returned units will be [objNull](objNull "objNull").
The new position can be obtained with [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole") <unit>. This EH must be assigned to a unit and not a vehicle.
This EH is persistent and will be transferred to the new unit after respawn, but only if it was assigned where unit was local.

[this](Magic_Variables#this_2) <addEventHandler> ["SeatSwitchedMan", {
<params> ["_unit1", "_unit2", "_vehicle"];
}];

* unit1: [Object](Object "Object") - unit switching seat.
* unit2: [Object](Object "Object") - unit with which unit1 is switching seat.
* vehicle: [Object](Object "Object") - vehicle where switching seats is taking place.

### SelectedActionChanged

RTM helicopter user action event

[this](Magic_Variables#this_2) <addEventHandler> ["SelectedActionChanged", {
<params> ["_caller", "_target", "_enumNumber", "_actionId"];
}];

⚠

Limited or non-existent functionality.

### SelectedActionPerformed

RTM helicopter user action event

[this](Magic_Variables#this_2) <addEventHandler> ["SelectedActionPerformed", {
<params> ["_caller", "_target", "_enumNumber", "_actionId"];
}];

⚠

Limited or non-existent functionality.

### SelectedRotorLibActionChanged

RTM helicopter user action event

[this](Magic_Variables#this_2) <addEventHandler> ["SelectedRotorLibActionChanged", {
<params> ["_caller", "_target", "_enumNumber", "_actionId"];
}];

⚠

Limited or non-existent functionality.

### SelectedRotorLibActionPerformed

RTM helicopter user action event

[this](Magic_Variables#this_2) <addEventHandler> ["SelectedRotorLibActionPerformed", {
<params> ["_caller", "_target", "_enumNumber", "_actionId"];
}];

⚠

Works only for key press combination `RCtrl` + `W`, which is the binding for helicopter wheels brakes.

It fires with or without Advanced Flight Model enabled. The enum number returned is 4 and 5, probably because the enum is structured like this:

* 0: HelicopterAutoTrimOn
* 1: HelicopterAutoTrimOff
* 2: HelicopterTrimOn
* 3: HelicopterTrimOff
* 4: WheelsBrakeOn
* 5: WheelsBrakeOff

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### SlotItemChanged

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when any of the following slots get assigned or unassigned: *Items* - Map, GPS, Radio, Watch, Compass, Helmet, Goggles, NVG; *Weapon* - Binoculars; *Containers* - Uniform, Vest, Backpack.

[this](Magic_Variables#this_2) <addEventHandler> ["SlotItemChanged", {
<params> ["_unit", "_name", "_slot", "_assigned", "_weapon"];
}];

* unit: [Object](Object "Object") - unit EH assigned to.
* name: [String](String "String") - name of the item/weapon/container (see [getSlotItemName](getSlotItemName "getSlotItemName")).
* slot: [Number](Number "Number") - slot id (see [getSlotItemName](getSlotItemName "getSlotItemName")).
* assigned: [Boolean](Boolean "Boolean") - [true](true "true") assign action, [false](false "false") unassign action.
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") weapon: [String](String "String") - name of weapon in event that slot changed is a weapon attachment slot

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.56") [0.56](offline_stub "Category:Introduced with Arma 3 version 0.56")

### SoundPlayed

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when player is making noises when injured or fatigued for example. The number param passed to the EH code points to the sound origin:

1. Breath
2. Breath Injured
3. Breath Scuba
4. Injured
5. Pulsation
6. Hit Scream
7. Burning
8. Drowning
9. Drown
10. Gasping
11. Stabilizing
12. Healing
13. Healing With Medikit
14. Recovered
15. Breath Held

[this](Magic_Variables#this_2) <addEventHandler> ["SoundPlayed", {
<params> ["_unit", "_soundID"];
}];

* unit: [Object](Object "Object") - unit to which the event handler is assigned
* soundID: [Number](Number "Number") - sound origin

ⓘ

Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") returning a [Number](Number "Number") from last added EH in range from 0 to 5 will alter the volume of played sound from mute to max volume.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### Suppressed

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when enemy projectile is passing by closer than defined suppression radius ammo value in config.
Can be made to trigger for the same side if the side is set as enemy to itself (with [setFriend](setFriend "setFriend")). For more information see [Arma 3: Suppression](Arma_3__Suppression "Arma 3: Suppression").

[this](Magic_Variables#this_2) <addEventHandler> ["Suppressed", {
<params> ["_unit", "_distance", "_shooter", "_instigator", "_ammoObject", "_ammoClassName", "_ammoConfig"];
}];

* unit: [Object](Object "Object") - unit to which the event is assigned
* distance: [Number](Number "Number") - distance of the projectile pass-by
* shooter: [Object](Object "Object") - who (or what) fired - vehicle or drone
* instigator: [Object](Object "Object") - who pressed the trigger. Instigator is different from the shooter when player is operator of UAV for example
* ammoObject: [Object](Object "Object") - the ammunition itself
* ammoClassName: [String](String "String") - the ammunition's classname
* ammoConfig: [Config](Config "Config") - the ammunition's [CfgAmmo](CfgAmmo_Config_Reference "CfgAmmo Config Reference") config path

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.56") [0.56](offline_stub "Category:Introduced with Arma 3 version 0.56")

### Take

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a unit takes an item from a container.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") This event handler can be added to a container.

[this](Magic_Variables#this_2) <addEventHandler> ["Take", {
<params> ["_unit", "_container", "_item"];
}];

* unit: [Object](Object "Object") - unit who took the item from the container
* container: [Object](Object "Object") - the container from which the item was taken (vehicle, box, etc.)
* item: [String](String "String") - the class name of the taken item

ⓘ

This EH could also trigger when unit replaces magazine in weapon with another magazine from unit containers (uniform, vest, backpack) during reload.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

### TaskSetAsCurrent

Triggers when player's current task changes

[this](Magic_Variables#this_2) <addEventHandler> ["TaskSetAsCurrent", {
<params> ["_unit", "_task"];
}];

* unit: [Object](Object "Object") - the player to whom the event handler is assigned
* task: [Task](Task "Task") - the new current task

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

### TurnIn

Triggers when member of crew in a vehicle uses Turn In [action](action "action")

[this](Magic_Variables#this_2) <addEventHandler> ["TurnIn", {
<params> ["_vehicle", "_unit", "_turret"];
}];

* vehicle: [Object](Object "Object") - the vehicle the event handler is assigned to
* unit: [Object](Object "Object") - the unit performing the Turn In action
* turret: [Array](Array "Array") - turret path

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

### TurnOut

Triggers when member of crew in a vehicle uses Turn Out [action](action "action")

[this](Magic_Variables#this_2) <addEventHandler> ["TurnOut", {
<params> ["_vehicle", "_unit", "_turret"];
}];

* vehicle: [Object](Object "Object") - the vehicle the event handler is assigned to
* unit: [Object](Object "Object") - the unit performing the Turn Out action
* turret: [Array](Array "Array") - turret path

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

### VisionModeChanged

Triggers when the assigned vehicle/unit's vision mode has changed.

<player> <addEventHandler> ["VisionModeChanged", {
<params> ["_person", "_visionMode", "_TIindex", "_visionModePrev", "_TIindexPrev", "_vehicle", "_turret"];
}];

* person: [Object](Object "Object") - unit for whom the vision mode changes
* visionMode: [Number](Number "Number") - [vision mode index](currentVisionMode "currentVisionMode")
* TIindex: [Number](Number "Number") - [thermal vision mode index](setCamUseTI "setCamUseTI"); will return -1 when *visionMode* is not 2
* visionModePrev: [Number](Number "Number") - last vision mode
* TIindexPrev: [Number](Number "Number") - last TI mode; will return -1 when *visionModePrev* is not 2
* vehicle: [Object](Object "Object") - if unit is in a vehicle or controlling a UAV, this will be the vehicle
* turret: [Array](Array "Array") - turret path to the turret occupied by the unit, or [] if not on turret

### WeaponAssembled

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a weapon gets assembled. EH must be attached to the unit and not the weapon.

[this](Magic_Variables#this_2) <addEventHandler> ["WeaponAssembled", {
<params> ["_unit", "_weapon", "_primaryBag", "_secondaryBag"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* weapon: [Object](Object "Object") - object of the assembled weapon
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") primaryBag: [Object](Object "Object") - primary bag (just before it is deleted)
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") secondaryBag: [Object](Object "Object") - secondary bag (just before it is deleted)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### WeaponChanged

Fires on weapon switch and firemode switch. Does not fire for player units inside vehicles (but does fire for vehicles with players in them).  
The locality is unknown, but it is known that this EH behaves like [currentWeapon](currentWeapon "currentWeapon"), [currentWeaponMode](currentWeaponMode "currentWeaponMode") and [currentMuzzle](currentMuzzle "currentMuzzle") in terms of locality.  
[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") Fires for "Throw" muzzle changes too.

[this](Magic_Variables#this_2) <addEventHandler> ["WeaponChanged", {
<params> ["_object", "_oldWeapon", "_newWeapon", "_oldMode", "_newMode", "_oldMuzzle", "_newMuzzle", "_turretIndex"];
}];

* object: [Object](Object "Object") - the unit or vehicle the event handler is assigned to
* oldWeapon: [String](String "String") - the class name of the previous weapon
* newWeapon: [String](String "String") - the class name of the new weapon (same as [currentWeapon](currentWeapon "currentWeapon"))
* oldMode: [String](String "String") - the previous weapon mode
* newMode: [String](String "String") - the new weapon mode (same as [currentWeaponMode](currentWeaponMode "currentWeaponMode"))
* oldMuzzle: [String](String "String") - the previous weapon muzzle
* newMuzzle: [String](String "String") - the new weapon muzzle (same as [currentMuzzle](currentMuzzle "currentMuzzle"))
* turretIndex: [Array](Array "Array") format [Turret Path](Turret_Path "Turret Path") - the turret path, or empty array if object is not a transport vehicle

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.44") [1.44](offline_stub "Category:Introduced with Arma 3 version 1.44")

### WeaponDeployed

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when the deployed state of a weapon or bipod changes.  
**Note:** A weapon cannot be rested and deployed at the same time.

[this](Magic_Variables#this_2) <addEventHandler> ["WeaponDeployed", {
<params> ["_unit", "_isDeployed"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* isDeployed: [Boolean](Boolean "Boolean") - true if deployed

### WeaponDisassembled

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when a weapon gets disassembled. EH must be attached to the unit and not the weapon.  
**Note:** As of Arma 3 v1.32, this event does not fire if the weapon is not local.

[this](Magic_Variables#this_2) <addEventHandler> ["WeaponDisassembled", {
<params> ["_unit", "_primaryBag", "_secondaryBag", "_weapon"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* primaryBag: [Object](Object "Object") - first backpack object which was weapon disassembled into
* secondaryBag: [Object](Object "Object") - second backpack object which was weapon disassembled into
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") weapon: [Object](Object "Object") - disassembled weapon (just before it is moved out of the world)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.44") [1.44](offline_stub "Category:Introduced with Arma 3 version 1.44")

### WeaponRested

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggers when weapon rested state changes (weapon near a surface that can provide weapon support).  
**Note:** A weapon cannot be rested and deployed at the same time.

[this](Magic_Variables#this_2) <addEventHandler> ["WeaponRested", {
<params> ["_unit", "_isRested"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* isRested: [Boolean](Boolean "Boolean") - true if rested

## Multiplayer Event Handlers

Global object event handler, executed on every connected machine.

Commands:

* [addMPEventHandler](addMPEventHandler "addMPEventHandler")
* [removeMPEventHandler](removeMPEventHandler "removeMPEventHandler")
* [removeAllMPEventHandlers](removeAllMPEventHandlers "removeAllMPEventHandlers")

⚠

A Multiplayer Event Handler is **not** saved in a save file and therefore will not be restored on load - use it accordingly.

### MPHit

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the unit is hit/damaged. EH can be added on any machine and EH code will trigger globally on every connected client and server.
This EH is clever enough to be triggered globally only once even if added on all clients or a single client that is then disconnected, EH will still trigger globally only once.

Is *not* always triggered when unit is killed by a hit.
Most of the time only the [killed](#Killed) event handler is triggered when a unit dies from a hit.
The hit EH will not necessarily fire if only minor damage occurred (e.g. firing a bullet at a tank), even though the damage increased.
Can also trigger several times for an explosion (direct and indirect damage). Does not fire when a unit is set to [allowDamage](allowDamage "allowDamage") [false](false "false").
However it will fire with "HandleDamage" EH added alongside stopping unit from taking damage (unit <addEventHandler> ["HandleDamage", { 0 }];.
Will not trigger once the unit is dead.

**Note:** call a function from the MPHit EH code space rather than defining the full code in there directly.
The reason is the code space will be transferred over network on each event activation - so keep the data as small as possible!

[this](Magic_Variables#this_2) <addMPEventHandler> ["MPHit", {
<params> ["_unit", "_causedBy", "_damage", "_instigator"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* causedBy: [Object](Object "Object") - object that caused the damage. Contains the unit itself in case of collisions.
* damage: [Number](Number "Number") - level of damage caused by the hit
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") instigator: [Object](Object "Object") - person who pulled the trigger

### MPKilled

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when the unit is killed. EH can be added on any machine and EH code will trigger globally **on every connected client and server**.
This EH has a safeguard measure so that even if it's added on all clients or a single client that is then disconnected, EH will still trigger globally only once per client.

[this](Magic_Variables#this_2) <addMPEventHandler> ["MPKilled", {
<params> ["_unit", "_killer", "_instigator", "_useEffects"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* killer: [Object](Object "Object") - object that killed the unit. Contains the unit itself in case of collisions
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") instigator: [Object](Object "Object") - person who pulled the trigger
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68") useEffects: [Boolean](Boolean "Boolean") - same as *useEffects* in [setDamage](setDamage "setDamage") alt syntax

### MPRespawn

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a unit, it is assigned to, respawns. This EH does not work as one would expect MP EH should work like.
It is only triggered on one machine where the unit it was assigned to is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting").
The only difference between **Respawn** and **MPRespawn** is that **MPRespawn** can be assigned from anywhere while **Respawn** requires the unit to be local.  
  
MPRespawn EH expects the EH code to return an array in [Position](Position "Position") format which will be used to place the respawned unit at the desired coordinates.  
For example: <player> <addMPEventHandler> ["MPRespawn", { [1234, 1234, 0] }]; will place player at [1234,1234,0] immediately on respawn.

[this](Magic_Variables#this_2) <addMPEventHandler> ["MPRespawn", {
<params> ["_unit", "_corpse"];
}];

* unit: [Object](Object "Object") - object the event handler is assigned to
* corpse: [Object](Object "Object") - object the event handler was assigned to, aka the corpse/unit player was previously controlling.

## Mission Event Handlers

Mission Event Handlers are specific EHs that are anchored to the running mission and automatically removed when mission is over.

Commands:

* [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler")
* [removeMissionEventHandler](removeMissionEventHandler "removeMissionEventHandler")

ⓘ

See [Arma 3: Mission Event Handlers](Arma_3__Mission_Event_Handlers "Arma 3: Mission Event Handlers").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

## Curator Event Handlers

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
[Arma 3: Curator](Arma_3__Curator "Arma 3: Curator") Event Handlers are also added with the [addEventHandler](addEventHandler "addEventHandler") command. They are executed only where the curator is local - on the machine that is in control of it.

⚠

These Event Handlers must be added to the curator object/module, **not** the player!

Commands:

* [addEventHandler](addEventHandler "addEventHandler")
* [removeEventHandler](removeEventHandler "removeEventHandler")
* [removeAllEventHandlers](removeAllEventHandlers "removeAllEventHandlers")

### CuratorFeedbackMessage

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when curator attempts invalid action in curator interface.

Each error has its own unique ID, recognized values are:
show errors list

* 003 - when trying to teleport camera outside of [curatorCameraArea](curatorCameraArea "curatorCameraArea")
* 101 - trying to place an object when placing is disabled using [setCuratorCoef](setCuratorCoef "setCuratorCoef") "place"
* 102 - trying to place an object which is too expensive (cost set in *curatorObjectRegistered* multiplied by [setCuratorCoef](setCuratorCoef "setCuratorCoef") "place" is larger than [curatorPoints](curatorPoints "curatorPoints"))
* 103 - trying to place an object outside of [curatorEditingArea](curatorEditingArea "curatorEditingArea")
* 104 - items of a placed composition were skipped / could not be placed (since Arma 3 v2.06)
* 201 - trying to place a waypoint when waypoint placing is disabled
* 202 - trying to place a waypoint which is too expensive (cost set by [setCuratorWaypointCost](setCuratorWaypointCost "setCuratorWaypointCost") multiplied by [setCuratorCoef](setCuratorCoef "setCuratorCoef") "place" is larger than [curatorPoints](curatorPoints "curatorPoints"))
* 206 - trying to place a waypoint when no AI unit is selected
* 301 - trying to move or rotate an entity when editing is disabled using [setCuratorCoef](setCuratorCoef "setCuratorCoef") "edit"
* 302 - trying to move or rotate an entity when it is too expensive (entity cost multiplied by [setCuratorCoef](setCuratorCoef "setCuratorCoef") "edit" is larger than [curatorPoints](curatorPoints "curatorPoints"))
* 303 - trying to move an entity outside of [curatorEditingArea](curatorEditingArea "curatorEditingArea")
* 304 - trying to move or rotate an entity which is outside of [curatorEditingArea](curatorEditingArea "curatorEditingArea")
* 307 - trying to move or rotate a player (players cannot be manipulated with)
* 401 - trying to delete an entity when deleting is disabled using [setCuratorCoef](setCuratorCoef "setCuratorCoef") "delete"
* 402 - trying to delete an entity which is too expensive (cost multiplied by [setCuratorCoef](setCuratorCoef "setCuratorCoef") "delete" is larger than [curatorPoints](curatorPoints "curatorPoints"))
* 404 - trying to delete an entity which is outside of [curatorEditingArea](curatorEditingArea "curatorEditingArea")
* 405 - trying to delete an entity which has [non-editable](curatorEditableObjects "curatorEditableObjects") crew in it
* 407 - trying to delete a player (players cannot be manipulated with)
* 501 - trying to destroy an object when destroying is disabled using [setCuratorCoef](setCuratorCoef "setCuratorCoef") "destroy"
* 502 - trying to destroy an object which is too expensive (cost multiplied by [setCuratorCoef](setCuratorCoef "setCuratorCoef") "destroy" is larger than [curatorPoints](curatorPoints "curatorPoints"))
* 504 - trying to destroy an object which is outside of [curatorEditingArea](curatorEditingArea "curatorEditingArea")
* 505 - trying to destroy an object which has [non-editable](curatorEditableObjects "curatorEditableObjects") crew in it
* 506 - trying to destroy an object when no object is selected
* 507 - trying to destroy a player (players cannot be manipulated with)

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorFeedbackMessage", {
<params> ["_curator", "_errorID"];
}];

* curator: [Object](Object "Object")
* errorID: [Number](Number "Number")

### CuratorGroupDoubleClicked

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a group is double-clicked on in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorGroupDoubleClicked", {
<params> ["_curator", "_group"];
}];

* curator: [Object](Object "Object")
* group: [Group](Group "Group")

### CuratorGroupPlaced

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when new group is placed in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorGroupPlaced", {
<params> ["_curator", "_group"];
}];

* curator: [Object](Object "Object")
* group: [Group](Group "Group")

### CuratorGroupSelectionChanged

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a group is selected in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorGroupSelectionChanged", {
<params> ["_curator", "_group"];
}];

* curator: [Object](Object "Object")
* group: [Group](Group "Group")

### CuratorMarkerDeleted

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a marker is deleted in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorMarkerDeleted", {
<params> ["_curator", "_marker"];
}];

* curator: [Object](Object "Object")
* marker: [String](String "String")

### CuratorMarkerDoubleClicked

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a marker is double-clicked on in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorMarkerDoubleClicked", {
<params> ["_curator", "_marker"];
}];

* curator: [Object](Object "Object")
* marker: [String](String "String")

### CuratorMarkerEdited

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a marker is moved in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorMarkerEdited", {
<params> ["_curator", "_marker"];
}];

* curator: [Object](Object "Object")
* marker: [String](String "String")

### CuratorMarkerPlaced

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when new marker is placed in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorMarkerPlaced", {
<params> ["_curator", "_marker"];
}];

* curator: [Object](Object "Object")
* marker: [String](String "String")

### CuratorMarkerSelectionChanged

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a marker is selected in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorMarkerSelectionChanged", {
<params> ["_curator", "_marker"];
}];

* curator: [Object](Object "Object")
* marker: [String](String "String")

### CuratorObjectDeleted

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when an object is deleted in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorObjectDeleted", {
<params> ["_curator", "_entity"];
}];

* curator: [Object](Object "Object")
* entity: [Object](Object "Object")

### CuratorObjectDoubleClicked

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when an object is double-clicked on in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorObjectDoubleClicked", {
<params> ["_curator", "_entity"];
}];

* curator: [Object](Object "Object")
* entity: [Object](Object "Object")

### CuratorObjectEdited

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when an object is moved or rotated in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorObjectEdited", {
<params> ["_curator", "_entity"];
}];

* curator: [Object](Object "Object")
* entity: [Object](Object "Object")

### CuratorObjectPlaced

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when new object is placed in curator interface.
This event handler will trigger individually for each unit in a placed group - excluding the crew in vehicles.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorObjectPlaced", {
<params> ["_curator", "_entity"];
}];

* curator: [Object](Object "Object")
* entity: [Object](Object "Object")

### CuratorObjectRegistered

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when player enters curator interface. Assign curator cost to every object in the game.
This is the primary method that a mission designer can use to limit the objects a curator can place.

ⓘ

See [Curator - Manual Assigning](Curator#Manual_Assigning "Curator").

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorObjectRegistered", {
<params> ["_curator", "_input"];
}];

* curator: [Object](Object "Object")
* input: [Array](Array "Array") of [Strings](String "String") - all [CfgVehicles](Arma_3__Assets "Arma 3: Assets") classes

### CuratorObjectSelectionChanged

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when an object is selected in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorObjectSelectionChanged", {
<params> ["_curator", "_entity"];
}];

* curator: [Object](Object "Object")
* entity: [Object](Object "Object")

### CuratorPinged

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a player pings his curator(s) by pressing the *Zeus* key.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorPinged", {
<params> ["_curator", "_player"];
}];

* curator: [Object](Object "Object")
* player: [Object](Object "Object")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### CuratorSelectionPresetLoaded

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a selection preset is loaded using the respective number key or through script.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorSelectionPresetLoaded", {
<params> ["_curator", "_numkey"];
}];

* curator: [Object](Object "Object")
* numkey: [Number](Number "Number")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### CuratorSelectionPresetSaved

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a selection preset is saved using the respective CTRL + number key or set through script.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorSelectionPresetSaved", {
<params> ["_curator", "_numkey"];
}];

* curator: [Object](Object "Object")
* numkey: [Number](Number "Number")

### CuratorWaypointDeleted

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a waypoint is deleted in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorWaypointDeleted", {
<params> ["_curator", "_waypoint"];
}];

* curator: [Object](Object "Object")
* waypoint: [Array](Array "Array")

### CuratorWaypointDoubleClicked

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a waypoint is double-clicked on in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorWaypointDoubleClicked", {
<params> ["_curator", "_waypoint"];
}];

* curator: [Object](Object "Object")
* waypoint: [Array](Array "Array")

### CuratorWaypointEdited

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a waypoint is moved in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorWaypointEdited", {
<params> ["_curator", "_waypoint"];
}];

* curator: [Object](Object "Object")
* waypoint: [Array](Array "Array")

### CuratorWaypointPlaced

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when new waypoint is placed in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorWaypointPlaced", {
<params> ["_curator", "_group", "_waypointID"];
}];

* curator: [Object](Object "Object")
* group: [Group](Group "Group")
* waypointID: [Number](Number "Number")

### CuratorWaypointSelectionChanged

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a waypoint is selected in curator interface.

[this](Magic_Variables#this_2) <addEventHandler> ["CuratorWaypointSelectionChanged", {
<params> ["_curator", "_waypoint"];
}];

* curator: [Object](Object "Object")
* waypoint: [Array](Array "Array")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

## UserAction Event Handlers

UserAction Event Handlers are events that trigger on user action.

Commands:

* [addUserActionEventHandler](addUserActionEventHandler "addUserActionEventHandler")
* [removeUserActionEventHandler](removeUserActionEventHandler "removeUserActionEventHandler")

ⓘ

See [Arma 3: Modded Keybinding](Arma_3__Modded_Keybinding "Arma 3: Modded Keybinding").

### Activate

<addUserActionEventHandler> ["KeyName", "Activate", {
<params> ["_activated"];
}];

* activated: [Boolean](Boolean "Boolean") - always returns [true](true "true")

### Deactivate

<addUserActionEventHandler> ["KeyName", "Deactivate", {
<params> ["_activated"];
}];

* activated: [Boolean](Boolean "Boolean") - always returns [false](false "false")

### Analog

<addUserActionEventHandler> ["KeyName", "Analog", {
<params> ["_value"];
}];

* value: [Number](Number "Number") - input device's analog value

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

## Projectile Event Handlers

Commands:

* [addEventHandler](addEventHandler "addEventHandler")
* [removeEventHandler](removeEventHandler "removeEventHandler")
* [removeAllEventHandlers](removeAllEventHandlers "removeAllEventHandlers")

### Deleted (Projectile)

_projectile <addEventHandler> ["Deleted", {
<params> ["_projectile"];
}];

* projectile: [Object](Object "Object")

### Deflected

_projectile <addEventHandler> ["Deflected", {
<params> ["_projectile", "_position", "_velocity", "_hitObject"];
}];

* projectile: [Object](Object "Object")
* position: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position")
* velocity: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D")
* hitObject: [Object](Object "Object") - the object that deflected the projectile

### Explode

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

_projectile <addEventHandler> ["Explode", {
<params> ["_projectile", "_position", "_velocity"];
}];

* projectile: [Object](Object "Object")
* position: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position")
* velocity: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D")

### HitExplosion

_projectile <addEventHandler> ["HitExplosion", {
<params> ["_projectile", "_hitEntity", "_projectileOwner", "_hitSelections", "_instigator"];
}];

* projectile: [Object](Object "Object")
* hitEntity: [Object](Object "Object")
* projectileOwner: [Object](Object "Object")
* hitSelections: [Array](Array "Array") of [Arrays](Array "Array") - same list of FireGeometry components that [HitPart (Entity)](#HitPart_(Entity)) gets but only contains:
  + position: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position") - position of impact
  + vector: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D") - vector that is orthogonal (perpendicular) to the surface struck. For example, if a wall was hit, vector would be pointing out of the wall at a 90 degree angle
  + selection: [String](String "String") - named selection of the object that was hit, in the FireGeometry LOD.
  + radius: [Number](Number "Number") - radius (size) of component hit
  + surface: [String](String "String") - surface type struck
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") instigator: [Object](Object "Object") - shot instigator

### HitPart (Projectile)

Triggered when the projectile hits any surface.

_projectile <addEventHandler> ["HitPart", {
<params> ["_projectile", "_hitEntity", "_projectileOwner", "_pos", "_velocity", "_normal", "_components", "_radius" ,"_surfaceType", "_instigator"];
}];

* projectile: [Object](Object "Object")
* hitEntity: [Object](Object "Object")
* projectileOwner: [Object](Object "Object")
* pos: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position")
* velocity: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D")
* normal: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D")
* components: [Array](Array "Array") of [Strings](String "String") - the selections that were hit, in the FireGeometry LOD.
* radius: [Number](Number "Number") - radius (size) of the hitPoint
* surfaceType: [String](String "String")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") instigator: [Object](Object "Object") - shot instigator

⚠

This event handler only triggers for direct hits and not splash damage, unlike [HitPart (Entity)](#HitPart_(Entity)). For splash damage, use [HitExplosion](#HitExplosion).

### Init (Projectile)

Triggered whenever a projectile is created. Cannot be used in scripts, only inside class Eventhandlers in config.

```
init = "params ['_projectile'];";
```

<params> ["_projectile"];

* projectile: [Object](Object "Object") - object the event handler is assigned to

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### MineActivated

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")
[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

_projectile <addEventHandler> ["MineActivated", {
<params> ["_projectile", "_isActive"];
}];

* projectile: [Object](Object "Object")
* isActive: [Boolean](Boolean "Boolean") - new active state of the mine

### Penetrated

This event fires as many times as the projectile penetrates a surface.

_projectile <addEventHandler> ["Penetrated", {
<params> ["_projectile", "_hitObject", "_surfaceType", "_entryPoint", "_exitPoint", "_exitVector"];
}];

* projectile: [Object](Object "Object")
* hitObject: [Object](Object "Object")
* surfaceType: [String](String "String") - see [surfaceType](surfaceType "surfaceType")
* entryPoint: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position") - the projectile's entry point
* exitPoint: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position") - the projectile's exit point
* exitVector: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D") - speed/angle exit vector (see [vectorMagnitude](vectorMagnitude "vectorMagnitude") to obtain the speed, in metre per second)

### SubmunitionCreated

This event fires as many times as submunitions are created.

_projectile <addEventHandler> ["SubmunitionCreated", {
<params> ["_projectile", "_submunitionProjectile", "_position", "_velocity"];
}];

* projectile: [Object](Object "Object")
* subMunitionProjectile: [Object](Object "Object")
* position: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position")
* velocity: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

## Group Event Handlers

Commands:

* [addEventHandler](addEventHandler "addEventHandler")
* [removeEventHandler](removeEventHandler "removeEventHandler")
* [removeAllEventHandlers](removeAllEventHandlers "removeAllEventHandlers")

### CombatModeChanged

Triggers when the group's **[behaviour](AI_Behaviour "AI Behaviour")** changes (see [behaviour](behaviour "behaviour"), [setBehaviour](setBehaviour "setBehaviour"))

_group <addEventHandler> ["CombatModeChanged", {
<params> ["_group", "_newMode"];
}];

* group: [Group](Group "Group")
* newMode: [String](String "String") - see [AI Behaviour](AI_Behaviour "AI Behaviour") (**not** [Combat Modes](Combat_Modes "Combat Modes")!)

### CommandChanged

_group <addEventHandler> ["CommandChanged", {
<params> ["_group", "_newCommand"];
}];

* group: [Group](Group "Group")
* newCommand: [String](String "String"), can be one of: Show text

  |  |  |
  | --- | --- |
  | "NO CMD" | NoCommand |
  | "WAIT" | Wait |
  | "ATTACK" | Attack |
  | "Suppress" | Suppress |
  | "HIDE" | Hide |
  | "MOVE" | Move |
  | "HOOK CARGO" | HookCargo |
  | "UNHOOK CARGO" | UnhookCargo |
  | "VIV GETIN" | ViVGetIn |
  | "VIV GETOUT" | ViVGetOut |
  | "VIV UNLOAD" | ViVUnload |
  | "HEAL" | Heal |
  | "REPAIR" | Repair |
  | "REFUEL" | Refuel |
  | "REARM" | Rearm |
  | "SUPPORT" | Support |
  | "JOIN" | Join |
  | "GET IN" | GetIn |
  | "FIRE" | Fire |
  | "GET OUT" | GetOut |
  | "STOP" | Stop |
  | "EXPECT" | Expect |
  | "ACTION" | Action |
  | "SCRIPTED" | Scripted |
  | "DISMISS" | Dismiss |
  | "HEAL SOLDIER" | HealSoldier |
  | "PATCH SOLDIER" | PatchSoldier |
  | "FIRST AID" | FirstAid |
  | "HEAL SELF" | HealSoldierSelf |
  | "ATTACK AND FIRE" | AttackAndFire |
  | "CARRY SOLDIER" | CarrySoldier |
  | "DROP CARRIED" | DropCarried |
  | "TAKE BAG" | TakeBag |
  | "ASSEMBLE" | Assemble |
  | "DISASSEMBLE" | DisAssemble |
  | "DROP BAG" | DropBag |
  | "OPEN BAG" | OpenBag |
  | "IRLASER ON" | IRLaserOn |
  | "IRLASER OFF" | IRLaserOff |
  | "GUN LIGHT ON" | GunLightOn |
  | "GUN LIGHT OFF" | GunLightOff |
  | "FIRE AT POSITION" | FireAtPosition |
  | "REPAIR VEHICLE" | RepairVehicle |
  | "OPEN PARA" | OpenParachute |
  | "KEEP DEPTH LEADER" | KeepDepthLeader |
  | "KEEP DEPTH UND SURF" | KeepDepthUnderSurface |
  | "KEEP DEPTH ABV SURF" | KeepDepthAboveSurface |
  | "KEEP DEPTH BOTTOM" | KeepDepthBottom |
  | "PUT IN" | PutIn |
  | "UNLOAD FROM" | UnloadFrom |
  | "USE CONTAINER MAGAZINE" | UseContainerMagazine |
  | "ACTIVATE MINE" | ActivateMine |
  | "DISABLE MINE" | DisableMine |

  [↑ Back to spoiler's top](#bikisp69c1631e49bd6)

### Deleted (Group)

_group <addEventHandler> ["Deleted", {
<params> ["_group"];
}];

* group: [Group](Group "Group")

### Empty

_group <addEventHandler> ["Empty", {
<params> ["_group"];
}];

* group: [Group](Group "Group")

### EnableAttackChanged

_group <addEventHandler> ["EnableAttackChanged", {
<params> ["_group", "_attackEnabled"];
}];

* group: [Group](Group "Group")
* attackEnabled: [Boolean](Boolean "Boolean")

### EnemyDetected

_group <addEventHandler> ["EnemyDetected", {
<params> ["_group", "_newTarget"];
}];

* group: [Group](Group "Group")
* newTarget: [Object](Object "Object")

### Fleeing

_group <addEventHandler> ["Fleeing", {
<params> ["_group", "_fleeingNow"];
}];

* group: [Group](Group "Group")
* fleeingNow: [Boolean](Boolean "Boolean")

### FormationChanged

_group <addEventHandler> ["FormationChanged", {
<params> ["_group", "_newFormation"];
}];

* group: [Group](Group "Group")
* newFormation: [String](String "String") - see [setFormation](setFormation "setFormation")

### GroupIdChanged

_group <addEventHandler> ["GroupIdChanged", {
<params> ["_group", "_newGroupId"];
}];

* group: [Group](Group "Group")
* newGroupId: [String](String "String")

### KnowsAboutChanged

_group <addEventHandler> ["KnowsAboutChanged", {
<params> ["_group", "_targetUnit", "_newKnowsAbout", "_oldKnowsAbout"];
}];

* group: [Group](Group "Group")
* targetUnit: [Object](Object "Object")
* newKnowsAbout: [Number](Number "Number")
* oldKnowsAbout: [Number](Number "Number")

### LeaderChanged

_group <addEventHandler> ["LeaderChanged", {
<params> ["_group", "_newLeader"];
}];

* group: [Group](Group "Group")
* newLeader: [Object](Object "Object")

### Local (Group)

_group <addEventHandler> ["Local", {
<params> ["_group", "_isLocal"];
}];

* group: [Group](Group "Group")

### SpeedModeChanged

_group <addEventHandler> ["SpeedModeChanged", {
<params> ["_group", "_newSpeedMode"];
}];

* group: [Group](Group "Group")
* newSpeedMode: [String](String "String") - see [setSpeedMode](setSpeedMode "setSpeedMode")

### UnitJoined

_group <addEventHandler> ["UnitJoined", {
<params> ["_group", "_newUnit"];
}];

* group: [Group](Group "Group")
* newUnit: [Object](Object "Object")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### UnitKilled

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
Triggered when a unit in the group is killed.

_group <addEventHandler> ["UnitKilled", {
<params> ["_group", "_unit", "_killer", "_instigator", "_useEffects"];
}];

* group: [Group](Group "Group") - the group the event handler is assigned to
* unit: [Object](Object "Object") - the unit that was killed
* killer: [Object](Object "Object") - the object that killed the unit. Contains the unit itself in case of collisions.
* instigator: [Object](Object "Object") - the person who pulled the trigger
* useEffects: [Boolean](Boolean "Boolean") - same as *useEffects* in [setDamage](setDamage "setDamage") alt syntax

### UnitLeft

_group <addEventHandler> ["UnitLeft", {
<params> ["_group", "_oldUnit"];
}];

* group: [Group](Group "Group")
* oldUnit: [Object](Object "Object")

### VehicleAdded

_group <addEventHandler> ["VehicleAdded", {
<params> ["_group", "_newVehicle"];
}];

* group: [Group](Group "Group")
* newVehicle: [Object](Object "Object")

### VehicleRemoved

_group <addEventHandler> ["VehicleRemoved", {
<params> ["_group", "_oldVehicle"];
}];

* group: [Group](Group "Group")
* oldVehicle: [Object](Object "Object")

### WaypointComplete

_group <addEventHandler> ["WaypointComplete", {
<params> ["_group", "_waypointIndex"];
}];

* group: [Group](Group "Group")
* waypointIndex: [Number](Number "Number")

## Game UI Event Handlers

In Game UI Event Handlers trigger when user scrolls or activates in game action menu.  
The following mission EHs are available in Arma 3:

* [PrevAction](Arma_3__Event_Handlers_inGameUISetEventHandler#PrevAction "Arma 3: Event Handlers/inGameUISetEventHandler") - action menu scroll up event
* [Action](Arma_3__Event_Handlers_inGameUISetEventHandler#Action "Arma 3: Event Handlers/inGameUISetEventHandler") - action menu action event
* [NextAction](Arma_3__Event_Handlers_inGameUISetEventHandler#NextAction "Arma 3: Event Handlers/inGameUISetEventHandler") - action menu scroll down event

⚠

Only one event of each kind can exist, adding another will overwrite the existing one.

Commands:

* [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler")

ⓘ

See [Arma 3: Event Handlers/inGameUISetEventHandler](Arma_3__Event_Handlers_inGameUISetEventHandler "Arma 3: Event Handlers/inGameUISetEventHandler").

## Control/Display UI Event Handlers

Commands:

* [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler")
* [ctrlRemoveEventHandler](ctrlRemoveEventHandler "ctrlRemoveEventHandler")
* [ctrlRemoveAllEventHandlers](ctrlRemoveAllEventHandlers "ctrlRemoveAllEventHandlers")
* [displayAddEventHandler](displayAddEventHandler "displayAddEventHandler")
* [displayRemoveEventHandler](displayRemoveEventHandler "displayRemoveEventHandler")
* [displayRemoveAllEventHandlers](displayRemoveAllEventHandlers "displayRemoveAllEventHandlers")

ⓘ

See [User Interface Event Handlers](User_Interface_Event_Handlers "User Interface Event Handlers").

## Music Event Handlers

Music event handler, always executed on the computer where it was added.

ⓘ

Does not apply to [interface-less](hasInterface "hasInterface") machines (dedicated server, headless client).

Commands:

* [setMusicEventHandler](setMusicEventHandler "setMusicEventHandler")
* [addMusicEventHandler](addMusicEventHandler "addMusicEventHandler")
* [removeMusicEventHandler](removeMusicEventHandler "removeMusicEventHandler")
* [removeAllMusicEventHandlers](removeAllMusicEventHandlers "removeAllMusicEventHandlers")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

### MusicStart

Triggers when [CfgMusic](Description.ext#cfgMusic "Description.ext") sound starts playing, after being executed with [playMusic](playMusic "playMusic") command.

<addMusicEventHandler> ["MusicStart", {
<params> ["_musicClassname", "_eventHandlerID", "_currentPosition", "_totalLength"];
}];

* musicClassName: [String](String "String") - [CfgMusic](Description.ext#Music "Description.ext") class name of the music that started
* eventHandlerID: [Number](Number "Number") - EH id returned by [addMusicEventHandler](addMusicEventHandler "addMusicEventHandler")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") currentPosition: [Number](Number "Number") - current playback position in 0...1 range (see also: [getMusicPlayedTime](getMusicPlayedTime "getMusicPlayedTime"))
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") totalLength: [Number](Number "Number") - track total length in seconds

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

### MusicStop

Triggers when [CfgMusic](Description.ext#cfgMusic "Description.ext") sound finished playing, after being executed with [playMusic](playMusic "playMusic") command.  
[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") <playMusic> "" triggers this event if a music is currently playing.

<addMusicEventHandler> ["MusicStop", {
<params> ["_musicClassname", "_eventHandlerID", "_currentPosition", "_totalLength"];
}];

* musicClassName: [String](String "String") - [CfgMusic](Description.ext#Music "Description.ext") class name of the music that stopped
* eventHandlerID: [Number](Number "Number") - EH id returned by [addMusicEventHandler](addMusicEventHandler "addMusicEventHandler")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") currentPosition: [Number](Number "Number") - current playback position in 0...1 range (see also: [getMusicPlayedTime](getMusicPlayedTime "getMusicPlayedTime"))
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") totalLength: [Number](Number "Number") - track total length in seconds

## Eden Editor

Commands:

* [add3DENEventHandler](add3DENEventHandler "add3DENEventHandler")
* [remove3DENEventHandler](remove3DENEventHandler "remove3DENEventHandler")
* [removeAll3DENEventHandlers](removeAll3DENEventHandlers "removeAll3DENEventHandlers")

ⓘ

See also:

* [Arma 3: Event Handlers: Eden Editor](Arma_3__Event_Handlers__Eden_Editor "Arma 3: Event Handlers: Eden Editor")
* its sub-category [Object Event Handlers](Arma_3__Event_Handlers__Eden_Editor#Object_Event_Handlers "Arma 3: Event Handlers: Eden Editor")
* [Eden Editor](offline_stub "Category:Eden Editor")

## Public Variable Broadcast Event

Commands:

* [addPublicVariableEventHandler](addPublicVariableEventHandler "addPublicVariableEventHandler")

Triggers when [missionNamespace](missionNamespace "missionNamespace") variable EH is associated with is sent over network via [publicVariable](publicVariable "publicVariable"), [publicVariableServer](publicVariableServer "publicVariableServer") or [publicVariableClient](publicVariableClient "publicVariableClient") commands.

ⓘ

Unlike with other types of EHs, there is no way of removing added public variable event handler

## Weapon Muzzle Config Events

There are three event handlers that can be set on weapon in config:

* "Fired" - when muzzle fired
* "Reload" - before muzzle is reloaded
* "Reloaded" - after muzzle is reloaded

```
class CfgWeapons
{
	class RifleCore;
	class TAG_Rifle : RifleCore
	{
		class EventHandlers
		{
			fired		= "systemChat format ['fired weapon EH output: %1 [time: %2]', _this, time]";
			reload		= "systemChat format ['reload weapon EH output: %1 [time: %2]', _this, time]";
			reloaded	= "systemChat format ['reloaded weapon EH output: %1 [time: %2]', _this, time]";
		};
	};
};
```

## Ammo Config Events

There are three event handlers that can be set on ammo in config:

* "init" - when the ammo is created, by any mean (fired, created, etc). Params: [shot]
* "fired" - when the ammo is fired (legacy). Params: same as in entity EH "Fired".
* "ammoHit" - when the ammo hits anything (can trigger multiple times). Params: [shot, shooter, hitobj, pos, velocity, hitComponents, [hit, indirecthit, indirecthitrange, explosive, name], normal, explode, instigator (since Arma 3 v2.18)]

```
class CfgAmmo
{
	class BulletCore;
	class TAG_Bullet : BulletCore
	{
		class EventHandlers
		{
			init	= "systemChat format ['init ammo EH output: %1 [time: %2]', _this, time]";
			fired	= "systemChat format ['fired ammo EH output: %1 [time: %2]', _this, time]";
			ammoHit	= "systemChat format ['ammoHit EH output: %1 [time: %2]', _this, time]";
		};
	};
};
```

## BI Scripted Events

Commands:

* [BIS_fnc_addScriptedEventHandler](BIS_fnc_addScriptedEventHandler "BIS fnc addScriptedEventHandler")
* [BIS_fnc_removeScriptedEventHandler](BIS_fnc_removeScriptedEventHandler "BIS fnc removeScriptedEventHandler")
* [BIS_fnc_removeAllScriptedEventHandlers](BIS_fnc_removeAllScriptedEventHandlers "BIS fnc removeAllScriptedEventHandlers")
* [BIS_fnc_callScriptedEventHandler](BIS_fnc_callScriptedEventHandler "BIS fnc callScriptedEventHandler")

ⓘ

See also [Arma 3: Scripted Event Handlers](Arma_3__Scripted_Event_Handlers "Arma 3: Scripted Event Handlers").

Jump to [the top](#top) of the page

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Event_Handlers&oldid=378198>"

[Category](offline_stub "Special:Categories"):

* [Event Handlers](offline_stub "Category:Event Handlers")