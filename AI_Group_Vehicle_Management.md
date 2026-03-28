From Bohemia Interactive Community

Categories: [To-do](Category_To-do "Category:To-do")[Clarification needed](Category_Clarification_needed "Category:Clarification needed")[AI](Category_AI "Category:AI")

[Real Virtuality](Real_Virtuality "Real Virtuality") games' AI groups all work the same way with vehicles. Aside from game-specific commands, this page applies from Operation Flashpoint to Arma 3.

## System

* A group has a "vehicle pool" that is an array of vehicles it can use. A group can "own" multiple vehicles.
* A vehicle can be in the vehicle pool of **multiple groups** at once. A vehicle itself has no "group pool".

* A vehicle can be added to a group with [addVehicle](addVehicle "addVehicle").
* A vehicle can be assigned (added) to a group with none of its units assigned to any of its vehicle role.
  + A group leader will most likely assign its units to the vehicle if need be.
* A unit can be unassigned from its role from a vehicle with [unassignVehicle](unassignVehicle "unassignVehicle"). However, as the vehicle itself remains in the group's vehicle pool, the leader may at one point order the unit back in (a) seat.
  + To prevent a unit from being reassigned, [allowGetIn](allowGetIn "allowGetIn") can be used.
* A vehicle can be removed from the group's vehicle pool with [leaveVehicle](leaveVehicle "leaveVehicle"), unassigning any units from their role in the process.

### AI Decisions

🚧

**[TODO](Category_To-do "Category:To-do"):** Sort this.

* The AI choosing what vehicle to use based on the vehicle's [cost](CfgVehicles_Config_Reference#cost "CfgVehicles Config Reference") value. The distance from the vehicle may also play a role.
* When deciding whether to board a vehicle, AI leaders seem to only consider the transport benefit of a vehicle, ignoring any combat benefits the vehicle may provide.
* An AI group leader can be forced to order his group to board the specified vehicle with [orderGetIn](orderGetIn "orderGetIn") [true](true "true"). Setting to [false](false "false") will cancel the order, but the AI will first enter to get out again immediately thereafter. To immediately (potentially temporarily) halt the AI moving to the vehicle one can use [allowGetIn](allowGetIn "allowGetIn") [false](false "false").
* When a vehicle is added this way, it can appear as a target for the enemy - even if the vehicle currently has no crew.[Clarify](Category_Clarification_needed "Category:Clarification needed")
* If used on a vehicle already driven by a member of another group, the driver will continue under his own group's orders, which may not benefit the [addVehicle](addVehicle "addVehicle")'d group.
* Seems to have no affect on AI under player command - at least as long as the player remains the GL.[Clarify](Category_Clarification_needed "Category:Clarification needed")

## Commands

### Assign/MoveIn Commands (Unit specific)

| assign setter commands | moveIn setter commands | assign getter commands |
| --- | --- | --- |
| * [assignAsDriver](assignAsDriver "assignAsDriver") * [assignAsGunner](assignAsGunner "assignAsGunner") * [assignAsCommander](assignAsCommander "assignAsCommander") * [assignAsTurret](assignAsTurret "assignAsTurret") * [assignAsCargo](assignAsCargo "assignAsCargo") * [assignAsCargoIndex](assignAsCargoIndex "assignAsCargoIndex") * [unassignVehicle](unassignVehicle "unassignVehicle") | * [moveInDriver](moveInDriver "moveInDriver") * [moveInGunner](moveInGunner "moveInGunner") * [moveInCommander](moveInCommander "moveInCommander") * [moveInTurret](moveInTurret "moveInTurret") * [moveInCargo](moveInCargo "moveInCargo") * [moveInAny](moveInAny "moveInAny") * [moveOut](moveOut "moveOut") | * [assignedVehicle](assignedVehicle "assignedVehicle") * [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole") |

### Other Commands (Group specific)

* [addVehicle](addVehicle "addVehicle")
* [leaveVehicle](leaveVehicle "leaveVehicle")

### Shared Commands

* [fullCrew](fullCrew "fullCrew") Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](Category_Introduced_with_Arma_3_version_2.12 "Category:Introduced with Arma 3 version 2.12") [2.12](Category_Introduced_with_Arma_3_version_2.12 "Category:Introduced with Arma 3 version 2.12") the output of the command includes vehicle's assigned units

---

from [assignedVehicle](assignedVehicle "assignedVehicle")

🚧

**[TODO](Category_To-do "Category:To-do"):** Sort this.

* The assignment happens via the various assignAsXXX/moveInXXX commands, or player/AI GL getIn radio commands, getIn waypoint, or when units start in vehicles or get moved in to a vehicle by Zeus/via Eden.
* [addVehicle](addVehicle "addVehicle") indirectly may also add the vehicle, however only if an AI GL assigns [vehicle roles](assignedVehicleRole "assignedVehicleRole") (which depends on various things).
* [vehicle](vehicle "vehicle") returns the current vehicles an AI is in, while with [assignedVehicle](assignedVehicle "assignedVehicle") the AI may not (yet) be in the said vehicle (still in transit or held of by waypoints or other SQF commands).
* To make AI under AI GL enter a vehicle, use [orderGetIn](orderGetIn "orderGetIn") [true](true "true").
* While [unassignVehicle](unassignVehicle "unassignVehicle") works, if the group is under AI command, the AI GL may re-assign the vehicle immediately. To stop the AI from re-entering at least, use [orderGetIn](orderGetIn "orderGetIn") or [allowGetIn](allowGetIn "allowGetIn") [false](false "false"), or permanently remove the assignment vi a [leaveVehicle](leaveVehicle "leaveVehicle").
* For player GL lead AI [assignedVehicle](assignedVehicle "assignedVehicle") seems not to be really reliable/behaves strange. Disembark radio command seems to [unassign](unassignVehicle "unassignVehicle") though.

from [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole")

🚧

**[TODO](Category_To-do "Category:To-do"):** Sort this.

* When an unit enters a vehicle crew position, it gets assigned the vehicle role automatically for the given crew position.
* The unit does not have to be in the vehicle when getting the role assignment (ie via assignAsXXX or human/AI GL getIn radio commands).
* GL getIn radio commands result in instant assignment - the unit does not yet have to occupy the crew position.
* Dying units will let go of the assigned role after a few seconds - seems the delay is independent of being in the vehicle or not.
* An unit will hold on to its assigned role after exiting the vehicle.
* One has to use [unassignVehicle](unassignVehicle "unassignVehicle") (and stop an AI GL to assign vehicle positions again) or [leaveVehicle](leaveVehicle "leaveVehicle") to remove the assignment - or assigned to another vehicle.
* A vehicle position/role can only be assigned to one unit at a time. So even when not (visually) occupied, the "seat" may be blocked/reserved by another unit.
* A player can still get into the vehicle position already assigned if not already taken, or switch seats with AI (if [leader](leader "leader") or [effectiveCommander](effectiveCommander "effectiveCommander") for those AI).

from [unassignVehicle](unassignVehicle "unassignVehicle")

🚧

**[TODO](Category_To-do "Category:To-do"):** Sort this.

* Important is to understand the basic system first:

1. [addVehicle](addVehicle "addVehicle") creates a vehicle pool for the AI group to use.
2. [leaveVehicle](leaveVehicle "leaveVehicle") removes a vehicle from the pool (and makes AI disembark when in that vehicle).
3. However there is also [assignedVehicle](assignedVehicle "assignedVehicle"). This is about the *current vehicle in use* essentially. The assignment happens via the various assignAsXXX/moveInXXX commands, or player/AI GL getIn radio commands, getIn waypoint, or when units start in vehicles or get moved in to a vehicle by Zeus/via Eden.
4. So the idea of [unassignVehicle](unassignVehicle "unassignVehicle") is to remove the *current vehicle in use*.
5. However as long as the vehicle is still part of the vehicle pool of the group the AI GL may order the AI to re-enter the vehicle immediately.
6. To stop this from happening, one can use [orderGetIn](orderGetIn "orderGetIn")/[allowGetIn](allowGetIn "allowGetIn") [false](false "false") to (temporarily) disallow the AI from entering any vehicle.

* If you use [leaveVehicle](leaveVehicle "leaveVehicle") on an AI group not in the vehicle, only the AI GL will get the vehicle removed from [assignedVehicle](assignedVehicle "assignedVehicle"). However when you now apply [unassignVehicle](unassignVehicle "unassignVehicle") on the whole group, it will stick/the AI GL not order to re-enter immediately - as the AI GL no longer has the vehicle in his pool for the group.
* For player GL lead AI, the command removes the assignment. However it won't make the AI disembark the vehicle.

from [orderGetIn](orderGetIn "orderGetIn")

🚧

**[TODO](Category_To-do "Category:To-do"):** Sort this.

* The command has no effect on AI lead by a player Group Leader (GL)
* A vehicle needs be assigned via [addVehicle](addVehicle "addVehicle") or assignAsXXX or moveInXXX first for the command to have any effect. [orderGetIn](orderGetIn "orderGetIn") [true](true "true") makes the AI to board the vehicle. Or the AI GL orders them due to other means (ie getIn, guard waypoints).
* However one can initially set [orderGetIn](orderGetIn "orderGetIn") [false](false "false"), add one or more vehicles and only once/when the AI is to enter, you set [orderGetIn](orderGetIn "orderGetIn") [true](true "true") for AI to start moving to the vehicle(s) or getting in the vehicle(s).
* [orderGetIn](orderGetIn "orderGetIn") [false](false "false") makes AI also leave a vehicle when inside already. However it does not affect [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole") nor [assignedVehicle](assignedVehicle "assignedVehicle"). Only [leaveVehicle](leaveVehicle "leaveVehicle") will remove both
* [orderGetIn](orderGetIn "orderGetIn") [false](false "false") even makes AI eject while the vehicle positions are locked (([lockDriver](lockDriver "lockDriver"), [lockTurret](lockTurret "lockTurret"), [lockCargo](lockCargo "lockCargo") - however [orderGetIn](orderGetIn "orderGetIn") [true](true "true") will not override the position lock to make them enter
* AI units on the way to enter the vehicle won't stop on the way if [orderGetIn](orderGetIn "orderGetIn") [false](false "false") set but continue to the vehicle and just stop short without entering - [allowGetIn](allowGetIn "allowGetIn") false instead will make the AI stop instantly (same as [unassignVehicle](unassignVehicle "unassignVehicle") when combined with [orderGetIn](orderGetIn "orderGetIn") [false](false "false"))
* One can combine [orderGetIn](orderGetIn "orderGetIn") [false](false "false") and [allowGetIn](allowGetIn "allowGetIn") [false](false "false") to manage when exactly AI is to enter vehicles
* [orderGetIn](orderGetIn "orderGetIn") is persistent/a general group behavior setting - don't forget previous changes with future vehicle use!
* If you want to make a vehicle no longer used by a group, you need to remove the vehicle from the group's vehicle pool via [leaveVehicle](leaveVehicle "leaveVehicle").

## Dis/Embarking Behaviour

Courtesy of [ffur2007slx2_5](User_Ffur2007slx2_5 "User:Ffur2007slx2 5")

| Command | Remote Control | Behaviour | Role Unassigning |
| --- | --- | --- | --- |
| [orderGetIn](orderGetIn "orderGetIn") | Unchecked | [orderGetIn](orderGetIn "orderGetIn") won't take effect on [player](player "player") controlled AI units, and which needs to be used together with assaignAs command family. Generally speaking, [orderGetIn](orderGetIn "orderGetIn") is a Role Excuator. | When [orderGetIn](orderGetIn "orderGetIn") was disabled it won't automatically unassign unit's vehicle role but will force the unit get out of the vehicle and stop him re-entering until it was enabled again. [orderGetIn](orderGetIn "orderGetIn") [false](false "false") won't stop a unit when he is embarking a vehicle in the half way but [unassignVehicle](unassignVehicle "unassignVehicle") will do. [orderGetIn](orderGetIn "orderGetIn") [false](false "false") will wait to fire until the unit enter a vehicle. |
| [allowGetIn](allowGetIn "allowGetIn") | Unchecked | [allowGetIn](allowGetIn "allowGetIn") won't take effect on [player](player "player") controlled AI units. Different from [orderGetIn](orderGetIn "orderGetIn"), this command is a Role Holder, it can control the unit's movement in the half way set by [orderGetIn](orderGetIn "orderGetIn") but not by [setWaypointType](setWaypointType "setWaypointType"), unit will be forced to get out from a vehicle by [allowGetIn](allowGetIn "allowGetIn") [false](false "false") and won't automatically re-enter the vehicle until [allowGetIn](allowGetIn "allowGetIn") [true](true "true") | [allowGetIn](allowGetIn "allowGetIn") won't do anything with unit's vehicle role |
| [doGetOut](doGetOut "doGetOut") | Checked | Works on player controlled ai silently, unit will automatically get back to the vehicle after disembarkation. (Unit won't get out until vehicle is stopped or landed) | false |
| [commandGetOut](commandGetOut "commandGetOut") | Checked | Same as [doGetOut](doGetOut "doGetOut") with radio message. (Unit won't get out until vehicle is stopped or landed) | false |
| [leaveVehicle](leaveVehicle "leaveVehicle") | Unchecked | [leaveVehicle](leaveVehicle "leaveVehicle") can't force a player controlled AI disembark | true |
| [action](action "action") ["GetOut", _veh] | Checked | Eject immediately without parachute | false |
| [action](action "action") ["Eject", _veh] | Checked | Eject immediately with parachute if needed | false |
| [setWaypointType](setWaypointType "setWaypointType") "GETIN" | Unchecked | Waypoint won't be affected by [orderGetIn](orderGetIn "orderGetIn") [false](false "false") or [allowGetIn](allowGetIn "allowGetIn") [false](false "false") until the unit is on the vehicle. | N/A |

Retrieved from "<https://community.bistudio.com/wiki?title=AI_Group_Vehicle_Management&oldid=330316>"

[Categories](Special_Categories "Special:Categories"):

* [To-do](Category_To-do "Category:To-do")
* [Clarification needed](Category_Clarification_needed "Category:Clarification needed")
* [AI](Category_AI "Category:AI")