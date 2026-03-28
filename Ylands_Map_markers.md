(Redirected from [Ylands Map markers](offline_stub "Ylands Map markers"))  

Category: [Script: How To](offline_stub "Category:Script: How To")

# Introduction

Map Markers allow creators to customize how their maps look and interact with the game using images. These are scripted much like UI widgets are - first a marker object is created and then customized with additional instructions. There are two types of markers - **Object markers**, which follow an object which they are attached to and **World markers**, which are placed on a position within the world.

Each marker needs to be labeled with a unique ID within the scope of it’s attachment (Object markers must be unique for their target object and World markers must always be uniquely identified). Each marker can be set to be visible from the start or, with some additional scripting, it can be shown/hidden for each player separately.

# Map settings

In order to use Map Markers, the **game map** visibility must be set to **Covered** or **Revealed** in Game Settings.

* [![Game Settings - Map](offline_stub)](offline_stub "Game Settings - Map")

  Game Settings - Map

# Map markers

## Object Marker

By adding a marker directly to an object, players looking at the map will be able to track it's movement (and direction, if set).

### Basic example

In the example below, a basic map marker is added on every tiger on the Yland:

* [![Example script](offline_stub)](offline_stub "Example script")

  Example script
* [![Event listener settings](offline_stub)](offline_stub "Event listener settings")

  Event listener settings
* [![Result](offline_stub)](offline_stub "Result")

  Result

### Advanced example

Further customization of the map marker is possible, as demonstrated in this example:

* [![Example script](offline_stub)](offline_stub "Example script")

  Example script
* [![Result](offline_stub)](offline_stub "Result")

  Result

**Note**: you can either **Get map marker** object using its **ID** or create it directly into a variable for reference.

## World Marker

Using the world marker gives the creators more freedom in placement, but on its own, it will not change its position. With a bit of determination, it is possible to create trails, quest zones or just decorate the map with custom images.

### Quest zone example

In this example is a simple "quest zone". It's set to cast no shadow and will keep it's size regardless of how much the player zooms in/out of the map:

* [![Example script](offline_stub)](offline_stub "Example script")

  Example script
* [![Result](offline_stub)](offline_stub "Result")

  Result

### Path example

Here is an example of a path made out of markers:

* [![Example script](offline_stub)](offline_stub "Example script")

  Example script
* [![Result](offline_stub)](offline_stub "Result")

  Result

# See also

List of additional Map Marker instructions:

* [Ylands:Tile - YMapMarker - Image](offline_stub "Ylands:Tile - YMapMarker - Image")
* [Ylands:Tile - YMapMarker - Image Color](offline_stub "Ylands:Tile - YMapMarker - Image Color")
* [Ylands:Tile - YMapMarker - Background](offline_stub "Ylands:Tile - YMapMarker - Background")
* [Ylands:Tile - YMapMarker - Background Color](offline_stub "Ylands:Tile - YMapMarker - Background Color")
* [Ylands:Tile - YMapMarker - Shadow](offline_stub "Ylands:Tile - YMapMarker - Shadow")
* [Ylands:Tile - YMapMarker - Scale](offline_stub "Ylands:Tile - YMapMarker - Scale")
* [Ylands:Tile - YMapMarker - Image Relative Scale](offline_stub "Ylands:Tile - YMapMarker - Image Relative Scale")
* [Ylands:Tile - YMapMarker - Scale With Zoom](offline_stub "Ylands:Tile - YMapMarker - Scale With Zoom")
* [Ylands:Tile - YMapMarker - Position](offline_stub "Ylands:Tile - YMapMarker - Position")
* [Ylands:Tile - YMapMarker - Offset](offline_stub "Ylands:Tile - YMapMarker - Offset")
* [Ylands:Tile - YMapMarker - Priority](offline_stub "Ylands:Tile - YMapMarker - Priority")
* [Ylands:Tile - YMapMarker - Rotate With Object](offline_stub "Ylands:Tile - YMapMarker - Rotate With Object")
* [Ylands:Tile - YMapMarker - Tooltip](offline_stub "Ylands:Tile - YMapMarker - Tooltip")
* [Ylands:Tile - Map Marker In Fog Of War Literal](offline_stub "Ylands:Tile - Map Marker In Fog Of War Literal")
* [Ylands:Tile - YMapMarker - In Fog Of War](offline_stub "Ylands:Tile - YMapMarker - In Fog Of War")
* [Ylands:Tile - YMapMarker - Is Visible](offline_stub "Ylands:Tile - YMapMarker - Is Visible")
* [Ylands:Tile - YMapMarker - Set Visible](offline_stub "Ylands:Tile - YMapMarker - Set Visible")
* [Ylands:Tile - YMap - Add World Map Marker](offline_stub "Ylands:Tile - YMap - Add World Map Marker")
* [Ylands:Tile - YMap - Add Object Map Marker](offline_stub "Ylands:Tile - YMap - Add Object Map Marker")
* [Ylands:Tile - YMap - Get World Map Marker](offline_stub "Ylands:Tile - YMap - Get World Map Marker")
* [Ylands:Tile - YMap - Get Object Map Marker](offline_stub "Ylands:Tile - YMap - Get Object Map Marker")
* [Ylands:Tile - YMap - Get World Map Markers](offline_stub "Ylands:Tile - YMap - Get World Map Markers")
* [Ylands:Tile - YMap - Get Object Map Markers](offline_stub "Ylands:Tile - YMap - Get Object Map Markers")
* [Ylands:Tile - YMap - Remove Map Marker](offline_stub "Ylands:Tile - YMap - Remove Map Marker")

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), Map markers |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](offline_stub "Ylands:Tile Category - Game"), [Entities](offline_stub "Ylands:Tile Category - Entities"), [Game Logic](offline_stub "Ylands:Tile Category - Game Logic"), [Logic](offline_stub "Ylands:Tile Category - Logic"), [Loops](offline_stub "Ylands:Tile Category - Loops"), [Instructions](offline_stub "Ylands:Tile Category - Instructions"), [Number](offline_stub "Ylands:Tile Category - Number"), [Vector](offline_stub "Ylands:Tile Category - Vector"), [Color](offline_stub "Ylands:Tile Category - Color"), [String](offline_stub "Ylands:Tile Category - String"), [Array](offline_stub "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Map_markers&oldid=331136>"

[Category](offline_stub "Special:Categories"):

* [Script: How To](offline_stub "Category:Script: How To")