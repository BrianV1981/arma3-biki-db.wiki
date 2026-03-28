From Bohemia Interactive Community

Category: [Eden Editor: Getting Started](offline_stub "Category:Eden Editor: Getting Started")

Eden Editor is scenario editor introduced in [Arma 3](offline_stub "Category:Arma 3"). It replaces previous [2D Editor](2D_Editor "2D Editor"), sharing many of its features, but also adding a wide range of new ones.

## Starting Eden Editor

Eden Editor can be used for designing both singleplayer and multiplayer scenarios. A singleplayer scenario can be tested directly on your computer, but previewing a multiplayer one requires server running in the background. While it is possible to host a server and start multiplayer preview of any scenario straight from the editor, you can also create a server before launching the editor.

|  |  |
| --- | --- |
| Singleplayer  1. Press **EDITOR** [3den mainmenu1.jpg](offline_stub) 2. Select a terrain and press **3D EDITOR** [3den mainmenu2.jpg](offline_stub) | Multiplayer  1. Press **PLAY** and then **MULTIPLAYER** to open server list [3den mainmenu mp1.jpg](offline_stub) 2. Press **NEW** to host a server [3den mainmenu mp2.jpg](offline_stub) 3. Set server parameters (or leave defaults) and confirm by **OK** [3den mainmenu mp3.jpg](offline_stub) 4. The server is now created and you can see a list of scenarios for each terrain. To start a new scenario, pick **<<New - 3D Editor>>** option from the list and press **PLAY** or simply double-click on it. [3den mainmenu mp4.jpg](offline_stub) |

## Navigating the Scene

[![3den workspace3D.jpg](/wikidata/images/thumb/5/59/3den_workspace3D.jpg/480px-3den_workspace3D.jpg)](offline_stub)

When the editor is opened, you'll be first greeted by a 3D **Scene**. The camera starts at randomized position, so you may sometimes discover completely unexpected locations.

The scene is useful for various scenario editing operations:

* Building [object](Eden_Editor__Objects "Eden Editor: Objects") compositions
* Setting [weather and time of day](Eden_Editor__Scenario_Atttributes "Eden Editor: Scenario Atttributes")
* Tactical planning

The camera controls are based on character or vehicle controls in the game:

| Control | Action |
| --- | --- |
| Right Mouse Button + Mouse | Look around with the camera |
| Middle Mouse Button up / down | Move the camera towards / away from the screen center |
| `W``S``A``D` | Move the camera forward/backward/left/right |
| `Q``Z` | Move the camera up/down |
| `NUM 8``NUM 2``NUM 4``NUM 6` | Look up/down/left/right |

## Navigating the Map

[![3den workspace2D.jpg](/wikidata/images/thumb/5/54/3den_workspace2D.jpg/480px-3den_workspace2D.jpg)](offline_stub)

You can also toggle a 2D topographic **Map**. Its appearance is the same as the map available when playing, including markers and entity icons.

The map is especially useful for following scenario editing operations:

* Setting scenario logic, e.g., [triggers](Eden_Editor__Triggers "Eden Editor: Triggers"), [waypoints](Eden_Editor__Waypoints "Eden Editor: Waypoints") or [systems](Eden_Editor__Systems "Eden Editor: Systems"), where clear overview is more important than precise positioning
* Placing [markers](Eden_Editor__Markers "Eden Editor: Markers")
* Strategic planning

The controls are shared with map controls everywhere else in the game:

| Control | Action |
| --- | --- |
| Right Mouse Button + Mouse | Move the map around |
| Middle Mouse Button up / down | Zoom the map in / out |
| `W``S``A``D`  `NUM 8``NUM 2``NUM 4``NUM 6` | Move the camera forward/backward/left/right |

## Creating a New Scenario

[![3den newscenario.jpg](/wikidata/images/thumb/8/82/3den_newscenario.jpg/480px-3den_newscenario.jpg)](offline_stub)

**Scenario** is a name for the project you'll be working on. It's set on a specific terrain, contains entities you'll place, has [settings like weather or description](Eden_Editor__Scenario_Atttributes "Eden Editor: Scenario Atttributes"), and is saved to a [scenario folder](Eden_Editor__Scenario_Folder "Eden Editor: Scenario Folder") where you can add external files.

After opening the editor, you already start in a clean scenario. If you want to anytime start another one manually, select **Scenario > New** from the [menu bar](Eden_Editor__Menu_Bar "Eden Editor: Menu Bar") or click on **New** icon on the [toolbar](Eden_Editor__Toolbar "Eden Editor: Toolbar").
Select a terrain here and confirm by clicking on the **NEW SCENARIO** button.

If you have unsaved changes in the current scenario, you will be prompted to either save or abandon them first.

## Placing New Entities

[![3den placing.jpg](/wikidata/images/thumb/a/a6/3den_placing.jpg/480px-3den_placing.jpg)](offline_stub)

Scenario consists of entities - characters, vehicles, props, waypoints, markers, etc. Before an entity is placed, it is available as an asset in the **[Asset Browser](Eden_Editor__Asset_Browser "Eden Editor: Asset Browser")**.

Steps for placing an entity:

1. Select **Asset Type**, for example an Object.
2. Select **Asset Sub-type**, which further categorizes the type. For objects, these sub-types are sides to which the object can belong to (e.g., BLUFOR, OPFOR, Civilians, etc.)
3. Pick an object from the list (e.g., "Rifleman") by clicking on it with left mouse button.
4. Click left mouse button in the scene or on the map to place it.

First placed character will automatically become a player, but you can change this status later in [Attributes](Eden_Editor__Entity_Attributes "Eden Editor: Entity Attributes").

## Editing Entities

Once an entity is placed, it cane bed edited using various operations

| Control | Action |
| --- | --- |
| Left Mouse Button + Mouse | **Move** entity |
| `Alt` + Left Mouse Button + Mouse | Change **altitude** |
| `⇧ Shift` + Left Mouse Button + Mouse | **Rotate** entity |
| `Ctrl` + Left Mouse Button + Mouse | **[Group](Eden_Editor__Connecting "Eden Editor: Connecting")** entity to another entity. Available only for characters and manned vehicles. |
| `⇧ Shift` + Right Mouse Button | **Place a waypoint**. Available only when a character or a group is selected. |
| 2× Left Mouse Button | Open **[Attributes](Eden_Editor__Entity_Attributes "Eden Editor: Entity Attributes")** |

## Previewing Scenario

[![3den play.jpg](/wikidata/images/thumb/d/d8/3den_play.jpg/480px-3den_play.jpg)](offline_stub)

To preview the scenario as players will experience it, press PLAY button in the bottom right corner. You will start from the beginning, taking role of the unit marked as player (red circle around its icon).

You can play as long as you wish, but when you return back to the Workspace, the state of the scenario will return back to the initial state.

## End Result

Now when you started your own scenario, it is time to finish it. Visit the main **[Eden Editor](offline_stub "Category:Eden Editor")** portal, where you can find links to many specialized tutorials.

Retrieved from "<https://community.bistudio.com/wiki?title=Eden_Editor:_Introduction&oldid=342221>"

[Category](offline_stub "Special:Categories"):

* [Eden Editor: Getting Started](offline_stub "Category:Eden Editor: Getting Started")