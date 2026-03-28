From Bohemia Interactive Community

(Redirected from [Arma 3: Event Handlers/addMissionEventHandler](index "Arma 3: Event Handlers/addMissionEventHandler"))  

Categories: [Event Handlers](offline_stub "Category:Event Handlers")[Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50") [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Mission event handlers are specific EHs that are anchored to the running mission and automatically removed when mission is over.
These events fire only on the machine where they have been added.  
For all other available EHs see the [Event Handlers main page](Arma_3__Event_Handlers "Arma 3: Event Handlers").

ⓘ

**OnUser...** mission event handlers used in combination with [getUserInfo](getUserInfo "getUserInfo") provide a way to track server users from the very early stage of joining a server to the very last stage of leaving the server. All these event handlers are designed to be used server side and return unique user network id in [String](String "String") format as the first param. These ids could also be obtained via [getPlayerID](getPlayerID "getPlayerID") and [allUsers](allUsers "allUsers") script commands. There may be other params specific to each event. See:

* [OnUserConnected](#OnUserConnected)
* [OnUserDisconnected](#OnUserDisconnected)
* [OnUserClientStateChanged](#OnUserClientStateChanged)
* [OnUserAdminStateChanged](#OnUserAdminStateChanged)
* [OnUserSelectedPlayer](#OnUserSelectedPlayer)
* [OnUserKicked](#OnUserKicked)

## Related Commands

* [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler")
* [removeMissionEventHandler](removeMissionEventHandler "removeMissionEventHandler")
* [removeAllMissionEventHandlers](removeAllMissionEventHandlers "removeAllMissionEventHandlers")

## Events

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### ArtilleryShellFired

Global Mission Event Handler. Executes each time a vehicle classified as artillery (has an artillery computer) fires a shell.

<addMissionEventHandler> ["ArtilleryShellFired", {
<params> ["_vehicle", "_weapon", "_ammo", "_gunner", "_instigator", "_artilleryTarget", "_targetPosition", "_shell"];
}];

* vehicle: [Object](Object "Object") - artillery vehicle firing the shell
* weapon: [String](String "String") - weapon name
* ammo: [String](String "String") - ammo name
* gunner: [Object](Object "Object") - gunner
* instigator: [Object](Object "Object") - instigator
* artilleryTarget: [Object](Object "Object") - artillery target object
* targetPosition: [Position](Position "Position") - ground position the shell is aimed at
* shell: [Object](Object "Object") - the projectile

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

#### BuildingChanged

Fired each time a building model changes, for example due to stages of destruction.

<addMissionEventHandler> ["BuildingChanged", {
<params> ["_from", "_to", "_isRuin"];
}];

* from: [Object](Object "Object") - building it changes from
* to: [Object](Object "Object") - building it changes to
* isRuin: [Boolean](Boolean "Boolean") - [true](true "true") if changes to ruins

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### CommandModeChanged

Executes assigned code when user switches to/from High Command mode (`⇧ Shift` + `Space`). Stackable version of [onCommandModeChanged](onCommandModeChanged "onCommandModeChanged").

<addMissionEventHandler> ["CommandModeChanged", {
<params> ["_isHighCommand", "_isForced"];
}];

* isHighCommand: [Boolean](Boolean "Boolean") - same as _isHighCommand param
* isForced: [Boolean](Boolean "Boolean") - [true](true "true") if command mode was forced

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

#### ControlsShifted

Triggers when control of a vehicle is shifted (pilot->co-pilot, co-pilot->pilot), usually when user performs an [action](action "action") such as  [TakeVehicleControl](action_Arma_3_Actions_List#TakeVehicleControl "action/Arma 3 Actions List"),  [SuspendVehicleControl](action_Arma_3_Actions_List#SuspendVehicleControl "action/Arma 3 Actions List"),  [UnlockVehicleControl](action_Arma_3_Actions_List#UnlockVehicleControl "action/Arma 3 Actions List"),  [LockVehicleControl](action_Arma_3_Actions_List#LockVehicleControl "action/Arma 3 Actions List"), or when [enableCopilot](enableCopilot "enableCopilot") command is used. This event handler will always fire on the PC where [action](action "action") is triggered as well as where the vehicle is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") at the time. When control of the vehicle is shifted, the locality of the vehicle changes to the locality of the new controller. Since Arma 3 v1.96 this EH is extended with additional params.

<addMissionEventHandler> ["ControlsShifted", {
<params> ["_newController", "_oldController", "_vehicle", "_copilotEnabled", "_controlsUnlocked"];
}];

* newController: [Object](Object "Object") - unit currently controlling the vehicle
* oldController: [Object](Object "Object") - unit previously controlling the vehicle
* vehicle: [Object](Object "Object") - the vehicle for which controls shifted
* copilotEnabled: [Boolean](Boolean "Boolean") - [true](true "true") if copilot is enabled
* controlsUnlocked: [Boolean](Boolean "Boolean") - [true](true "true") if controls are unlocked

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### Draw2D

Runs after all UI has been drawn. Runs the EH code each frame in unscheduled environment. Client side EH only (presence of UI).
Will stop executing when UI loses focus (`Alt` + `↹ Tab` for example). Usually used with [drawIcon](drawIcon "drawIcon").

<addMissionEventHandler> ["Draw2D", {
// no params
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

#### Draw3D

Runs the EH code each frame in unscheduled environment. Client side EH only (presence of UI).
Will stop executing when UI loses focus (`Alt` + `↹ Tab` for example). Usually used with [drawIcon3D](drawIcon3D "drawIcon3D"), [drawLine3D](drawLine3D "drawLine3D").

<addMissionEventHandler> ["Draw3D", {
// no params
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

#### Drowned

Runs when a vehicle gets drowned (the vehicle is submerged below 'maxFord' for longer than 'waterResistance'). This will cause engine damage and for some vehicles that will render engine unusable until the vehicle/engine is fully repared. Some vehicles can drown but would still be recoverable as they wouldn't be destroyed. The event handler will also fire when vehicle is removed from water, in which case 'drowned' param will change to [false](false "false"). To check if the engine was damaged by water use [waterDamaged](waterDamaged "waterDamaged") command.

<addMissionEventHandler> ["Drowned", {
<params> ["_vehicle", "_drowned"];
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### EachFrame

Executes assigned code each frame. Stackable version of [onEachFrame](onEachFrame "onEachFrame").

<addMissionEventHandler> ["EachFrame", {
// no params
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

#### Ended

Triggered when mission ends, either using trigger of type "End", [endMission](endMission "endMission") command, [BIS_fnc_endMission](BIS_fnc_endMission "BIS fnc endMission") function or [ENDMISSION](Arma_3__Cheats#ENDMISSION "Arma 3: Cheats") cheat.

<addMissionEventHandler> ["Ended", {
<params> ["_endType"];
}];

* endType: [String](String "String") - mission end type. Used in [Debriefing](Debriefing "Debriefing") among other things

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.60") [1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")

#### MPEnded

Triggered when the server switches off from "playing" state (mission ends, server closes, etc.) It's only for MP games, it is called on server and also on clients. It is not called on clients when client disconnects from server (and mission continues). This EH has no arguments passed to the code.

<addMissionEventHandler> ["MPEnded", {
// no params
}];

If client code must be executed on disconnect, this code can be used instead:

0 <spawn>
{
<waitUntil> { [!](__a)<isNull> <findDisplay> 46 };
<findDisplay> 46 <displayAddEventHandler> ["Unload",
{
// code here gets executed on the client at end of mission, whether due to player abort, loss of connection, or mission ended by server
// might not work on headless clients
}];
};

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

#### EntityCreated

Triggered when an entity is created.

ⓘ

Unlike most event handlers, the argument is entity [Object](Object "Object") and not an array containing the entity. However, it is recommended to use [params](params "params") to make sure the code remains compatible in case the event arguments are expanded in the future.

⚠

This event is called before variable namespace is copied to **remote** respawning entity, keep this in mind so your [setVariables](setVariable "setVariable") are not overwritten in the next frame. [EntityRespawned](#EntityRespawned) always fires after variable namespace is copied to new entity regardless of locality.

<addMissionEventHandler> ["EntityCreated", {
<params> ["_entity"];
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### EntityDeleted

Triggered when an entity is deleted. It only triggers for objects that support the "Deleted" event handler, such as vehicles, soldiers, animals, and houses. Simple objects for example are not supported.

ⓘ

Unlike most event handlers, the argument is entity [Object](Object "Object") and not an array containing the entity. However, it is recommended to use [params](params "params") to make sure the code remains compatible in case the event arguments are expanded in the future.

<addMissionEventHandler> ["EntityDeleted", {
<params> ["_entity"];
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

#### EntityKilled

Triggered when an entity is killed.

<addMissionEventHandler> ["EntityKilled", {
<params> ["_unit", "_killer", "_instigator", "_useEffects"];
}];

* unit: [Object](Object "Object") - entity that was killed
* killer: [Object](Object "Object") - the killer (vehicle or person)
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") instigator: [Object](Object "Object") - person who pulled the trigger
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68") useEffects: [Boolean](Boolean "Boolean") - same as *useEffects* in [setDamage](setDamage "setDamage") alt syntax

---

It's worth noting that *instigator* param is [objNull](objNull "objNull") during road kill. To work around this issue try:

<addMissionEventHandler> ["EntityKilled", {
<params> ["_killed", "_killer", "_instigator"];
<if> (<isNull> _instigator) <then> { _instigator [=](a___b) <UAVControl> <vehicle> _killer <select> 0 }; // UAV/UGV player operated road kill
<if> (<isNull> _instigator) <then> { _instigator [=](a___b) _killer }; // player driven vehicle road kill
<hint> <format> ["Killed By %1", <name> _instigator];
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

#### EntityRespawned

Triggered when an entity is respawned.

<addMissionEventHandler> ["EntityRespawned", {
<params> ["_newEntity", "_oldEntity"];
}];

* newEntity: [Object](Object "Object") - respawned entity
* oldEntity: [Object](Object "Object") - corpse/wreck

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")

#### ExtensionCallback

Triggered when an  [extension](callExtension "callExtension") calls provided function pointer with 3 params.

<addMissionEventHandler> ["ExtensionCallback", {
<params> ["_name", "_function", "_data"];
}];

* name: [String](String "String") - user provided param
* function: [String](String "String") - user provided param
* data: [String](String "String") - user provided param

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

#### GroupCreated

Triggered when a [Group](Group "Group") is created. Note that the group contains **no** units at that point!

<addMissionEventHandler> ["GroupCreated", {
<params> ["_group"];
}];

* group: [Group](Group "Group") - the created group

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

#### GroupDeleted

Triggered when a [Group](Group "Group") is [manually](deleteGroup "deleteGroup") or [automatically](deleteGroupWhenEmpty "deleteGroupWhenEmpty") deleted.

<addMissionEventHandler> ["GroupDeleted", {
<params> ["_group"];
}];

* group: [Group](Group "Group") - the deleted group

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### GroupIconClick

Executes assigned code when user clicks on the HC group icon on the map. If [groupIconSelectable](groupIconSelectable "groupIconSelectable") is [true](true "true"), LMB clicking (firing) at the HC group icon on the HUD will also trigger the event. To set group icon selectable use [setGroupIconsSelectable](setGroupIconsSelectable "setGroupIconsSelectable"). Stackable version of [onGroupIconClick](onGroupIconClick "onGroupIconClick").

<addMissionEventHandler> ["GroupIconClick", {
<params> [
"_is3D", "_group", "_waypointId",
"_mouseButton", "_posX", "_posY",
"_shift", "_control", "_alt"
];
}];

* is3D: [Boolean](Boolean "Boolean") - [true](true "true") if HUD icon, [false](false "false") if main map icon
* group: [Group](Group "Group") - group the icon belonds to
* waypointId: [Number](Number "Number") - waypoint ID
* mouseButton: [Number](Number "Number") - mouse button: 0 - ![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button"), 1 - ![Right Mouse Button](/wikidata/images/thumb/8/84/mouse-button-right.png/32px-mouse-button-right.png "Right Mouse Button") (only applicable to IconClick)
* posX: [Number](Number "Number") - screen X of the mouse
* posY: [Number](Number "Number") - screen Y of the mouse
* shift: [Boolean](Boolean "Boolean") - [true](true "true") if `⇧ Shift` key was pressed
* ctrl: [Boolean](Boolean "Boolean") - [true](true "true") if `Ctrl` key was pressed
* alt: [Boolean](Boolean "Boolean") - [true](true "true") if `Alt` key was pressed

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### GroupIconOverEnter

**Continuously** executes assigned code when user hovers with pointer over the HC group icon, either on the HUD or the main map. [groupIconSelectable](groupIconSelectable "groupIconSelectable") must be set to [true](true "true") for this EH to work at all. To set group icon selectable use [setGroupIconsSelectable](setGroupIconsSelectable "setGroupIconsSelectable"). When EH fires over the HUD icon, X and Y coordinates will change depending on the position of the pointer in relation to the icon area. When over main map, the X and Y do not change and indicate icon center. Stackable version of [onGroupIconOverEnter](onGroupIconOverEnter "onGroupIconOverEnter").

<addMissionEventHandler> ["GroupIconOverEnter", {
<params> [
"_is3D", "_group", "_waypointId",
"_posX", "_posY",
"_shift", "_control", "_alt"
];
}];

* is3D: [Boolean](Boolean "Boolean") - [true](true "true") if HUD icon, [false](false "false") if main map icon
* group: [Group](Group "Group") - group the icon belonds to
* waypointId: [Number](Number "Number") - waypoint ID
* posX: [Number](Number "Number") - screen X of the mouse
* posY: [Number](Number "Number") - screen Y of the mouse
* shift: [Boolean](Boolean "Boolean") - [true](true "true") if `⇧ Shift` key was pressed
* ctrl: [Boolean](Boolean "Boolean") - [true](true "true") if `Ctrl` key was pressed
* alt: [Boolean](Boolean "Boolean") - [true](true "true") if `Alt` key was pressed

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### GroupIconOverLeave

Executes assigned code when user moves the pointer away from HC group icon it was over. Fires either for on the HUD icons or the main map HC icons. [groupIconSelectable](groupIconSelectable "groupIconSelectable") must be set to [true](true "true") for this EH to work at all. To set group icon selectable use [setGroupIconsSelectable](setGroupIconsSelectable "setGroupIconsSelectable"). Stackable version of [onGroupIconOverLeave](onGroupIconOverLeave "onGroupIconOverLeave").

<addMissionEventHandler> ["GroupIconOverLeave", {
<params> [
"_is3D", "_group", "_waypointId",
"_posX", "_posY",
"_shift", "_control", "_alt"
];
}];

* is3D: [Boolean](Boolean "Boolean") - [true](true "true") if HUD icon, [false](false "false") if main map icon
* group: [Group](Group "Group") - group the icon belonds to
* waypointId: [Number](Number "Number") - waypoint ID
* posX: [Number](Number "Number") - screen X of the mouse
* posY: [Number](Number "Number") - screen Y of the mouse (Y is always 0 when leaving HUD icon for some reason)
* shift: [Boolean](Boolean "Boolean") - [true](true "true") if `⇧ Shift` key was pressed
* ctrl: [Boolean](Boolean "Boolean") - [true](true "true") if `Ctrl` key was pressed
* alt: [Boolean](Boolean "Boolean") - [true](true "true") if `Alt` key was pressed

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.90") [1.90](offline_stub "Category:Introduced with Arma 3 version 1.90")

#### HandleAccTime

Fires when user changes time acceleration with +/- keys in SP or [setAccTime](setAccTime "setAccTime") command. If the code returns [true](true "true") the on-screen message confirming the change is not displayed. Doesn't fire if desired value is already set.

<addMissionEventHandler> ["HandleAccTime", {
<params> ["_currentTimeAcc", "_prevTimeAcc", "_messageSuppressed"];
}];

* currentTimeAcc: [Number](Number "Number") - current value
* prevTimeAcc: [Number](Number "Number") - previous value
* messageSuppressed: [Boolean](Boolean "Boolean") - [true](true "true") if on-screen message was suppressed

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

#### HandleChatMessage

Fires when a message is received, before adding it to the chat feed. Fires clientside.

ⓘ

* On a dedicated server and headless client it fires only for global (channel 0) and system messages (channel 16).
* The HandleChatMessage EH can be used to disable/modify system messages like "Player NAME connecting/is losing connection".

⚠

Does not trigger for any of the chat related script command such as [systemChat](systemChat "systemChat"), [sideChat](sideChat "sideChat"), or other  [chat commands](offline_stub "Category:Command Group: Radio and Chat").

The output message could be overridden:

* Return [true](true "true") to block incoming chat message from being added to the chat feed.
* Return [String](String "String") to replace the chat message content but not the sender name.
* Return [Array](Array "Array") [from, text] to replace both the chat message content and the the sender's name.

⚠

Only the last added HandleChatMessage EH with override will be used to override the message.

⚠

Do not put any of the chat related script command such as [systemChat](systemChat "systemChat"), [sideChat](sideChat "sideChat"), etc in this EH code as it would naturally cause recursion and the game will freeze.

<addMissionEventHandler> ["HandleChatMessage", {
<params> ["_channel", "_owner", "_from", "_text", "_person", "_name", "_strID", "_forcedDisplay", "_isPlayerMessage", "_sentenceType", "_chatMessageType", "_params"];
}];

* channel: [Number](Number "Number") - see [radio channel indices](Description.ext#disableChannels "Description.ext") (16 for system chat message for example)
* owner: [Number](Number "Number") - [owner](owner "owner") id of the sender:
  + in SP: 0
  + in MP with no sender: [clientOwner](clientOwner "clientOwner")
  + in MP with sender: sender's [clientOwner](clientOwner "clientOwner"), or if AI - creator id part of [netId](netId "netId") of the AI
* from: [String](String "String") - sender's formatted name as appeared on the chat
* text: [String](String "String") - the chat message
* person: [Object](Object "Object") - sender's object
* name: [String](String "String") - sender's [name](name "name"), could be different from from
* strID: [String](String "String") - sender's network player ID (marker id):
  + "-1": means not available
  + "0": means  [isPlayer](player "player") in SP
  + "1": means AI in SP or MP
  + >1: [getPlayerID](getPlayerID "getPlayerID") in MP
* forcedDisplay: [Boolean](Boolean "Boolean") - if the message should be displayed when the chat list is disabled (when [enableRadio](enableRadio "enableRadio") is set to [false](false "false") radio protocol messages won't display)
* isPlayerMessage: [Boolean](Boolean "Boolean") - if the message is addressed to [player](player "player")
* sentenceType: [Number](Number "Number") - 0: Normal type, 1: Protocol type
* chatMessageType: [Number](Number "Number") - 0: Generic type, 1: SimpleMove type, 2: KillConfirmation type
* params: [Array](Array "Array") of [Strings](String "String") - sentence parameters, if any

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32") [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

#### HandleDisconnect

Triggered right after a player disconnects from the game, more accurately when a player-controlled unit changes ownership due to the owning player being disconnected (disconnected player information is no available through e.g [getUserInfo](getUserInfo "getUserInfo") anymore).
Similar to the [PlayerDisconnected](#PlayerDisconnected) event but contains the unit occupied by the player before their disconnection.
Must be added on the server and triggers only on the server.

⚠

A player disconnecting while not controlling a unit (not spawned, deleted unit, etc) does **not** trigger this event.

<addMissionEventHandler> ["HandleDisconnect", {
<params> ["_unit", "_id", "_uid", "_name"];
<true>;
}];

* unit: [Object](Object "Object") - unit formerly occupied by player
* id: [Number](Number "Number") - same as _id in [onPlayerDisconnected](onPlayerDisconnected "onPlayerDisconnected")
* uid: [String](String "String") - same as _uid in [onPlayerDisconnected](onPlayerDisconnected "onPlayerDisconnected")
* name: [String](String "String") - same as _name in [onPlayerDisconnected](onPlayerDisconnected "onPlayerDisconnected")

**Override**: if this EH code returns [true](true "true"), the unit, previously occupied by player, gets transferred to the server, becomes AI and continues to live, even with [description.ext](Description.ext "Description.ext") param disabledAI = 1;.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### HCGroupSelectionChanged

Executes assigned code when user selects available HC group (F1, F2…). Stackable version of [onHCGroupSelectionChanged](onHCGroupSelectionChanged "onHCGroupSelectionChanged").

<addMissionEventHandler> ["HCGroupSelectionChanged", {
<params> ["_group", "_isSelected"];
}];

* group: [Group](Group "Group") - group selected (same as _group param)
* isSelected: [Boolean](Boolean "Boolean") - [true](true "true") if selected (same as _isSelected param)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

#### Loaded

Triggered when mission is loaded from save.

⚠

"Loaded" event handler should be added BEFORE the mission is loaded from save. Placing it in a [function](Arma_3__Functions_Library "Arma 3: Functions Library") with preInit = 1; usually does the trick.

<addMissionEventHandler> ["Loaded", {
<params> ["_saveType"];
}];

* savingType: [String](String "String") - one of "autosaveold", "autosave", "save", "save2", "save3", "save4", "save5", "save6", "continue" or "".
  + "save" - custom save, achieved by pressing SAVE button in the pause menu
  + "autosave" - automatic checkpoint, saved using [saveGame](saveGame "saveGame") command
  + "continue" - saved when leaving a mission to the main menu

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

#### Map

Triggered when map is opened or closed either by user action or script command [openMap](openMap "openMap").

<addMissionEventHandler> ["Map", {
<params> ["_mapIsOpened", "_mapIsForced"];
}];

* mapIsOpened: [Boolean](Boolean "Boolean") - [true](true "true") if map is opened
* mapIsForced: [Boolean](Boolean "Boolean") - [true](true "true") if map is forced

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### MapSingleClick

Executes when the player clicks anywhere on the main map. Stackable version of [onMapSingleClick](onMapSingleClick "onMapSingleClick") with the limitation that it does not have the ability to override the click (e.g. to prevent the player from placing the [custom waypoint](customWaypointPosition "customWaypointPosition") with `⇧ Shift` + ![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button")). Since the introduction of [_thisArgs](Magic_Variables#thisArgs) for [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler") in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04"), this EH also supports custom arguments (just like [onMapSingleClick](onMapSingleClick "onMapSingleClick")).

<addMissionEventHandler> ["MapSingleClick", {
<params> ["_units", "_pos", "_alt", "_shift"];
}];

* units: [Array](Array "Array") - leader selected units, same as [groupSelectedUnits](groupSelectedUnits "groupSelectedUnits") (same as [onMapSingleClick](onMapSingleClick "onMapSingleClick")'s _units variable)
* pos: [Array](Array "Array") - world [Position3D](Position#Introduction "Position") of the click in format [x, y, 0] (same as [onMapSingleClick](onMapSingleClick "onMapSingleClick")'s _pos variable)
* alt: [Boolean](Boolean "Boolean") - [true](true "true") if `Alt` key was pressed (same as [onMapSingleClick](onMapSingleClick "onMapSingleClick")'s _alt variable)
* shift: [Boolean](Boolean "Boolean") - [true](true "true") if `⇧ Shift` key was pressed (same as [onMapSingleClick](onMapSingleClick "onMapSingleClick")'s _shift variable)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

#### MarkerCreated

Executes when a marker is created either by a user or via script command.

<addMissionEventHandler> ["MarkerCreated", {
<params> ["_marker", "_channelNumber", "_owner", "_local"];
}];

* marker: [String](String "String") - the name of the created marker, can be used with the [marker commands](offline_stub "Category:Command Group: Markers")
* channelNumber: [Number](Number "Number") - [channel](Channel_IDs "Channel IDs") in which the marker was created
* owner: [Object](Object "Object") - player that created the marker or [objNull](objNull "objNull")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04") local: [Boolean](Boolean "Boolean") - [true](true "true") if the event originated locally, [false](false "false") if it came over the network

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

#### MarkerDeleted

Executes immediately before a marker is deleted either by a user or via script command.

<addMissionEventHandler> ["MarkerDeleted", {
<params> ["_marker", "_local", "_deleter"];
}];

* marker: [String](String "String") - the name of the deleted marker
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04") local: [Boolean](Boolean "Boolean") - [true](true "true") if the event originated locally, [false](false "false") if it came over the network
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") deleter: [Object](Object "Object") - the player/curator unit that deleted the marker

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

#### MarkerUpdated

Executes when a marker is changed.

⚠

Changing the marker in the EH code will lead to an infinite loop and the game will crash!

<addMissionEventHandler> ["MarkerUpdated", {
<params> ["_marker", "_local"];
}];

* marker: [String](String "String") - the name of the marker
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04") local: [Boolean](Boolean "Boolean") - [true](true "true") if the event originated locally, [false](false "false") if it came over the network

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

#### OnUserConnected

Executes assigned code on user joining server.

<addMissionEventHandler> ["OnUserConnected", {
<params> ["_networkId", "_clientStateNumber", "_clientState"];
}];

* networkId: [String](String "String") - user network id (see [getPlayerID](getPlayerID "getPlayerID"), [allUsers](allUsers "allUsers"))
* clientStateNumber: [Number](Number "Number") - client state number (see [getClientStateNumber](getClientStateNumber "getClientStateNumber")) - always 1
* clientState: [String](String "String") - client state (see [getClientState](getClientState "getClientState")) - always "CREATED"

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

#### OnUserDisconnected

Executes assigned code on user leaving server.

<addMissionEventHandler> ["OnUserDisconnected", {
<params> ["_networkId", "_clientStateNumber", "_clientState"];
}];

* networkId: [String](String "String") - user network id (see [getPlayerID](getPlayerID "getPlayerID"), [allUsers](allUsers "allUsers"))
* clientStateNumber: [Number](Number "Number") - client state number (see [getClientStateNumber](getClientStateNumber "getClientStateNumber")) - always 0
* clientState: [String](String "String") - client state (see [getClientState](getClientState "getClientState")) - always "NONE"

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

#### OnUserClientStateChanged

Executes assigned code for every stage of user client state change.

<addMissionEventHandler> ["OnUserClientStateChanged", {
<params> ["_networkId", "_clientStateNumber", "_clientState"];
}];

* networkId: [String](String "String") - user network id (see [getPlayerID](getPlayerID "getPlayerID"), [allUsers](allUsers "allUsers"))
* clientStateNumber: [Number](Number "Number") - client state number (see [getClientStateNumber](getClientStateNumber "getClientStateNumber"))
* clientState: [String](String "String") - client state (see [getClientState](getClientState "getClientState"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

#### OnUserAdminStateChanged

Executes assigned code after user logs in, gets voted in or logs out as admin.

<addMissionEventHandler> ["OnUserAdminStateChanged", {
<params> ["_networkId", "_loggedIn", "_votedIn"];
}];

* networkId: [String](String "String") - user network id (see [getPlayerID](getPlayerID "getPlayerID"), [allUsers](allUsers "allUsers"))
* loggedIn: [Boolean](Boolean "Boolean") - [true](true "true") if user logged in or got voted in as admin, [false](false "false") if logged out (see [admin](admin "admin"))
* votedIn: [Boolean](Boolean "Boolean") - [true](true "true") if user got voted in as admin, [false](false "false") otherwise (see [admin](admin "admin"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

#### OnUserSelectedPlayer

Executes assigned code after player object is selected for user to take over control, the ownership information is broadcast and request to sync is made but the object is still owned by previous owner for a short time.

<addMissionEventHandler> ["OnUserSelectedPlayer", {
<params> ["_networkId", "_playerObject", "_attempts"];
}];

* networkId: [String](String "String") - user network id (see [getPlayerID](getPlayerID "getPlayerID"), [allUsers](allUsers "allUsers"))
* playerObject: [Object](Object "Object") - player object to be controlled by the user (see [player](player "player"), [selectPlayer](selectPlayer "selectPlayer"))
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") attempts: [Number](Number "Number") - how many times server was trying to obtain non-null playerObject. Current threshold after which the event will fire anyway is 50.

⚠

This is the earliest the player object is known when player joins the server, but it is not local to the user yet, so there is a wait time depending on network connection. When player respawns, the unit created on the client and so it might take a while before server has valid player object. From Arma 3 v2.18 the server will pospone this event until the object is not null, or until it tried 50 times, whichever is earlier. The best approach to handle this matter and get notified about completion of the transfer of the ownership is to use ["Local"](Arma_3__Event_Handlers#Local "Arma 3: Event Handlers") entity event handler, like so:

<addMissionEventHandler> ["OnUserSelectedPlayer", {
<params> ["_networkId", "_playerObject", "_attempts"];
_playerObject <addEventHandler> ["Local",
{
<params> ["_player"];
_player <removeEventHandler> ["Local", [_thisEventHandler](Magic_Variables#thisEventHandler)];
// code to handle _player
}];
}];

Note that the player object would change locality again if the user goes to lobby.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

#### OnUserKicked

Executes assigned code after after a user has been kicked from the server providing kick reason. The possible values for 'kickTypeNumber' and 'kickType' are:  
0 : "TIMEOUT", 1 : "DISCONNECTED", 2 : "KICKED", 3 : "BANNED", 4 : "MISSING ADDON", 5 : "BAD CD KEY", 6 : "CD KEY IN USE", 7 : "SESSION LOCKED", 8 : "BATTLEYE", 9 : "STEAM CHECK", 10 : "DLC CONTENT", 11 : "GS TIMEOUT", 12 : "SCRIPT", 13 : "OTHER"

<addMissionEventHandler> ["OnUserKicked", {
<params> ["_networkId", "_kickTypeNumber", "_kickType", "_kickReason", "_kickMessageIncReason"];
}];

* networkId: [String](String "String") - user network id (see [getPlayerID](getPlayerID "getPlayerID"), [allUsers](allUsers "allUsers"))
* kickTypeNumber: [Number](Number "Number") - kick type number (see above)
* kickType: [String](String "String") - kick type (see above)
* kickReason: [String](String "String") - reason given for the kick by the admin or by other means
* kickMessageIncReason: [String](String "String") - formatted engine message including the given reason

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58") [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

#### PlayerConnected

Executes assigned code when client joins the mission in MP. Stackable version of [onPlayerConnected](onPlayerConnected "onPlayerConnected").

<addMissionEventHandler> ["PlayerConnected", {
<params> ["_id", "_uid", "_name", "_jip", "_owner", "_idStr"];
}];

* id: [Number](Number "Number") - unique DirectPlay ID (very large number). It is also the same id used for user placed markers
* uid: [String](String "String") - [getPlayerUID](getPlayerUID "getPlayerUID") of the joining client. The same as Steam ID
* name: [String](String "String") - [profileName](profileName "profileName") of the joining client
* jip: [Boolean](Boolean "Boolean") - [didJIP](didJIP "didJIP") of the joining client
* owner: [Number](Number "Number") - [owner](owner "owner") id of the joining client
* idStr: [String](String "String") - same as _id but in string format, so it can be exactly compared to [user marker](allMapMarkers "allMapMarkers") ids

ⓘ

**0** and **1** are special values:

* **0** means **everyone** (including the server)
* **1** means **current machine** but **is not implemented** and should **not** be used.

If a dedicated server was started without '-autoInit' option and this EH was created on server, on first GUI client this EH also fires against server, but after first client.
In mission's initServer.sqf:

<addMissionEventHandler> ["PlayerConnected", {
<diag_log> "Client connected";
<diag_log> [_this](Magic_Variables#this);
}];

In RPT:

```
2016/12/16, 15:39:09 "Client connected"
2016/12/16, 15:39:09 [1.51343e+009,"7xxxxxxxxxxxxxxx1","longbow",false,3,"1513430065"]
2016/12/16, 15:39:34  Mission id: 5071d20b183e9580d0ee4f95f413ca18681d6165
2016/12/16, 15:39:34 "Client connected"
2016/12/16, 15:39:34 [2,"","__SERVER__",false,2,"2"]
```

That happens only for GUI clients, if HC client connects first, EH does not fire for server.  
If dedicated server was started with -autoInit option, this EH does not fire against server, only for future clients, and all further clients appear to be JIP'ed.  
Interesting moment for headless clients, for headless clients instead of [getPlayerUID](getPlayerUID "getPlayerUID"), handler gets string like "HC12160", where '12160' is headless client process ID (matches HC's PID observed in windows task manager)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58") [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

#### PlayerDisconnected

Executes assigned code when client leaves the mission in MP. Stackable version of [onPlayerDisconnected](onPlayerDisconnected "onPlayerDisconnected").

<addMissionEventHandler> ["PlayerDisconnected", {
<params> ["_id", "_uid", "_name", "_jip", "_owner", "_idstr"];
}];

* id: [Number](Number "Number") - unique DirectPlay ID (very large number). It is also the same id used for user placed markers (same as _id param)
* uid: [String](String "String") - [getPlayerUID](getPlayerUID "getPlayerUID") of the leaving client. The same as Steam ID (same as _uid param)
* name: [String](String "String") - [profileName](profileName "profileName") of the leaving client (same as _name param)
* jip: [Boolean](Boolean "Boolean") - [didJIP](didJIP "didJIP") of the leaving client (same as _jip param)
* owner: [Number](Number "Number") - [owner](owner "owner") id of the leaving client (same as _owner param)
* idstr: [String](String "String") - same as id but in string format, so could be exactly compared to  [user marker](allMapMarkers "allMapMarkers") ids

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

#### PlayerViewChanged

Fired on player view change. Player view changes when player is changing body due to [teamSwitch](teamSwitch "teamSwitch"), gets in out of a vehicle or operates UAV for example.

<addMissionEventHandler> ["PlayerViewChanged", {
<params> [
"_oldUnit", "_newUnit", "_vehicleIn",
"_oldCameraOn", "_newCameraOn", "_uav"
];
}];

* oldUnit: [Object](Object "Object") - player body before EH fired
* newUnit: [Object](Object "Object") - player body after EH fired
* vehicleIn: [Object](Object "Object") - vehicle player is in ([objNull](objNull "objNull") if not in vehicle)
* oldCameraOn: [Object](Object "Object") - [cameraOn](cameraOn "cameraOn") before EH fired
* newCameraOn: [Object](Object "Object") - [cameraOn](cameraOn "cameraOn") after EH fired
* uav: [Object](Object "Object") - UAV reference if player is operating one ([objNull](objNull "objNull") if not operating UAV)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### PreloadStarted

Executes assigned code before the mission preload screen. Stackable version of [onPreloadStarted](onPreloadStarted "onPreloadStarted").

⚠

This event handler also fires on client after user closes the main map.

<addMissionEventHandler> ["PreloadStarted", {
// no params
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### PreloadFinished

Executes assigned code after the mission preload screen. Stackable version of [onPreloadFinished](onPreloadFinished "onPreloadFinished").

⚠

This event handler also fires on client after user closes the main map.

<addMissionEventHandler> ["PreloadFinished", {
// no params
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

#### ProjectileCreated

Triggered when a projectile is created.

<addMissionEventHandler> ["ProjectileCreated", {
<params> ["_projectile"];
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### SaveGame

Triggered just BEFORE the game saving process started but [isSaving](isSaving "isSaving") is already set to [true](true "true"). To know when the saving is finished check when [isSaving](isSaving "isSaving") returns [false](false "false").

<addMissionEventHandler> ["SaveGame", {
<params> ["_saveType"];
}];

* saveType: [String](String "String") - one of "autosaveold", "autosave", "save", "save2", "save3", "save4", "save5", "save6", "continue" or "".

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

#### ScriptError

Triggered when a script error occurs. See also the [-showScriptErrors](Arma_3__Startup_Parameters#Developer_Options "Arma 3: Startup Parameters") [startup parameter](Arma_3__Startup_Parameters "Arma 3: Startup Parameters").

ⓘ

Event Handlers have a recursion check. Most of them have a level limit set to **1**;
**ScriptError** has it set to **2** - meaning that an error occuring inside the Event Handler will trigger once more the EH, but no more than two times total.

<addMissionEventHandler> ["ScriptError", {
<params> ["_errorText", "_sourceFile", "_lineNumber", "_errorPos", "_content", "_stackTraceOutput"];
}];

* errorText: [String](String "String") - e.g. "Zero Divisor"
* sourceFile: [String](String "String") - empty string if spawned [Code](Code "Code")
* lineNumber: [Number](Number "Number") - script's line number
* errorPos: [Number](Number "Number") - script's error byte position in the script *content*
* content: [String](String "String") - the whole script's [Code](Code "Code") as [String](String "String")
* stackTraceOutput: [Array](Array "Array") - see [diag_stacktrace](diag_stacktrace "diag stacktrace") output

#### SelectedActionPerformed

RTM helicopter user action event

<addMissionEventHandler> ["SelectedActionPerformed", {
<params> ["_caller", "_target", "_enumNumber", "_actionId"];
}];

⚠

Limited or non-existent functionality

#### SelectedActionChanged

RTM helicopter user action event

<addMissionEventHandler> ["SelectedActionChanged", {
<params> ["_caller", "_target", "_enumNumber", "_actionId"];
}];

⚠

Limited or non-existent functionality

#### SelectedRotorLibActionPerformed

RTM helicopter user action event

<addMissionEventHandler> ["SelectedRotorLibActionPerformed", {
<params> ["_caller", "_target", "_enumNumber", "_actionId"];
}];

⚠

Works only for key press combination RightCtrl + W, which is the binding for helicopter wheels brakes. It fires with or without Advanced Flight Model enabled. The enum number returned is 4 and 5, probably because the enum is structured like this:  

0: HelicopterAutoTrimOn  
1: HelicopterAutoTrimOff  
2: HelicopterTrimOn  
3: HelicopterTrimOff  
4: WheelsBrakeOn

5: WheelsBrakeOff

#### SelectedRotorLibActionChanged

RTM helicopter user action event

<addMissionEventHandler> ["SelectedRotorLibActionChanged", {
<params> ["_caller", "_target", "_enumNumber", "_actionId"];
}];

⚠

Limited or non-existent functionality

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

#### Service

Executes assigned code when a serviced vehicle gets rearmed, repaired or refueled. The code executes with interval while the serviced vehicle receives service. If the code returns [true](true "true") the default on-screen service message is not shown.

<addMissionEventHandler> ["Service", {
<params> ["_serviceVehicle", "_servicedVehicle", "_serviceType", "_needsService", "_autoSupply"];
}];

* serviceVehicle: [Object](Object "Object") - service vehicle
* servicedVehicle: [Object](Object "Object") - vehicle receiving service
* serviceType: [Number](Number "Number") - 0 - MINOR REPAIR, 1 - REPAIR, 2 - REFUEL, 3 - REARM
* needsService: [Number](Number "Number") - how much serviced vehicle  [needsSevice](needService "needService"), 0..1 where 0 - no need, 1 - need a lot
* autoSupply: [Boolean](Boolean "Boolean") - [true](true "true") if supply started by proximity, [false](false "false") if supply started due to user action

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

#### TeamSwitch

Executes assigned code when player teamswitches. Stackable version of [onTeamSwitch](onTeamSwitch "onTeamSwitch").

<addMissionEventHandler> ["TeamSwitch", {
<params> ["_previousUnit", "_newUnit"];
}];

* previousUnit: [Object](Object "Object") - switching from unit (same as _from param)
* newUnit: [Object](Object "Object") - switching to unit (same as _to param)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

#### UAVCrewCreated

Fires when UAV or UGV is assembled from Backpack after the AI crew is created

<addMissionEventHandler> ["UAVCrewCreated", {
<params> ["_uav", "_driver", "_gunner"];
}];

* uav: [Object](Object "Object") - the assembled weapon
* driver: [Object](Object "Object") - AI driver
* gunner: [Object](Object "Object") - AI gunner

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Mission_Event_Handlers&oldid=377951>"

[Categories](offline_stub "Special:Categories"):

* [Event Handlers](offline_stub "Category:Event Handlers")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")