From Bohemia Interactive Community

Categories: [Carrier Command: Gaea Mission: Official Tools](offline_stub "Category:Carrier Command: Gaea Mission: Official Tools")[Take On Mars](offline_stub "Category:Take On Mars")

This editor is used to create playable content of any game based on EnForce engine.
Game Editor is a universal name and it is because it really is a universal Editor.
You can make corridor levels and also huge open areas. The basic building stone is Entity.
Entity is everything - world, terrain, tree, stone, character, particle or cutscene.

We can separete the User Interface in Game Editor into two main groups:

* Content Window - Area where you can see whole inserted content in the opened world (Render View).
* Tool windows - which can be undocked, moved to another monitor, showed or hided ( in panes menu ).

| Shortcut | Description |
| --- | --- |
| `Ctrl` + `O` | Open dialog with list of *.ent files for loaded |
| `Ctrl` + `S` | Saves the opened map |
| `Ctrl` + `Z` | Undo |
| `Ctrl` + `Y` | Redo |
| `Ctrl` + `G` | Run map in game mode |
| `E` | Show/hide debug layer (material tool has to be selected) |
| `N` | Recalculate normal map on the terrain |
| `B` | Recalculate supertexture map on the terrain |
| `T` | Insert Entity selected in Template Manager |

## How To Links

* [Creating Of New Terrain](Game_Editor__Workbench__Creating_New_Terrain "Game Editor (Workbench) Creating New Terrain")
* [Terrain In Engine](Game_Editor__Workbench__Terrain_In_Engine "Game Editor (Workbench) Terrain In Engine")

## Game Editor Layout

Panels which you can undock are: Entities, Entities Properties, Current Tool  
All panels be can (re)opened/closed via toolbar - Panes
[![GameEditor Layout.jpg](/wikidata/images/thumb/0/0f/GameEditor_Layout.jpg/1280px-GameEditor_Layout.jpg)](offline_stub)

## Content Window

Content Window is a render view of world you're editing. A lot of editing is made in this window - entity editing, material painting. There are two control modes:

* Static
* Free fly

You can switch between them with `Space`.

In Static mode you can just look around using mouse. In free fly you can go with camera where you want using WASD + mouse.
Mouse wheel will increase/decrease speed. Be careful you can fly very fast and you can go out of the world bounds.

## Content Window Options

### View Type

There can be switched type of view. The first three are good for editing interiors (when you need to see )

* Front
* Top
* Right

* Perspective

### Camera

You can have more cameras in one world. This will switch between them.

### Render Options

[![ContentWindow options.jpg](/wikidata/images/9/9d/ContentWindow_options.jpg)](offline_stub)

There you can switch on/off (show/hide) a lot of things which are rendered in the game. The most used ones are:

* Ocean
* Postprocess effects
* Layer debug
* Fog

### Compass

Show/hide compass on the right bottom.

### Send View

Here you can send the current view to another Workbench editor.
So you can see in another editor how the edited thing will look on the place where you want to put it in the world.
For now it is material and particle editor.

### Grid

You can change here the snapping grid of entities. Very useful when editing set of blocks models.

### Content Window Split

Can be found on the right side. Content Window can be split into more views. How it will be shown can be set in
[WB Options (F3)](Game_Editor__Workbench__Options "Game Editor (Workbench) Options")

## Console Log

In this window you can see error messages or messages from scripting ( using Print() function ).
It is stored in console.log file, which can be found in your: user profile -> Documents -> CarrierCommand

## Current Tool

Things in this panel is changing depending on the current selected tool. Examples:

* [Entity Editing](Game_Editor__Workbench__Entity_Editing "Game Editor (Workbench) Entity Editing")
* [Material Editing](Game_Editor__Workbench__Material_Editing "Game Editor (Workbench) Material Editing")

## Textures Indicator

When loading world you have to wait, before you can start editing textures, till they all be loaded, this indicator is red when you can not edit textures, green when all needed files are loaded and you can begin the editing.

## Tools

Each tool has his own settings, which can be found in Current Tool window.

[Entity Editing](Game_Editor__Workbench__Entity_Editing "Game Editor (Workbench) Entity Editing")

[![Tool Entity.jpg](/wikidata/images/f/f7/Tool_Entity.jpg)](offline_stub) Entity Manipulation Tool

[Terrain Editing](Game_Editor__Workbench__Terrain_Editing "Game Editor (Workbench) Terrain Editing")

[![Tool Pattern.jpg](/wikidata/images/9/92/Tool_Pattern.jpg)](offline_stub) [Pattern Brush](Game_Editor__Workbench__Pattern_Brush "Game Editor (Workbench) Pattern Brush")

[![Tool Terrain.jpg](/wikidata/images/5/57/Tool_Terrain.jpg)](offline_stub) [HeightMap Editing](Game_Editor__Workbench__HeightMap_Editing "Game Editor (Workbench) HeightMap Editing")

[![Tool Blocks.jpg](/wikidata/images/3/3a/Tool_Blocks.jpg)](offline_stub) [Blocks Editing](Game_Editor__Workbench__Blocks_Editing "Game Editor (Workbench) Blocks Editing")

[![Tool Material.jpg](/wikidata/images/0/01/Tool_Material.jpg)](offline_stub) [Material Editing](Game_Editor__Workbench__Material_Editing "Game Editor (Workbench) Material Editing")

[![Tool Other.jpg](/wikidata/images/8/87/Tool_Other.jpg)](offline_stub) [Other Terrain Tools](Game_Editor__Workbench__Other_Terrain_Tools "Game Editor (Workbench) Other Terrain Tools")

[![Tool Roads.jpg](/wikidata/images/d/d1/Tool_Roads.jpg)](offline_stub) [Roads Editing](Game_Editor__Workbench__Roads_Editing "Game Editor (Workbench) Roads Editing")

[Other Tools](offline_stub "Game Editor (Workbench) Other Tools (page does not exist)")

[![Tool Sky.jpg](/wikidata/images/0/0d/Tool_Sky.jpg)](offline_stub) Sky Preset Editor

[![Tool Camera.jpg](/wikidata/images/1/11/Tool_Camera.jpg)](offline_stub) Camera Animation

[![Tool Tape.jpg](/wikidata/images/c/cb/Tool_Tape.jpg)](offline_stub) Tape tool

Retrieved from "<https://community.bistudio.com/wiki?title=Game_Editor_(Workbench)&oldid=377853>"

[Categories](offline_stub "Special:Categories"):

* [Carrier Command: Gaea Mission: Official Tools](offline_stub "Category:Carrier Command: Gaea Mission: Official Tools")
* [Take On Mars](offline_stub "Category:Take On Mars")