From Bohemia Interactive Community

(Redirected from [Arma 3: Event Handlers: Eden Editor](index "Arma 3: Event Handlers: Eden Editor"))  

Categories: [To-do](offline_stub "Category:To-do")[Eden Editor: Modding](offline_stub "Category:Eden Editor: Modding")[Event Handlers](offline_stub "Category:Event Handlers")

## Editor Event Handlers

[Eden Editor](offline_stub "Category:Eden Editor") Event Handlers are added to the editor instance and will remain active for the duration of a session.
Launching a preview will keep the event handlers, but closing the editor will erase all of them and you will have to add them again on the next Eden instance.

### Related commands

* [add3DENEventHandler](add3DENEventHandler "add3DENEventHandler")
* [remove3DENEventHandler](remove3DENEventHandler "remove3DENEventHandler")

### Event Scripts

* See [init3DEN.sqf](Event_Scripts#init3DEN.sqf "Event Scripts")

### Config

Alternatively, you can define event handlers directly in the config.
Use your custom section (**mySection** in the example) to prevent overriding handlers from other sources.
Handlers defined here will automatically be added when Eden Editor is opened.

```
class Cfg3DEN
{
	class EventHandlers
	{
		class mySection
		{
			onUndo = "hint 'Undo';";
			// <handlerName> = <handlerExpression>
		};
	};
};
```

### Events

The following [Magic Variables](Magic_Variables "Magic Variables") are available inside the event's code:

* Event Handler parameters are accessible via [_this](Magic_Variables#this) (only if event has parameters)
* The Event Handler type is available as [_thisEvent](Magic_Variables#thisEvent)
* The Event Handler index is available as [_thisEventHandler](Magic_Variables#thisEventHandler)

ⓘ

* Most handlers do not receive any arguments; this is intended, as in most cases required data can be obtained using either [get3DENActionState](get3DENActionState "get3DENActionState") or specialised 'get*' [Eden Editor commands](offline_stub "Category:Command Group: Eden Editor").
* Note that unlike [object's](Arma_3__Event_Handlers "Arma 3: Event Handlers") or [mission's](Arma_3__Mission_Event_Handlers "Arma 3: Mission Event Handlers") event handlers, the **On** prefix is present in both config and command event name.

#### Init

Is executed when [Eden Editor](Eden_Editor "Eden Editor") display was created. Only happens when Eden Editor is opened for the first time during game session, only available through config modding.

```
init = " params ['_display3DEN']; systemChat 'First Eden launch this session'; ";
```

* display3DEN: [Display](Display "Display")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### OnBeforeMissionPreview

Runs before the scenario preview is started. If an event handler of this type returns [true](true "true"), the mission preview will not be initialised.

<add3DENEventHandler> ["OnBeforeMissionPreview", {
<params> ["_isPreviewMultiplayer"];
}];

#### OnConnectingStart

When [Connecting](Eden_Editor__Connecting "Eden Editor: Connecting") operation is initiated.

<add3DENEventHandler> ["OnConnectingStart", {
<params> ["_class", "_from"];
}];

* class: [Config](Config "Config") - connection config class
* from: [Array of Eden Entities](Array_of_Eden_Entities "Array of Eden Entities")

#### OnConnectingEnd

When [Connecting](Eden_Editor__Connecting "Eden Editor: Connecting") operation is terminated, no matter if it was confirmed or canceled.

<add3DENEventHandler> ["OnConnectingEnd", {
<params> ["_class", "_from", "_to"];
}];

* class: Config - connection config class
* from: Array of 3DEN entities
* to: [Eden Entity](Eden_Entity "Eden Entity") (when connecting was successful) or [nil](nil "nil") (when connecting was terminated)

#### OnCopy

Fires when entities are copied.  
Also fires when entities are cut, but unlike [OnCut](#OnCut), [OnCopy](#OnCopy) fires before the entities are deleted, meaning the entities are still accessible with [get3DENSelected](get3DENSelected "get3DENSelected").

<add3DENEventHandler> ["OnCopy", {
// no arguments
}];

#### OnCut

Fires when entities are cut (after the entities have been deleted).

<add3DENEventHandler> ["OnCut", {
// no arguments
}];

#### OnDeleteUnits

When entities are deleted.

<add3DENEventHandler> ["OnDeleteUnits", {
// no arguments
}];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### OnEditableEntityAdded

When an entity gets added to the scenario. When compositions are added, the event triggers for every entity in the composition.

<add3DENEventHandler> ["OnEditableEntityAdded", {
<params> ["_entity"];
}];

entity - [Eden Entity](Eden_Entity "Eden Entity")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### OnEditableEntityRemoved

When an entity gets removed from the scenario.

<add3DENEventHandler> ["OnEditableEntityRemoved", {
<params> ["_entity"];
}];

entity - [Eden Entity](Eden_Entity "Eden Entity")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### OnEntityAttributeChanged

When an entity's attribute got changed. Fires for each changed attribute separately.

<add3DENEventHandler> ["OnEntityAttributeChanged", {
<params> ["_entity", "_property"];
}];

* entity: [Eden Entity](Eden_Entity "Eden Entity")
* property: [String](String "String") - property name of the attribute that was changed

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### OnEntityDragged

When an entity gets dragged. Fires continiously until the left mouse button is released.

<add3DENEventHandler> ["OnEntityDragged", {
<params> ["_entity"];
}];

entity - [Eden Entity](Eden_Entity "Eden Entity")

#### OnEntityMenu

When [Entity Context Menu](Eden_Editor__Entity_Context_Menu "Eden Editor: Entity Context Menu") is opened.

<add3DENEventHandler> ["OnEntityMenu", {
<params> ["_position", "_entity", "_listPath"];
}];

* position: [Array](Array "Array") - [Position](Position "Position") where user clicked to open the menu.
  + Entity position when clicked on an entity.
  + Empty array when clicked on something that doesn't have position (i.e. abstract folder in Edit list like BLUFOR, Trigger, etc.)
* entity: [Eden Entity](Eden_Entity "Eden Entity")
  + Nil when clicked on empty space
* listPath: [Array](Array "Array") - UI tree path when clicked on entity in the entity list.
  + Nil when clicked in the scene (we cannot use empty array, because that's a path to root item)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### OnEntityParentChanged

Fires when the parent of an entity changes. For example, creating waypoints, moving entities into layers or out of layers.
It seems that this EH always fires twice. First event returns [objNull](objNull "objNull") for _newParentEntityID.

<add3DENEventHandler> ["OnEntityParentChanged", {
<params> ["_affectedEntity", "_newParentEntityID"]
}];

* affectedEntity: [Array](Array "Array"), [Object](Object "Object"), [String](String "String"), [Number](Number "Number")
  + [Array](Array "Array") - waypoint
  + [Object](Object "Object") - trigger, unit, vehicle, logic
  + [String](String "String") - marker
  + [Number](Number "Number") - layer
* newParentEntityID: [Number](Number "Number") or [objNull](objNull "objNull")
  + [Number](Number "Number")- the new parent entity
  + [objNull](objNull "objNull") - If new parent entity is a system layer.

#### OnGridChange

When grid changes, either using [Toolbar](Eden_Editor__Toolbar "Eden Editor: Toolbar") option, ot by scripting command [set3DENGrid](set3DENGrid "set3DENGrid").

<add3DENEventHandler> ["OnGridChange", {
<params> ["_gridType", "_gridValue"];
}];

* gridType: [String](String "String") - can be "translation", "rotation" or "scaling"
* gridValue: [Number](Number "Number")

#### OnHistoryChange

When history changes.

<add3DENEventHandler> ["OnHistoryChange", {
// no arguments
}];

#### OnMapClosed

When map is closed.

<add3DENEventHandler> ["OnMapClosed", {
// no arguments
}];

#### OnMapOpened

When map is opened.

<add3DENEventHandler> ["OnMapOpened", {
// no arguments
}];

#### OnMessage

Handler used for showing on-screen notifications, triggered by various range of events.
Message IDs:

* 0 - Mission saved
* 1 - Mission autosaved
* 2 - Trying to move a character into full vehicle
* 3 - Moved character into enemy vehicle
* 4 - Trying to run mission without any player
* 5 - Mission exported to SP
* 6 - Mission exported to MP
* 7 - Attempting to delete a default layer

<add3DENEventHandler> ["OnMessage", {
<params> ["_messageID"];
}];

* messageID: [Number](Number "Number")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

#### OnMissionAttributeChanged

When a mission attribute or the preferences are changed.

<add3DENEventHandler> ["OnMissionAttributeChanged", {
<params> ["_section", "_property"];
}];

* section - [String](String "String") - section name, see [sections](Eden_Editor__Setting_Attributes#Sections_.26_Properties "Eden Editor: Setting Attributes")
* property - [String](String "String") - property name of the attribute, see [properties](Eden_Editor__Setting_Attributes#Sections_.26_Properties "Eden Editor: Setting Attributes")

#### OnMissionAutosave

When scenario is autosaved.

<add3DENEventHandler> ["OnMissionAutosave", {
// no arguments
}];

#### OnMissionExportSP

When a scenario is exported to singleplayer.

<add3DENEventHandler> ["OnMissionExportSP", {
// no arguments
}];

#### OnMissionExportMP

When a scenario is exported to multiplayer.

<add3DENEventHandler> ["OnMissionExportMP", {
// no arguments
}];

#### OnMissionListChange

When the current list of missions in the open/save mission dialog changes, i.e when first opened or a different folder is selected.

<add3DENEventHandler> ["OnMissionListChange", {
// no arguments
}];

#### OnMissionLoad

When scenario is loaded.

If a missing config is preventing the scenario from being loaded, this event handler will only be executed after pressing the "Force Load" button.

<add3DENEventHandler> ["OnMissionLoad", {
// no arguments
}];

#### OnMissionNew

When new scenario is started. Executed also when Eden is opened with an empty scenario.

<add3DENEventHandler> ["OnMissionNew", {
// no arguments
}];

#### OnMissionPreview

When scenario preview is started. Executed when the scenario is already loaded, so entities in it can be accessed.

<add3DENEventHandler> ["OnMissionPreview", {
<params> ["_objects", "_groups", "_waypoints", "_markers"];
}];

* objects: Array
* groups: Array
* waypoints: Array
* markers: Array

Each array is in format:

```
[entity1, id1, entity2, id2, ..., entityN, idN]
```

* entity: [Object](Object "Object"), [Group](Group "Group"), [Array](Array "Array") or [String](String "String")
* ID: [Number](Number "Number")

#### OnMissionPreviewEnd

When preview ends and user returns back to Eden Editor.

⚠

In order to manipulate entities during this event the code needs to be run [scheduled](spawn "spawn") with some [delay](sleep "sleep")!

<add3DENEventHandler> ["OnMissionPreviewEnd", {
// no arguments
}];

#### OnMissionSave

When scenario is saved.

<add3DENEventHandler> ["OnMissionSave", {
// no arguments
}];

#### OnMissionSaveAs

When *Save As* action is triggered (i.e. Save window is opened, but the mission is not necessarily saved yet).

<add3DENEventHandler> ["OnMissionSaveAs", {
// no arguments
}];

#### OnModeChange

When editing mode is changed (i.e. from Objects to Triggers).

<add3DENEventHandler> ["OnModeChange", {
// no arguments
}];

#### OnMoveGridDecrease

🚧

**[TODO](offline_stub "Category:To-do"):** this must be updated.

<add3DENEventHandler> ["OnMoveGridDecrease", {
// params ["?"];
}];

#### OnMoveGridIncrease

🚧

**[TODO](offline_stub "Category:To-do"):** this must be updated.

<add3DENEventHandler> ["OnMoveGridIncrease", {
// params ["?"];
}];

#### OnMoveGridToggle

When **translation** grid is toggled on or off.

<add3DENEventHandler> ["OnMoveGridToggle", {
// no arguments
}];

#### OnPaste

When entities are pasted.

<add3DENEventHandler> ["OnPaste", {
// no arguments
}];

#### OnPasteUnitOrig

When entities are pasted on their original positions.

<add3DENEventHandler> ["OnPasteUnitOrig", {
// no arguments
}];

#### OnRedo

When undo operation is redone.

<add3DENEventHandler> ["OnRedo", {
// no arguments
}];

#### OnRotateGridDecrease

🚧

**[TODO](offline_stub "Category:To-do"):** this must be updated.

<add3DENEventHandler> ["OnRotateGridDecrease", {
// params ["?"];
}];

#### OnRotateGridIncrease

🚧

**[TODO](offline_stub "Category:To-do"):** this must be updated.

<add3DENEventHandler> ["OnRotateGridIncrease", {
// params ["?"];
}];

#### OnRotateGridToggle

When **rotation** grid is toggled on or off.

<add3DENEventHandler> ["OnRotateGridToggle", {
// no arguments
}];

#### OnScaleGridToggle

When **area scaling** grid is toggled on or off.

<add3DENEventHandler> ["OnScaleGridToggle", {
// no arguments
}];

#### OnSearchCreate

When "SearchCreate" action is triggered (e.g. when pressing Ctrl+Shift+F).

<add3DENEventHandler> ["OnSearchCreate", {
// no arguments
}];

#### OnSearchEdit

When "SearchEdit" action is triggered (e.g. when pressing Ctrl+F).

<add3DENEventHandler> ["OnSearchEdit", {
// no arguments
}];

#### OnSelectionChange

When entity selection changes. Use [get3DENSelected](get3DENSelected "get3DENSelected") to return currently selected entities.

<add3DENEventHandler> ["OnSelectionChange", {
// no arguments
}];

#### OnServerToggle

When server is created or destroyed from the preview.

<add3DENEventHandler> ["OnServerToggle", {
// no arguments
}];

#### OnSubmodeChange

When submode (e.g. BLUFOR or OFPOR for Objects, or Modules for Systems) changes.

<add3DENEventHandler> ["OnSubmodeChange", {
// no arguments
}];

#### OnSurfaceSnapToggle

When surface snap settings are changed.

<add3DENEventHandler> ["OnSurfaceSnapToggle", {
// no arguments
}];

#### OnTerrainNew

When new terrain is loaded. Executed also when Eden is opened.

<add3DENEventHandler> ["OnTerrainNew", {
// no arguments
}];

#### OnToggleMapIDs

When map IDs are toggled with <do3DENAction> "ToggleMapIDs". Only triggers if map is open.

<add3DENEventHandler> ["OnToggleMapIDs", {
// no arguments
}];

#### OnToggleMapTextures

When map textures are toggled on or off.

<add3DENEventHandler> ["OnToggleMapTextures", {
// no arguments
}];

#### OnTogglePlaceEmptyVehicle

When the *Place vehicles with crew* is toggled on/off in Objects mode.

<add3DENEventHandler> ["OnTogglePlaceEmptyVehicle", {
// no arguments
}];

#### OnUndo

When an operation is undone.

<add3DENEventHandler> ["OnUndo", {
// no arguments
}];

#### OnVerticalToggle

When vertical mode settings are changed.

<add3DENEventHandler> ["OnVerticalToggle", {
// no arguments
}];

#### OnWidgetArea

When [area widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") is selected.

<add3DENEventHandler> ["OnWidgetArea", {
// no arguments
}];

#### OnWidgetNone

When no [widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") is selected.

<add3DENEventHandler> ["OnWidgetNone", {
// no arguments
}];

#### OnWidgetRotation

When [rotation widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") is selected.

<add3DENEventHandler> ["OnWidgetRotation", {
// no arguments
}];

#### OnWidgetScale

When [scaling widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") is selected.

<add3DENEventHandler> ["OnWidgetScale", {
// no arguments
}];

#### OnWidgetToggle

When [widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") is toggled (i.e. browsing through all widget types)

<add3DENEventHandler> ["OnWidgetToggle", {
// no arguments
}];

#### OnWidgetTranslation

When [translation widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") is selected.

<add3DENEventHandler> ["OnWidgetTranslation", {
// no arguments
}];

#### OnWorkspacePartSwitch

When [scenario phase](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases") is selected.

<add3DENEventHandler> ["OnWorkspacePartSwitch", {
// no arguments
}];

## Object Event Handlers

Editor specific event handlers can be also added directly to [objects](Eden_Editor__Object "Eden Editor: Object"), using [addEventHandler](addEventHandler "addEventHandler") command.

⚠

These handlers exist only for the duration of active workspace.
Running a preview or loading the same scenario again will erase all object event handlers, because objects themselves are despawned from the world and then created again.

### Related commands

* [addEventHandler](addEventHandler "addEventHandler")
* [removeEventHandler](removeEventHandler "removeEventHandler")

### Events

ⓘ

Most handlers do not receive any arguments.
This is intended, because in most cases, required data can be obtained using either [get3DENActionState](get3DENActionState "get3DENActionState") or specialised 'get' commands.

⚠

None of the following event handlers work for triggers.

#### AttributesChanged3DEN

Fires when object's attributes are changed. Can happen when:

* Changing the attributes by dragging, rotating or using one of the widgets
* Changing and saving the attributes from within the attributes window
* When attributes get changed using scripting commands such as [set3DENAttributes](set3DENAttributes "set3DENAttributes") or [set3DENAttribute](set3DENAttribute "set3DENAttribute")

Unlike *Dragged3DEN* this event handler will not fire continuously but only when the attributes were changed **and** saved

edenObject <addEventHandler> ["AttributesChanged3DEN", {
<params> ["_object"];
}];

* object: [Object](Object "Object") - affected object

#### ConnectionChanged3DEN

When a [connection](Eden_Editor__Connecting "Eden Editor: Connecting") is added or removed from an object.

edenObject <addEventHandler> ["ConnectionChanged3DEN", {
<params> ["_object"];
}];

* object: [Object](Object "Object") - affected object

#### RegisteredToWorld3DEN

When object is re-added to the scenario after undoing a delete operation.

edenObject <addEventHandler> ["RegisteredToWorld3DEN", {
<params> ["_object"];
}];

* object: [Object](Object "Object") - affected object

#### UnregisteredFromWorld3DEN

When object is removed from the scenario. That happens when you delete it, but also when you undo [placement](Eden_Editor__Entity_Placing "Eden Editor: Entity Placing") operation.

edenObject <addEventHandler> ["UnregisteredFromWorld3DEN", {
<params> ["_object"];
}];

* object: [Object](Object "Object") - affected object

#### Dragged3DEN

When object is **dragged** and/or **rotated**. Also triggers when widgets are used to manipulate position and orientation. Does not trigger when the object's size is changed.

edenObject <addEventHandler> ["Dragged3DEN", {
<params> ["_object"];
}];

* object: [Object](Object "Object") - affected object

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Eden_Editor_Event_Handlers&oldid=376091>"

[Categories](offline_stub "Special:Categories"):

* [To-do](offline_stub "Category:To-do")
* [Eden Editor: Modding](offline_stub "Category:Eden Editor: Modding")
* [Event Handlers](offline_stub "Category:Event Handlers")