From Bohemia Interactive Community

(Redirected from [Ylands Client Script](index "Ylands Client Script"))  

Category: [Script: How To](offline_stub "Category:Script: How To")

# Introduction

Client scripting is new way how to optimize multiplayer games created in Ylands editor. It allows to offload some of the scripting from server and execute it only on the client meaning that these scripts are not subjected to player multiplayer latency (i.e ping). However this advantage is coming with few disadvantages.

### Differences

Because the local scripting is not authorized by server, it does not allow to do all the stuff possible with "normal" (server) scripting. Everything done trough Client Scripting stays only on the client, so there are several limitations imposed by this fact.

* Only handful of Game Logic are supporting Client Scripting
* Limited script abilities
  + Can only read data from the scene but can't write data to the scene (i.e object color, hit points etc.).
  + Cannot change properties of supported Game Logic.

On the other hand Client Script allows to do many things that are not needed to be authorized by server, because they only matter to the client (player) or stuff which would not be effective in Server script due the latency. It is mostly useful for improving player UI experience.

* Extensively customize UI on the client.
* Program simple UI games on the client.
* Utilize new instructions such as:
  + On Update event, which executes every frame, to create i.e animations.
  + Get Cursor position.
  + Get Screen resolution.
  + And much more.

In order to assure the communication between server and client scripting, there are events that allow to send/listen to messages between those two. For example you can send a final score of 2D UI game to the server to be included in the leaderboard.

### Supported Game logic

* Custom Controls
* Custom HUD
* Custom Window
* Event Listener
* Global Storage

# Client scripting

### How to

[![](/wikidata/images/thumb/a/af/Ylands_Client_Script_-_toggle1.png/300px-Ylands_Client_Script_-_toggle1.png)](offline_stub)

Switch

If client scripting is supported by the Game Logic, it can be toggled by switching the canvas by using the to toggle found in the top bar.

#### Note

Clients / Server scripts run simultaneously, one does not disable the other.

### Variables and Custom Instructions

Variables and instructions in Client Scripting work same way as in Server one, variables and instructions defined in Global Storages are available globally within the script, however only for Client Scripts. Due to the nature of Serve / Client scripts they are separated.

#### Custom Parameters

Client Script variables can be exposed as Custom Parameters in same way as Server ones and they will appear along them in Object Properties.

### Client <-> Server events

[![](/wikidata/images/thumb/3/30/Ylands_Client_Script_-_event1.png/300px-Ylands_Client_Script_-_event1.png)](offline_stub)

Client event

Special events can provide to provide data from Client to the Server (and vice versa).

#### Send Message To Server

* **Object** - target object receiving the event
* **Name** - event name
* **Argument(s)** - data sent with the event

#### On Client Message Received

* **Player** - player (client) sending the event
* **Name** - event name
* **Arguments** - array of data sent with the event

#### Send Message To Client

* **Player** - player (client) receiving the event
* **Object** - target object receiving the event
* **Name** - event name
* **Argument(s)** - data sent with the event

#### On Server Message Received

* **Name** - event name
* **Arguments** - array of data sent with the event

# See also

### Instructions

* [Ylands:Tile - YGameSession - Send Message To Client](Ylands_Tile_-_YGameSession_-_Send_Message_To_Client "Ylands:Tile - YGameSession - Send Message To Client")
* [Ylands:Tile - YGameSession - Send Message To Server](Ylands_Tile_-_YGameSession_-_Send_Message_To_Server "Ylands:Tile - YGameSession - Send Message To Server")

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), Client script, [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Client_Script&oldid=331978>"

[Category](offline_stub "Special:Categories"):

* [Script: How To](offline_stub "Category:Script: How To")