From Bohemia Interactive Community

Category: [2D Editor](Category_2D_Editor "Category:2D Editor")

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](Category_Arma_3 "Arma 3")

The 2D-Editor is now permanently replaced by [Eden Editor](Category_Eden_Editor "Category:Eden Editor") (3D-Editor), but can still be invoked from the editor map selection screen with `Ctrl` + `O` shortcut for legacy purposes!

The **2D Mission Editor** is the primary tool for creating both singleplayer and multiplayer scenarios in majority of [Bohemia Interactive](Bohemia_Interactive "Bohemia Interactive")'s [products](Category_Projects "Category:Projects").

The focus of this article is explaining the function and effect of each option, rather than recommending which option should be used to create a desired outcome.
Many options create different effects depending on different circumstances.
The sheer amount of information presented may seem daunting at first, but remember games based on [Real Virtuality](Real_Virtuality "Real Virtuality") engine are more complex than many other games, and there is always more than one way to create the desired effect.

ⓘ

As the editor evolved through time, some features are marked by icons on the right, indicating games introducing the functionality.
If no icon is present, it means the feature was always available.

## Starting the Editor

Editor is accessible from the main menu through the button labelled "Mission Editor" or just "Editor". In Arma 2 and Take On Helicopters, this button can be found in the Singleplayer subcategory.

* [![Operation Flashpoint](/wikidata/images/thumb/4/4e/ofp_editor_menu.jpg/240px-ofp_editor_menu.jpg)](File_ofp_editor_menu.jpg "Operation Flashpoint")

  [Operation Flashpoint](Category_Operation_Flashpoint "Category:Operation Flashpoint")
* [![ArmA: Armed Assault](/wikidata/images/thumb/7/75/arma_editor_menu.jpg/288px-arma_editor_menu.jpg)](File_arma_editor_menu.jpg "ArmA: Armed Assault")

  [ArmA: Armed Assault](Category_ArmA__Armed_Assault "Category:ArmA: Armed Assault")
* [![Arma 2](/wikidata/images/thumb/0/04/arma2_editor_menu.jpg/288px-arma2_editor_menu.jpg)](File_arma2_editor_menu.jpg "Arma 2")

  [Arma 2](Category_Arma_2 "Category:Arma 2")
* [![Take On Helicopters](/wikidata/images/thumb/0/00/tkoh_editor_menu.jpg/288px-tkoh_editor_menu.jpg)](File_tkoh_editor_menu.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/9/98/arma3_editor_menu.jpg/269px-arma3_editor_menu.jpg)](File_arma3_editor_menu.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

## Controls

| Keyboard Shortcuts | | | | | |
| --- | --- | --- | --- | --- | --- |
| Function | [OFP](Category_Operation_Flashpoint "Category:Operation Flashpoint") | [ArmA](Category_ArmA__Armed_Assault "Category:ArmA: Armed Assault") | [Arma 2](Category_Arma_2 "Category:Arma 2") | [TKOH](Category_Take_On_Helicopters "Category:Take On Helicopters") | [Arma 3](Category_Arma_3 "Category:Arma 3") |
| [Units](#Units) | `F1` | | | | |
| [Groups](#Groups) | `F2` | | | | |
| [Triggers](#Triggers) | `F3` | | | | |
| [Waypoints](#Waypoints) | `F4` | | | | |
| [Synchronization](#Synchronization) | `F5` | | | | |
| [Markers](#Markers) | `F6` | | | | |
| [Modules](#Modules) | N/A | | `F7` | | |
| [New](#New) |  | | `R` | `Ctrl` + `N` | |
| [Load](#Load) |  | | | `Ctrl` + `O` | |
| [Save](#Save) |  | | | `Ctrl` + `S` | |
| [Save As](#Save_As) |  | | `S` | `Ctrl` + `⇧ Shift` + `S` | |
| [Merge](#Merge) |  | | `M` | `Ctrl` + `M` | |
| [Show IDs](#Show_IDs) |  | | | `Ctrl` + `I` | |
| [Show Textures](#Show_Textures) |  | | `T` | `Ctrl` + `T` | |
| [Preview](#Preview) | `Return ↵` | | | | |
| [Continue](#Continue) |  | | | | |
| [Intel](#Intel) |  | | | | |
| [Exit](#Exit) | `Esc` | | | | |
| [Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console") | N/A | |  | `Ctrl` + `D` | |
| [Functions](#Functions) | N/A | |  | `Ctrl` + `F` | |
| [Config Viewer](#Config_Viewer) | N/A | |  | `Ctrl` + `G` | |

## Map Controls

* **Clicking and holding ![Right Mouse Button](/wikidata/images/thumb/8/84/mouse-button-right.png/32px-mouse-button-right.png "Right Mouse Button") anywhere on the map** allows the user to pan around the map by moving the mouse.
* The **mouse wheel** and **numpad +/-** keys control the map zoom level.
* **![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button") on an entity** selects it. Selected entities are opaque, non selected entities are slightly transparent.
* **![Double Left Mouse Button](/wikidata/images/thumb/a/af/mouse-button-left-double.png/32px-mouse-button-left-double.png "Double Left Mouse Button") on an entity** generally opens the entity's editing menu. In Waypoint mode, double left clicking on a object will create a waypoint for the selected group that is attached to the clicked object.
* **![Double Left Mouse Button](/wikidata/images/thumb/a/af/mouse-button-left-double.png/32px-mouse-button-left-double.png "Double Left Mouse Button") on empty space** will create a new entity, if it is possible in the current editing mode.
* **Clicking and holding ![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button") on an entity** allows it to be dragged around the map. It is not possible to move units in group mode or move waypoints in synchronize mode.
* **Clicking and holding ![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button") on empty space** allows a drag box to be created for selecting multiple entities.
* **Holding `Ctrl`** allows the user to select more than one entity using the **drag box** or individually by **left clicking on them**.
* **`⇧ Shift` + ![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button") on an unit or waypoint** will select all entities associated with that unit's group.
* **`⇧ Shift` + ![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button") holding ![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button") on a selected entity** rotates the selected entities.
* **`⇧ Shift` + ![Left Mouse Button](/wikidata/images/thumb/b/b9/mouse-button-left.png/32px-mouse-button-left.png "Left Mouse Button") on an object with a waypoint attached to it** selects the underlaying object.
* **`⇧ Shift` + ![Double Left Mouse Button](/wikidata/images/thumb/a/af/mouse-button-left-double.png/32px-mouse-button-left-double.png "Double Left Mouse Button") entity with a waypoint** on it opens the appropriate entity's menu (rather than the waypoints).
* `Del` will erase the entity under the mouse cursor.
* `⇧ Shift` + `Del` will erase all selected entities.
* `Ctrl` + `X` will cut the selected entities to the clipboard.
* `Ctrl` + `C` will copy the selected entities to the clipboard.
* `Ctrl` + `V` will paste a copy of entities from the clipboard. Copy and pasted named entities automatically have a number appended to their names to avoid conflicts.
* `Ctrl` + `⇧ Shift` + `V` will paste a copy of entities on their original position (useful when copying units between missions).

* [![Operation Flashpoint](/wikidata/images/thumb/0/04/OFP_editor_advanced.jpg/240px-OFP_editor_advanced.jpg)](File_OFP_editor_advanced.jpg "Operation Flashpoint")

  [Operation Flashpoint](Category_Operation_Flashpoint "Category:Operation Flashpoint")
* [![ArmA: Armed Assault](/wikidata/images/thumb/8/8f/ArmA_editor.jpg/240px-ArmA_editor.jpg)](File_ArmA_editor.jpg "ArmA: Armed Assault")

  [ArmA: Armed Assault](Category_ArmA__Armed_Assault "Category:ArmA: Armed Assault")
* [![Arma 2](/wikidata/images/thumb/5/59/Arma_2_Mission_Editor.jpg/240px-Arma_2_Mission_Editor.jpg)](File_Arma_2_Mission_Editor.jpg "Arma 2")

  [Arma 2](Category_Arma_2 "Category:Arma 2")
* [![Take On Helicopters](/wikidata/images/thumb/b/b3/tkoh_editor_map.jpg/288px-tkoh_editor_map.jpg)](File_tkoh_editor_map.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/0/04/Arma_3_Mission_Editor.jpg/269px-Arma_3_Mission_Editor.jpg)](File_Arma_3_Mission_Editor.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00") [1.00](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00")

### Status Bar

Status bar on the bottom of a screen displays current map grid and cursor's XYZ coordinates.

## Mission Modes

This drop down list allows you to choose which component of a mission you are currently editing.
A single mission stores all objects and mission parameters for the intro and outro cutscenes completely separately from the gameplay component of a mission.
It is not essential to use any of these other than the mission component. While each component requires a player unit if it is to be used, the player will only have control of the unit in the *Mission* component.
In the *Intro* and *Outros*, AI will control the player's unit. The *Intro* and *Outros* will not end when the player unit dies, but must be ended using a trigger.

* **Mission** is the default. This defines the interactive component of a mission. It is the only essential part of a mission.
* **Intro** plays before the briefing screen.
* **Outro - Win** will play after the debriefing screen in the case of a Win 1-6 trigger being activated.
* **Outro - Loose** will play after the debriefing screen in the case of a Lose trigger being activated.

## Editing Modes

The mission editor is always in one of these seven modes. Each different mode allows the creation and manipulation of different types of map entities.
The required mode can be set by either clicking on the modes name/icon or pressing the associated function key.
The modes are set out in the basic order they would be used while creating a mission.

### [icon editor units.png](File_icon_editor_units.png) Units

*Main article: [Mission Editor: Units](Mission_Editor__Units "Mission Editor: Units")*

Unit mode is used to add individual units, vehicles and objects on the map. To do so, double click on the empty space where you would like to add a unit.
This will open the *Unit Menu*. You can also open the unit menu of an existing unit while in any editing mode other than waypoints by double clicking on the unit.
Note that if there is no player unit on the map, the unit menu will only allow valid player units may be placed.

* [![Operation Flashpoint](/wikidata/images/thumb/b/b1/OFP_editor_units.jpg/148px-OFP_editor_units.jpg)](File_OFP_editor_units.jpg "Operation Flashpoint")

  [Operation Flashpoint](Category_Operation_Flashpoint "Category:Operation Flashpoint")
* [![ArmA: Armed Assault](/wikidata/images/thumb/1/11/ArmA_editor_unit.jpg/165px-ArmA_editor_unit.jpg)](File_ArmA_editor_unit.jpg "ArmA: Armed Assault")

  [ArmA: Armed Assault](Category_ArmA__Armed_Assault "Category:ArmA: Armed Assault")
* [![Arma 2](/wikidata/images/thumb/a/ac/Arma2_editor_unit.jpg/220px-Arma2_editor_unit.jpg)](File_Arma2_editor_unit.jpg "Arma 2")

  [Arma 2](Category_Arma_2 "Category:Arma 2")
* [![Take On Helicopters](/wikidata/images/thumb/6/69/tkoh_editor_units.jpg/288px-tkoh_editor_units.jpg)](File_tkoh_editor_units.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/5/5c/Arma3_editor_unit.jpg/269px-Arma3_editor_unit.jpg)](File_Arma3_editor_unit.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

### [icon editor groups.png](File_icon_editor_groups.png) Groups

*Main article: [Mission Editor: Groups](Mission_Editor__Groups "Mission Editor: Groups")*

Group editing mode can be used in several ways. The primary use is to join previously placed individual entities together into groups.
Joining individual units together into groups can greatly improve their combat abilities. A group will move together, share information about enemy units and can bring greater firepower to bare on a target.
Each individual unit on the map that has no visible group links is actually in a group of it is own. When a unit is created near another unit of the same side, it will automatically be placed in the other unit's group.
To join a unit into an existing group, simply left click and hold on the unit, then drag a line to any unit of the group you wish to add it too. Release the button to join the unit into that group.
Group links are displayed by light blue line drawn from the leader to each other unit in the group.
Removing a unit from a group is done by left clicking and holding on the unit and dragging the group link line into empty space, then releasing. The highest ranking unit in a group will generally be the leader.
While it is possible to create extremely large groups, huge formations of AI units create path finding issues and can be very hard to manage for a human leader.

* [![Operation Flashpoint](/wikidata/images/thumb/1/1c/OFP_editor_group.jpg/352px-OFP_editor_group.jpg)](File_OFP_editor_group.jpg "Operation Flashpoint")

  [Operation Flashpoint](Category_Operation_Flashpoint "Category:Operation Flashpoint")
* [![ArmA: Armed Assault](/wikidata/images/thumb/c/c5/ArmA_editor_group.jpg/350px-ArmA_editor_group.jpg)](File_ArmA_editor_group.jpg "ArmA: Armed Assault")

  [ArmA: Armed Assault](Category_ArmA__Armed_Assault "Category:ArmA: Armed Assault")
* [![Arma 2](/wikidata/images/thumb/9/98/Arma2_editor_group.jpg/465px-Arma2_editor_group.jpg)](File_Arma2_editor_group.jpg "Arma 2")

  [Arma 2](Category_Arma_2 "Category:Arma 2")
* [![Take On Helicopters](/wikidata/images/thumb/2/2c/tkoh_editor_groups.jpg/288px-tkoh_editor_groups.jpg)](File_tkoh_editor_groups.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/6/6c/Arma3_editor_group.jpg/269px-Arma3_editor_group.jpg)](File_Arma3_editor_group.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

### [icon editor triggers.png](File_icon_editor_triggers.png) Triggers

*Main article: [Mission Editor: Triggers](Mission_Editor__Triggers "Mission Editor: Triggers")*

A trigger is an abstract game entity that will wait until it is [condition](#Condition) block returns true, then carry out the *On Activation* string.
When used effectively, they can make your mission seem much more dynamic and realistic.
For example, you can use a trigger to set off a siren and call reinforcements when the player is spotted near an enemy base, or to start a convoy moving when the player gives a radio command.

Triggers are represented in the mission editor by a dark blue ellipse or rectangle with a small blue flag in the centre.
Triggers may be linked to an object in [Groups Mode (F2)](#Groups), which generally means that only that object or group can activate the trigger.
Triggers can be used in various ways, for example the location and dimensions of a trigger are not always used as part of it is conditions,
and triggers do not necessarily require an *On Activation* block, instead being used to return a [list](list "list") of objects that satisfy it is conditions.
Each trigger's *Condition* block will be checked approximately twice every second for the duration of the mission.
To add a new trigger to your mission, double left click in some empty map space. The *Trigger Menu* will open.

* [![Operation Flashpoint](/wikidata/images/thumb/3/30/OFP_editor_triggers.jpg/156px-OFP_editor_triggers.jpg)](File_OFP_editor_triggers.jpg "Operation Flashpoint")

  [Operation Flashpoint](Category_Operation_Flashpoint "Category:Operation Flashpoint")
* [![ArmA: Armed Assault](/wikidata/images/thumb/0/01/ArmA_editor_trigger.jpg/165px-ArmA_editor_trigger.jpg)](File_ArmA_editor_trigger.jpg "ArmA: Armed Assault")

  [ArmA: Armed Assault](Category_ArmA__Armed_Assault "Category:ArmA: Armed Assault")
* [![Arma 2](/wikidata/images/thumb/8/8f/Arma2_editor_trigger.jpg/220px-Arma2_editor_trigger.jpg)](File_Arma2_editor_trigger.jpg "Arma 2")

  [Arma 2](Category_Arma_2 "Category:Arma 2")
* [![Take On Helicopters](/wikidata/images/thumb/3/3d/tkoh_editor_triggers.jpg/288px-tkoh_editor_triggers.jpg)](File_tkoh_editor_triggers.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/5/5d/Arma3_editor_trigger.jpg/269px-Arma3_editor_trigger.jpg)](File_Arma3_editor_trigger.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

### [icon editor waypoint.png](File_icon_editor_waypoint.png) Waypoints

*Main article: [Mission Editor: Waypoints](Mission_Editor__Waypoints "Mission Editor: Waypoints")*

[Waypoints](Waypoint "Waypoint") are used to define the route and behaviour of a group during the mission. At any point in time a group will have one active waypoint (generally the waypoint they are to move towards). Once a waypoint's conditions have been met, it will become complete and the group's next waypoint automatically becomes active. Some of a waypoint's settings will take place as the waypoint becomes active, others when the waypoint is complete.

* [![Operation Flashpoint](/wikidata/images/thumb/c/c8/OFP_editor_waypoints.jpg/180px-OFP_editor_waypoints.jpg)](File_OFP_editor_waypoints.jpg "Operation Flashpoint")

  [Operation Flashpoint](Category_Operation_Flashpoint "Category:Operation Flashpoint")
* [![ArmA: Armed Assault](/wikidata/images/thumb/a/ad/ArmA_editor_waypoint.jpg/165px-ArmA_editor_waypoint.jpg)](File_ArmA_editor_waypoint.jpg "ArmA: Armed Assault")

  [ArmA: Armed Assault](Category_ArmA__Armed_Assault "Category:ArmA: Armed Assault")
* [![Arma 2](/wikidata/images/thumb/8/83/Arma2_editor_waypoint.jpg/221px-Arma2_editor_waypoint.jpg)](File_Arma2_editor_waypoint.jpg "Arma 2")

  [Arma 2](Category_Arma_2 "Category:Arma 2")
* [![Take On Helicopters](/wikidata/images/thumb/9/91/tkoh_editor_waypoints.jpg/288px-tkoh_editor_waypoints.jpg)](File_tkoh_editor_waypoints.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/3/30/Arma3_editor_waypoint.jpg/269px-Arma3_editor_waypoint.jpg)](File_Arma3_editor_waypoint.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

### [icon editor synchro.png](File_icon_editor_synchro.png) Synchronization

*Main article: [Mission Editor: Synchronization](Mission_Editor__Synchronization "Mission Editor: Synchronization")*

Synchronization mode is used to make different groups carry out their waypoint orders at the same time, and optionally only under specific circumstances. Synchronization can seem a hard concept to understand at first, but it is a very powerful and easy to use tool. For example, synchronization can be used to organize friendly forces to wait until everyone is in position before launching a mass attack, or wait in ambush until an enemy convoy is in the perfect location before opening fire. Synchronizing links can be made between any of a group's waypoints and any number of other group's waypoints, and any number of triggers. A synchronized waypoint will not complete until all waypoints it is linked with are ready to complete, and all synchronized triggers are activated. Synchronizing links are displayed by a dark blue line connecting the entities.

To create a synchronized link between a waypoint and another group's waypoint or a trigger, simply left click and hold on the waypoint, move the mouse to the desired waypoint/trigger then release. To remove synchronization lines from a waypoint or trigger, left click on it, hold and drag a line into empty space. Note this will remove **all** synchronizing lines from that entity, so be careful.

### [icon editor marker.png](File_icon_editor_marker.png) Markers

*Main article: [Mission Editor: Markers](Mission_Editor__Markers "Mission Editor: Markers")*

Marker mode is primarily used to place visual map icons and zones on the mission map. Markers are only visible while the mission editor is in marker mode, but can still be manipulated while in other modes. To do so, hover the mouse cursor over a marker's position to display it is name. The second use of markers is to define a possible starting position for any number of objects. To do this, create a [group link](#Groups) between the marker and the object. The object will begin the mission at any one of the markers it is grouped with or at it is original position, chosen at random. This offers another way to create some randomness in a mission, with more precise control compared to using the object's *Placement radius* option. Note that any marker used in this way will still be drawn on the mission map (although setting the axis sizes to 0 can be used to hide a marker). Markers can not be attached to objects. To create a map marker, double left click in empty space.

* [![Operation Flashpoint](/wikidata/images/thumb/7/7d/OFP_editor_markers.jpg/314px-OFP_editor_markers.jpg)](File_OFP_editor_markers.jpg "Operation Flashpoint")

  [Operation Flashpoint](Category_Operation_Flashpoint "Category:Operation Flashpoint")
* [![ArmA: Armed Assault](/wikidata/images/thumb/e/e8/ArmA_editor_marker.jpg/392px-ArmA_editor_marker.jpg)](File_ArmA_editor_marker.jpg "ArmA: Armed Assault")

  [ArmA: Armed Assault](Category_ArmA__Armed_Assault "Category:ArmA: Armed Assault")
* [![Arma 2](/wikidata/images/thumb/c/cb/Arma2_editor_marker.jpg/406px-Arma2_editor_marker.jpg)](File_Arma2_editor_marker.jpg "Arma 2")

  [Arma 2](Category_Arma_2 "Category:Arma 2")
* [![Take On Helicopters](/wikidata/images/thumb/0/05/tkoh_editor_markers.jpg/288px-tkoh_editor_markers.jpg)](File_tkoh_editor_markers.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/e/ef/Arma3_editor_marker.jpg/269px-Arma3_editor_marker.jpg)](File_Arma3_editor_marker.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

### [icon editor module.png](File_icon_editor_module.png) Modules

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](Category_Introduced_with_Arma_2_version_1.00 "Category:Introduced with Arma 2 version 1.00") [1.00](Category_Introduced_with_Arma_2_version_1.00 "Category:Introduced with Arma 2 version 1.00")
[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00") [1.00](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00")

*Main article: [Mission Editor: Modules](Modules "Modules")*

Modules offers complex scripted solutions

* [![Arma 2](/wikidata/images/thumb/e/eb/Arma2_editor_modules.jpg/315px-Arma2_editor_modules.jpg)](File_Arma2_editor_modules.jpg "Arma 2")

  [Arma 2](Category_Arma_2 "Category:Arma 2")
* [![Take On Helicopters](/wikidata/images/thumb/d/da/tkoh_editor_modules.jpg/288px-tkoh_editor_modules.jpg)](File_tkoh_editor_modules.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/e/e6/Arma3_editor_modules.jpg/269px-Arma3_editor_modules.jpg)](File_Arma3_editor_modules.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

## Basic Operations

### [icon editor clear.png](File_icon_editor_clear.png) New

Remove all map entities such as units, waypoints, markers and triggers. Settings such as those defined in the Intel are retained. Be warned that there is no undo function in the mission editor.

### [icon editor load.png](File_icon_editor_load.png) Load

Allows you to load a previously saved mission. Only uncompressed mission folders in your current profiles missions folder can be loaded.

### [icon editor saveas.png](File_icon_editor_saveas.png) Save As

You can save your current mission with this menu.

* **User missions** - These missions are only available through the mission editor while using the current user profile. *Note that if you save your mission under a new name, **only** the [Mission.sqm](Mission.sqm "Mission.sqm") file will be written in the new folder*. Saving a already named *User mission* also reloads any mission support files that are in the chosen mission folder, such as [Description.ext](Description.ext "Description.ext") and [Init.sqs](Init.sqs "Init.sqs").
* **Export to single missions/multiplayer missions** - You can also choose to export your mission to either the single mission or multiplayer mission folders. This process creates a [pbo](PBO_File_Format "PBO File Format") file of the current mission folder (includes all files) in "Mission" or "MPMissions" folder in game's root.
  + Note: You have to manually create the folders, otherwise mission won't be exported.
* **Send by e-mail** - This option will create a pbo file of the mission folder and load your default email program using it as an attachment.

### [icon editor save.png](File_icon_editor_save.png) Save

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00") [1.00](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00")

Saves a currently edited mission without opening any menu, unless mission was not saved previously.

### [icon editor merge.png](File_icon_editor_merge.png) Merge

Merge will import all map data (units, groups, waypoints, triggers, etc) from one mission into the currently loaded mission.
Other settings such as those set in the [Intel Display](#Intel) are not imported.

### [icon editor id.png](File_icon_editor_id.png) Show IDs

Every object defined in the terrain you are using has an assigned ID number that can be used to refer to the object in script code.
These IDs are normally hidden for clarity, and this button toggles them on or off. IDs are only visible at high zoom levels.

### [icon editor textures.png](File_icon_editor_textures.png) Show Textures

Clicking on this option will backfill the map with the satellite map texture rather than the default white.
This gives the user an idea of the type of terrain found in an area, although the satellite map does not always correspond exactly with the ground detail textures as seen at close range.

### [icon editor preview.png](File_icon_editor_preview.png) Preview

Preview will start the mission from within the editor so that you can test the results of your labour. A player unit must be on the map for the preview button to be visible.
If shift is held down while clicking on the preview button, the mission preview will include the mission briefing and debriefing.
Note that in preview mode, some aspects of a mission may not always behave in the same way as they would if the mission was played as a single mission.
It is wise to check your mission in "single mission mode" (outside of the mission editor) before considering release.

### [icon editor continue.png](File_icon_editor_continue.png) Continue

After you have exited from the preview mode, clicking 'Continue' will allow you resume the mission from the point you left it.
Note that any changes made in the editor since you exited the preview will not be shown. You must click 'Preview' again to restart with the updated version of your mission.

### Intel

*Main article: [Mission Editor: Intel](Mission_Editor__Intel "Mission Editor: Intel")*

Intel display allows you to name your mission, give it a brief description, set the mission starting date and time, the current and forecast weather and which sides resistance forces are friendly to.
Clicking on the Intel box will bring up the Intel menu.

* [![Operation Flashpoint](/wikidata/images/thumb/0/0b/OFP_editor_intel.jpg/160px-OFP_editor_intel.jpg)](File_OFP_editor_intel.jpg "Operation Flashpoint")

  [Operation Flashpoint](Category_Operation_Flashpoint "Category:Operation Flashpoint")
* [![ArmA: Armed Assault](/wikidata/images/thumb/c/cc/ArmA_editor_intel.jpg/145px-ArmA_editor_intel.jpg)](File_ArmA_editor_intel.jpg "ArmA: Armed Assault")

  [ArmA: Armed Assault](Category_ArmA__Armed_Assault "Category:ArmA: Armed Assault")
* [![Arma 2](/wikidata/images/thumb/3/35/Arma2_editor_intel.jpg/201px-Arma2_editor_intel.jpg)](File_Arma2_editor_intel.jpg "Arma 2")

  [Arma 2](Category_Arma_2 "Category:Arma 2")
* [![Take On Helicopters](/wikidata/images/thumb/9/9d/tkoh_editor_intel.jpg/288px-tkoh_editor_intel.jpg)](File_tkoh_editor_intel.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/5/5a/arma_3_editor_intel.jpg/269px-arma_3_editor_intel.jpg)](File_arma_3_editor_intel.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

### Easy / Advanced

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](Category_Introduced_with_Operation_Flashpoint_version_1.00 "Category:Introduced with Operation Flashpoint version 1.00") [1.00](Category_Introduced_with_Operation_Flashpoint_version_1.00 "Category:Introduced with Operation Flashpoint version 1.00")

The mission editor has two modes, easy and advanced. The easy mode simply hides aspects of the mission editor and takes away a lot of the control you have as a skilled designer, but could distract you when new to the editing.

* [![Easy](/wikidata/images/thumb/b/bb/OFP_editor_easy.jpg/240px-OFP_editor_easy.jpg)](File_OFP_editor_easy.jpg "Easy")

  Easy
* [![Advanced](/wikidata/images/thumb/0/04/OFP_editor_advanced.jpg/240px-OFP_editor_advanced.jpg)](File_OFP_editor_advanced.jpg "Advanced")

  Advanced

### [icon editor exit.png](File_icon_editor_exit.png) Exit

Will exit the mission editor and return to the main menu. Any unsaved work will be lost. A confirmation menu is shown.

## Advanced Operations

### [icon editor functions.png](File_icon_editor_functions.png) Functions

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00") [1.00](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00")

*Main article: [Functions](Functions "Functions")*

Functions Viewer show list of scripting functions, both official and community made.

* [![Take On Helicopters](/wikidata/images/thumb/3/3f/tkoh_editor_functions.jpg/288px-tkoh_editor_functions.jpg)](File_tkoh_editor_functions.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/1/1b/A3_functionwViewer.png/320px-A3_functionwViewer.png)](File_A3_functionwViewer.png "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

### [icon editor config.png](File_icon_editor_config.png) Config Viewer

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00") [1.00](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00")

Config Viewer allows to explore games' config files, including list of vehicles, weapons, displays etc.

* [![Take On Helicopters](/wikidata/images/thumb/a/a7/tkoh_editor_config.jpg/288px-tkoh_editor_config.jpg)](File_tkoh_editor_config.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/0/0c/arma_3_editor_config.jpg/269px-arma_3_editor_config.jpg)](File_arma_3_editor_config.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

### [icon editor debug.png](File_icon_editor_debug.png) Debug Console

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00") [1.00](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00")

*Main article: [Arma 3: Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console")*

Debug Console allows designer to watch desired values and execute custom codes.

* [![Take On Helicopters](/wikidata/images/thumb/b/b8/tkoh_editor_debug.jpg/288px-tkoh_editor_debug.jpg)](File_tkoh_editor_debug.jpg "Take On Helicopters")

  [Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters")
* [![Arma 3](/wikidata/images/thumb/0/0c/arma_3_editor_config.jpg/269px-arma_3_editor_config.jpg)](File_arma_3_editor_config.jpg "Arma 3")

  [Arma 3](Category_Arma_3 "Category:Arma 3")

## External Editing

*Main article: [Mission Editor: External](Mission_Editor__External "Mission Editor: External")*

Mission editor provides majority of tools required for designing a mission, but finishing touches are usually made outside of it. Briefings, custom scripts, multiplayer settings or final packing are only handled by separate files programs.

* [![Mission Folder](/wikidata/images/thumb/2/24/editor_folder.jpg/324px-editor_folder.jpg)](File_editor_folder.jpg "Mission Folder")

  Mission Folder
* [![Mission.sqm](/wikidata/images/thumb/0/04/editor_folder_mission.jpg/324px-editor_folder_mission.jpg)](File_editor_folder_mission.jpg "Mission.sqm")

  [Mission.sqm](Mission.sqm "Mission.sqm")
* [![Description.ext](/wikidata/images/thumb/3/3d/editor_folder_description.jpg/324px-editor_folder_description.jpg)](File_editor_folder_description.jpg "Description.ext")

  [Description.ext](Description.ext "Description.ext")
* [![SQF](/wikidata/images/thumb/a/a9/editor_folder_init.jpg/324px-editor_folder_init.jpg)](File_editor_folder_init.jpg "SQF")

  [SQF](SQF_Syntax "SQF Syntax")
* [![FSM](/wikidata/images/thumb/5/52/editor_folder_fsm.jpg/324px-editor_folder_fsm.jpg)](File_editor_folder_fsm.jpg "FSM")

  [FSM](FSM "FSM")
* [![Overview.html](/wikidata/images/thumb/c/c4/editor_folder_overview.jpg/324px-editor_folder_overview.jpg)](File_editor_folder_overview.jpg "Overview.html")

  [Overview.html](Overview "Overview.html")

## Mission Export

*Main article: [Mission Export](Mission_Export "Mission Export")*

When the mission is finished, you can export it to [PBO](PBO "PBO") format and release it, so anybody can play it.

## Official Video Tutorials

|  |  |
| --- | --- |
| [A2 OA Logo.png](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") YouTube - Arma 2 Mission Editor Tutorial 1/2 | [A2 OA Logo.png](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") YouTube - Arma 2 Mission Editor Tutorial 2/2 |

Retrieved from "<https://community.bistudio.com/wiki?title=2D_Editor&oldid=342186>"

[Category](Special_Categories "Special:Categories"):

* [2D Editor](Category_2D_Editor "Category:2D Editor")