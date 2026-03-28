From Bohemia Interactive Community

(Redirected from [Ylands Game logic - Custom Camera](index "Ylands Game logic - Custom Camera"))  

Categories: [Game Logic](offline_stub "Category:Game Logic")[Ylands 0.15](offline_stub "Category:Ylands 0.15")

# Overview

Custom camera allows to create custom views of the scene, cutscenes or character views.

# Properties

* **Is audio listener** - if checked, sounds in the scene will be heard from the position of the camera.
* **Are lights relative to the camera** - if checked, maximum distance of visibility of light sources in the scene will be determined based on the position of the camera instead of the player.
* **Fading style** - select a desired transition to be used when switching to this camera.
  + Fading time - length of the animation of the transition in real time seconds.

### Camera types

* **3rd person** - allows to set view distance from player.

* [![3rd person camera](/wikidata/images/thumb/5/59/Ylands-Editor-CCam-tps.jpg/120px-Ylands-Editor-CCam-tps.jpg)](offline_stub "3rd person camera")

  3rd person camera

* **Custom** - allows to customize camera on all parameters: position, offset, aim, player controls etc. More details below.
* **FPS** - first person.

* [![FPS camera](/wikidata/images/thumb/8/87/Ylands-Editor-CCam-fps.jpg/120px-Ylands-Editor-CCam-fps.jpg)](offline_stub "FPS camera")

  FPS camera

* **Side scroller** - side camera. Limits the player movement to X/Y axis (horizontal movement and jumping/falling).

* [![Side scroller camera](/wikidata/images/thumb/6/6b/Ylands-Editor-CCam-sidescroller.jpg/120px-Ylands-Editor-CCam-sidescroller.jpg)](offline_stub "Side scroller camera")

  Side scroller camera

* **Static** - camera fixed to a specific position.
* **Top down** - the view from the top, set up any height and angle.

* [![Top down camera](/wikidata/images/thumb/b/b5/Ylands-Editor-CCam-topdown.jpg/120px-Ylands-Editor-CCam-topdown.jpg)](offline_stub "Top down camera")

  Top down camera

### Camera type - Custom

Custom camera type allows a broader set of options. Some of the settings do not work in conjunction. As a starting point, you can switch to Custom type from one of the templates to copy its settings.

* **Force camera FOV** - allows to set the field of view of the camera. The higher the value, the wider the angle of view.
* **Target** - sets an object to be used as a baseline for **Position** and **Aim** settings.
* **Position**
  + On spring from target - camera will follow the target on a smoothly animated "rope". It's length is defined by the **Distance** slider.
  + Same as target - camera will share position values with it's target. Offset in global space. Relative offset will change the local space to that of the target.
* **Aim** - sets the direction of the view of the camera.
  + Aim as - camera will share the rotation of the selected object. Rotation offset in Euler angles.
  + Aim as target - camera will share the rotation of the target.
  + Look at - camera will face the selected object. Offset in global space. Relative offset will change the local space to that of the target.
* **Player controls** - these settings modify how the player controls behave while the camera is active.
  + Absolute (reference axis) - player will only move on the **Reference axis**.
    - Plane and angle - use either XZ plane or XY plane for player movement. Offset rotation of the plane using Angle slider.
    - Reference object - use a local plane of the selected object for player movement.
  + Camera relative - move on the local plane of the Custom camera.
  + Player relative - move on the local plane of the player character.
  + Allow heading flip with pitch - changes direction of the character in side-scroller type camera if the pitch of the character reaches a threshold.
  + Vertical - select a way of aiming on the vertical axis.
  + Horizontal - select a way of aiming on the horizontal axis.
  + 4 directional movement - limits the movement of the player character to up, back, left and right only.

At any point, it is possible to preview the camera settings with the button on the bottom of the properties window.

# Examples

For in-game examples of the custom camera use, check the templates in **Editor - Create new - Templates**.

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), Custom Camera, [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Game_logic_-_Custom_Camera&oldid=350118>"

[Categories](offline_stub "Special:Categories"):

* [Game Logic](offline_stub "Category:Game Logic")
* [Ylands 0.15](offline_stub "Category:Ylands 0.15")