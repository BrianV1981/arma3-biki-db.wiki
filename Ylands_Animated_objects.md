From Bohemia Interactive Community

(Redirected from [Ylands Animated objects](index "Ylands Animated objects"))  

Category: [Editor: How To](offline_stub "Category:Editor: How To")

# Overview

Animated objects are objects which can be made to move using visual scripting. Object can be animated when "animated" option is enabled in their properties panel. Eligible objects are - entities, selected game logic and groups. Animation can be then applied onto selected object either by assigning appropriate "animator" game logic or by using corresponding instructions.

* Objects in a group are automatically "animation enabled" if group their is, so it is not need to set it for each individual object in the group.
* Children groups of animated group will move with a parent, so they do not need to be "animation enabled". They have to only if you want to animate them independently from their parent.

* [![Animated object](/wikidata/images/thumb/e/e8/Ylands-Editor-Animator-example3.gif/120px-Ylands-Editor-Animator-example3.gif)](offline_stub "Animated object")

  Animated object
* [![Animation properties](/wikidata/images/thumb/e/e2/Ylands-Editor-Animator-example1.png/120px-Ylands-Editor-Animator-example1.png)](offline_stub "Animation properties")

  Animation properties

### Properties

* **Position / Rotation animator** - assigned animator game logic
* **Movement / Rotation time offset** - time offset of the animation (seconds)
* **Platform** - whnever the object will also move characters standing on it

### Note

* Pickable object can be also animated, but they will stop to do when picked up.

# Animator game logic

Animators are special game logic, which define a movement (translation or rotation). When an animator is assigned to a object, that object will perform that movement until the animator is either unassigned or disabled. Animators are either assigned trough object properties panel, or from script.

* When animator is unassigned, the object will stop the movement in its current position. If the animator is then assigned again, the movement will reset.
* If object's animator is disabled, the movement will pause, when the animator is enabled again, the animation will resume from current position.

### Animator types

* [**Position Animator**](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position") - defines translation animation
* [**Rotation Animator**](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation") - defines rotation animation

### Animator events

* When animator is active and "spawn events" option is enabled, the animator will generate [**On Animator Cycle End**](Ylands_Tile_-_Animator_On_Cycle_End "Ylands:Tile - Animator On Cycle End") event at the end of each repeat.

### Note

* Animators can be tested using "Test animators" button in Playtest sub menu, or by using F7 hot key.

### Note

* Each **object** can have assigned **one move** (position) animation and **one rotation** animation **at one time**. When new animation is assigned, the previous one stops and will be overwritten by new one. Only rotation and position animations stack together.

# Animation instructions

Objects does not have to be animated only using animators, it can be also achieved by using specific instructions found in visual scripting. When such instruction is used on animation enabled object, that object will start executing instructed movement immediately.

* [![Animation instruction](/wikidata/images/thumb/0/08/Ylands-Editor-Animator-example2.png/120px-Ylands-Editor-Animator-example2.png)](offline_stub "Animation instruction")

  Animation instruction

### Animation events

* When an object finishes given instruction, it will send corresponding [**On Movement End**](Ylands_Tile_-_On_Movement_End "Ylands:Tile - On Movement End") or [**On Rotation End**](Ylands_Tile_-_On_Rotation_End "Ylands:Tile - On Rotation End") event.

### Note

* These instructions work only on "animation enabled" objects (objects marked as "animated" in properties)
* Any object can have only one translation and rotation animation assigned at one time.

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | Animated objects, [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Animated_objects&oldid=332406>"

[Category](offline_stub "Special:Categories"):

* [Editor: How To](offline_stub "Category:Editor: How To")