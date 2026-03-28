From Bohemia Interactive Community

(Redirected from [Ylands Tutorial - Time](index "Ylands Tutorial - Time"))  

Category: [Ylands Tutorial](offline_stub "Category:Ylands Tutorial")

Sometimes you need something to happen with a delay or to keep happening continuously in a loop. First option is to use the **Delay** instruction, but you can as well use **Time Game Logic**.

This object allows you to perform something after a give amount of time (you can specify whether real time or game time). Because you can set how many times the waiting and event execution should repeat you can make a loop (an infinite one, if you specify -1) as number of repeats.

Another important thing to know is that the Time Game Logic doesn’t run when it is disabled. So when you want something to happen five seconds after,say , entering a Trigger Zone, you create Time Game Logic, set the time to 5s and disable it. Then you enable it when the player enters the trigger zone… and that’s it.

## The Lamps

Here you can see an infinite loop that always waits few seconds, then executes **On Trigger** (which makes the lamp go on or off) and then waits again.

## The Countdown

There are two Time Game Logic objects located in the corner of the wooden railing. One is set to execute in 10 seconds. Because it is enabled by default it will execute 10 seconds after that game starts. Then it enables the second Time Game Logic, which will perform five “ticks”, each 0.5s apart. On every execute we show a countdown variable's current value and reduce it by 1.

## The Equipment

When a player steps in front of the armor we use Delay script tile to gradually change players equipment.

**Note:**

When you set something to trigger **On game start** or right away by having the Time Game Logic enabled with no delay set, please bear in mind that game start doesn’t equal the moment when you see your scene after loading. The game starts in the background and objects are being initialized first before the camera is enabled and this can take anything from few seconds to several dozens of seconds (when starting a dedicated server session).

**Note:**

One of the worst things you can do when it comes to game performance is to perform operations within a looped Time Game Logic with a very short wait time. The shorter the time between each execute and more heavy the script you perform, the more significant impact on game's performance it has. If you are not sure whether your game runs slowly because of your scripting, be sure to check the performance profiler.

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Tutorial_-_Time&oldid=332436>"

[Category](offline_stub "Special:Categories"):

* [Ylands Tutorial](offline_stub "Category:Ylands Tutorial")