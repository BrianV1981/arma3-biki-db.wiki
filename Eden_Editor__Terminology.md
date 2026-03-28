From Bohemia Interactive Community

Category: [Eden Editor: Getting Started](offline_stub "Category:Eden Editor: Getting Started")

A list of commonly used terms related to the [Eden Editor](offline_stub "Category:Eden Editor") documentation.

| Term | Description | See Also |
| --- | --- | --- |
| AI | Artificial Intelligence - [Object](#Object) controlled by the computer. Similar to [character](#Character), but not limited to humans (e.g., can include animals). | [Object](Eden_Editor__Object "Eden Editor: Object") |
| Area Marker | Special kind of [marker](#Marker), which is not represented by an icon, but the elliptic or rectangular area. | [Marker](Eden_Editor__Marker "Eden Editor: Marker") |
| Area Scaling | Action of [changing size](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") of an entity area. | Eden Editor: Area Scaling |
| Asset | Content available for [placing](#Placing). Once placed, it becomes an [entity](#Entity). |  |
| Asset Sub-type | Minor categorization of the [asset browser](#Asset_Browser). Available sub-types are based on currently selected [asset type](#Asset_Type) (e.g., for [objects](#Object), sub-types are sides like BLUFOR, OFPOR, etc.) |  |
| Asset Type | Major categorization of the [asset browser](#Asset_Browser). Formerly known as *editing mode* in the 2D editor. Modes are [objects](#Object), [compositions](#Composition), [triggers](#Trigger), [waypoints](#Waypoint), [systems](#System) and [markers](#Marker). |  |
| Asset Browser | A list of all assets available for [placing](#Placing). Categorized by [asset type](#Asset_Type) and [asset sub-type](#Asset_Sub-type). |  |
| Attribute | Individual setting of an entity (e.g., [object](#Object) attributes are position, name, fuel, etc.) | [Attributes](Eden_Editor__Entity_Attributes "Eden Editor: Entity Attributes") |
| Briefing | Text-based introduction to the [scenario](#Scenario). It is shown before Scenario phase starts, but only after [intro](#Intro) ends. Can be disabled completely. | [Scenario Phases](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases") |
| Character | A person, e.g., soldier, civilian, etc. It's a type of [object](#Object). | [Object](Eden_Editor__Object "Eden Editor: Object") |
| Composition | Collection of [objects](#Object). When the objects are [characters](#Character), the composition is also known as [group](#Group). | [Composition](Eden_Editor__Composition "Eden Editor: Composition") |
| Connecting | Action of [connecting](Eden_Editor__Connecting "Eden Editor: Connecting") one or more entities to another entity, using specific connection type. | [Connecting](Eden_Editor__Connecting "Eden Editor: Connecting") |
| Context Menu | Menu opened by clicking **Right Mouse Button** on an [entity](#Entity). Will show only options related to selected entities. | [Context Menu](Eden_Editor__Entity_Context_Menu "Eden Editor: Entity Context Menu") |
| Entity | An editable element. Can be [object](#Object), [group](#Group), [trigger](#Trigger), [waypoint](#Waypoint), [system](#System) or [marker](#Marker). All entities are represented by an icon in the [view](#View) and by an entry in the entity list. Before [placing](#Placing), an entity is an [asset](#Asset) available in the [asset browser](#Asset_Browser). |  |
| Entity List | A list of all [entities](#entities) currently in the [scenario](#Scenario). | Entity List |
| Group | [Group](Eden_Editor__Group "Eden Editor: Group") [entity](#Entity) type. A group consists of [characters](#Character) and has one leader, who's able to issue orders to others. | [Group](Eden_Editor__Group "Eden Editor: Group") |
| Grouping | Action of [connecting](#Connecting) one AI [character](#Character) to another Character or a [group](#Group). | [Connecting](Eden_Editor__Connecting "Eden Editor: Connecting") |
| Intro | Opening [phase](#Phase) of the [scenario](#Scenario), performed before the scenario itself (including [briefing](#Briefing)) starts. It's available only in singleplayer and player cannot control it. | [Scenario Phases](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases") |
| Logic | Dummy [system](#System) which doesn't have any existing functionality on its own, but can be used together with other systems. | [System](Eden_Editor__System "Eden Editor: System") |
| Map | 2D [view](#View) where environment and [entities](#Entity) are visible. 3D part of the view is the [scene](#Scene). |  |
| Marker | [Eden Editor: Marker](Eden_Editor__Marker "Eden Editor: Marker") [entity](#Entity) type. Marker is symbol or an [area](#Marker_Area) drawn only in the [map](#Map). | [Marker](Eden_Editor__Marker "Eden Editor: Marker") |
| Menu Bar | Menus structure which lists almost all available actions and tools with their keyboard shortcuts. | [Menu Bar](Eden_Editor__Menu_Bar "Eden Editor: Menu Bar") |
| Mission | See [Scenario](#Scenario). Mission is an older name that was used until [Arma 2](offline_stub "Category:Arma 2"), but may still appear in some cases. |  |
| Module | Advanced [system](#System) which executes pre-defined functionality (e.g., sector module, save game module, etc.) It can be often configured using custom [attributes](#Attribute). | [System](Eden_Editor__System "Eden Editor: System") |
| Object | [Object](Eden_Editor__Object "Eden Editor: Object") [entity](#Entity) type. It's basic entity type, usually with a model, textures and some sort of simulation (e.g., car, house, etc.) It's further divided to [characters](#Character), [vehicles](#Vehicle) and [props](#Prop). | [Object](Eden_Editor__Object "Eden Editor: Object") |
| Outro | Closing [phase](#Phase) of the [scenario](#Scenario), performed after the scenario ends. It has Win and Lose versions, only one of them is selected based on outcome of the scenario. It's available only in singleplayer and player cannot control it. | [Scenario Phases](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases") |
| Phase | [Scenario](#Scenario) section, launched sequentially in order [Intro](#Intro) > Scenario > [Outro](#Outro) (either Win or Lose version). | [Scenario Phases](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases") |
| Placing | Action of [adding](Eden_Editor__Entity_Placing "Eden Editor: Entity Placing") one or more entities to the [scenario](#Scenario) from the [asset browser](#Asset_Browser) |  |
| Player | [Character](#Character) controlled by the user once the [scenario](#Scenario) starts. | [Object](Eden_Editor__Object "Eden Editor: Object") |
| Preview | Playing a [scenario](#Scenario) from the editor to see how it performs. |  |
| Prop | Static decoration, e.g., house, chair, etc. It's a type of [object](#Object). | [Object](Eden_Editor__Object "Eden Editor: Object") |
| Rotating | Action of changing entity angle around X, Y or Z axis. | [Transforming](Eden_Editor__Entity_Transforming "Eden Editor: Entity Transforming") |
| Scenario | Most commonly the name of the whole project, where all [entities](#Entity) or scenario [attributes](#Attribute) are saved. The final scenario can be exported to PBO and shared, or published to Steam Workshop. Alternatively, Scenario can refer to a [phase](#Phase) where all interactive gameplay happens. | [Scenario Phases](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases") |
| Scene | 3D [view](#View) where environment and [entities](#Entity) are visible. 2D part of the view is the [map](#Map). |  |
| Status Bar | Non-interactive bar providing user with various debugging information. | [Status Bar](Eden_Editor__Status_Bar "Eden Editor: Status Bar") |
| Synchronizing | See [Syncing](#Syncing). | [Connecting](Eden_Editor__Connecting "Eden Editor: Connecting") |
| Syncing | Action of [connecting](#Connecting) one or more [entities](#Entity) to another entity using general connection type. | [Connecting](Eden_Editor__Connecting "Eden Editor: Connecting") |
| System | [System](Eden_Editor__System "Eden Editor: System") [entity](#Entity) type. System is a virtual object with specific purpose, and can be a [logic](#Logic) or a [module](#Module). | [System](Eden_Editor__System "Eden Editor: System") |
| Toolbar | A bar with icons for quick access to the most commonly used actions and tools. They can also be found in the [menu bar](#Menu_Bar). | [Toolbar](Eden_Editor__Toolbar "Eden Editor: Toolbar") |
| Transformation Widget | Interactive helper model for precise [transformation](#Transforming), [rotation](#Rotation) and area scaling. | [Transformation Widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") |
| Transforming | Action of direct manipulation of entities in the [view](#View), can be [translating](#Translating), [rotating](#Rotating), area scaling or [connecting](#Connecting) |  |
| Translating | Action of changing X, Y or Z coordinates of an entity. | [Transforming](Eden_Editor__Entity_Transforming "Eden Editor: Entity Transforming") |
| Trigger | [Trigger](Eden_Editor__Trigger "Eden Editor: Trigger") [entity](#Entity) type. A trigger is an event called once a specific set of conditions is met. It can have a volume and check for presence of [objects](#Object) in it. | [Trigger](Eden_Editor__Trigger "Eden Editor: Trigger") |
| Unit | An older name for characters and vehicles, i.e., objects player or AI can control. Should not be used anymore to avoid confusion with [Multiplayer Units](http://units.arma3.com/). |  |
| Vehicle | A vehicle, e.g., car, helicopter, etc. It's a type of [object](#Object). | [Object](Eden_Editor__Object "Eden Editor: Object") |
| View | Representation of scenario environment, can be 3D [scene](#Scene) or 2D [map](#Map) |  |
| Waypoint | [Waypoint](Eden_Editor__Waypoint "Eden Editor: Waypoint") [entity](#Entity) type. Waypoint belongs to a [group](#Group), and tells it to perform some operation. When the group has multiple waypoints, it will go through them in a pre-defined order. | [Waypoint](Eden_Editor__Waypoint "Eden Editor: Waypoint") |
| Widget | See [Transformation Widget](#Transformation_Widget). | [Transformation Widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") |
| Workspace | Working environment, contains the [view](#View) and all main user interface elements - [menu bar](#Menu_Bar), [toolbar](#Toolbar), entity list, [asset browser](#Asset_Browser) and [status bar](#Status_Bar). |

Retrieved from "<https://community.bistudio.com/wiki?title=Eden_Editor:_Terminology&oldid=353519>"

[Category](offline_stub "Special:Categories"):

* [Eden Editor: Getting Started](offline_stub "Category:Eden Editor: Getting Started")