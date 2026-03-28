From Bohemia Interactive Community

(Redirected from [Ylands Game logic - Path](index "Ylands Game logic - Path"))  

Categories: [Game Logic](offline_stub "Category:Game Logic")[Ylands 0.14](offline_stub "Category:Ylands 0.14")

# Description

[![Icon](/wikidata/images/d/d7/Ylands_Path_Icon.png)](offline_stub "Icon")

This game logic can be used to measure a distance (used with [Get Length Path](Ylands_Tile_-_Get_length_path "Ylands:Tile - Get length path") tile), define a string to align entities (used with the [Path Global Position](Ylands_Tile_-_Path_global_rotation-position "Ylands:Tile - Path global rotation-position") tile), obtaining the angles of a twisting rope (used with the [Path Global Rotation](Ylands_Tile_-_Path_global_rotation-position "Ylands:Tile - Path global rotation-position") tile), a route for an animated object (used with a [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position")), rotation directions (used with a [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation")), or an area to manipulate the terrain (used with [Terrain Volume](Ylands_Terrain_Volume "Ylands:Terrain Volume")).

# Properties

[![Properties](/wikidata/images/thumb/6/6c/Ylands_Path_Properties.png/400px-Ylands_Path_Properties.png)](offline_stub "Properties")

### Position and Rotation

* The position and rotation refer to the game logic icon, rather than a specific point on the Path.
* The Path Points also each have position and rotation.

### Animated

* This allows the path itself to move with a [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position") and/or [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation").
* This also allows changes to be made to the Path [position / rotation / scale](Ylands_Tile_-_Game_logic_position-rotation-scale "Ylands:Tile - Game logic position-rotation-scale") using script tiles.

### Scale

* Scale can be used to enlarge the whole path at once. Alternatively, the individual Path Points can be altered to change the overall shape of the path.
* The Path Points also each have a scale value.

### Reversed

The creator can select this to set the other end of the path as the starting point (marked with a green dot).
This is also available within Path Editing Mode.

### Closed

The creator can select this to connect both ends of the path, forming a loop rather than a line.
This is also available within Path Editing Mode.

# Path Editing Mode

### Path Point Properties

* Position
  + The creator can type in the path point coordinates instead of dragging the path points.
* Rotation
  + Changing the Y rotation will change the alignment of the tangent points, changing the direction of the path.
  + Changing the X or Z rotation will change the height of the path near the path point.
* Scale
  + With the aligned, mirrored, or free tangent mode, Scale changes the length of the tangent lines, causing a huge difference in the angles of the path.
* Tangent mode
  + See Path Tools below.
* Twist angle
  + This rotates the path point at an angle perpendicular to the path, causing twists. When the angle is obtained using [Path Global Rotation](Ylands_Tile_-_Path_global_rotation-position "Ylands:Tile - Path global rotation-position"), the Z rotation is affected.

### Path Tools

* Straighten the path between selected points
  + Hold Ctrl while left-clicking to select multiple path points. All path points can be selected at once by holding Ctrl while double-clicking one of the path points.
* Set automatic tangent mode
  + This makes the path rounded near the path point, in a simple curve.
* Set aligned tangent mode
  + This moves the tangent in or tangent out to be straight across from each other. This makes the path gently curved, rather than a sharp angle, which is only possible with the free tangent mode.
* Set mirrored tangent mode
  + This sets the out tangent to match the in tangent, making the transition through the path point symmetric.
* Set free tangent mode
  + Allows any angle for the path next to the path points. The angle can be modified by dragging the in tangent and out tangent (pink dots) or typing in new coordinates in the path point properties.
* Reverse path
* Close path
* Place new points onto the path
  + New points can be placed between the existing points. Once placed, the points can be altered to change the path.
  + Right-click to cancel.
* Add a new point after the last (selected) point
  + If no point is selected, it will add a point to the end of the path.
  + Right-click to cancel.

# Related instructions

* [Get Length Path](Ylands_Tile_-_Get_length_path "Ylands:Tile - Get length path")
* [Path Global Position](Ylands_Tile_-_Path_global_rotation-position "Ylands:Tile - Path global rotation-position")
* [Path Global Rotation](Ylands_Tile_-_Path_global_rotation-position "Ylands:Tile - Path global rotation-position")

# Example

[Houp](https://ylands.com/community/profile/24-houp/) posted this on the [Ylands Forum](https://ylands.com/community/topic/28117-ropes-vs-bezier-curve/?do=findComment&comment=93346) for making ropes using a Path:

[![Ylands Path Example 3.jpg](/wikidata/images/thumb/5/5c/Ylands_Path_Example_3.jpg/700px-Ylands_Path_Example_3.jpg)](offline_stub)

[![Ylands Path Example 1.jpg](/wikidata/images/thumb/e/ef/Ylands_Path_Example_1.jpg/400px-Ylands_Path_Example_1.jpg)](offline_stub)

[![Ylands Path Example 2.jpg](/wikidata/images/thumb/0/05/Ylands_Path_Example_2.jpg/400px-Ylands_Path_Example_2.jpg)](offline_stub)

# Notes

* A path can be used to make an object move in a "forwards" direction by setting both the [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position") and [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation") to the same path, with all settings the same.
* Path Points can be deleted within Path Editing Mode by selecting the Path Point and then pressing the delete key.

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), Path, [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Game_logic_-_Path&oldid=350100>"

[Categories](offline_stub "Special:Categories"):

* [Game Logic](offline_stub "Category:Game Logic")
* [Ylands 0.14](offline_stub "Category:Ylands 0.14")