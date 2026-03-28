From Bohemia Interactive Community

(Redirected from [Ylands Tutorial - Entity interactions](index "Ylands Tutorial - Entity interactions"))  

Category: [Ylands Tutorial](offline_stub "Category:Ylands Tutorial")

This is the first one in the series of scripting tutorial scenes showing how you can make your game interactive through scripting. The first scene shows how easy it is to perform actions in your game by **using interactible objects**.

**NOTE**

*Before you look at how the particular scenes work, run them first by pressing "**Test game**" button (under **Test**) or by pressing **F9** key. This will run the currently open game in the test mode so that you can actually play it and interact with its objects. You can leave the running game any time by pressing **ESC** key and selecting "**Return to the editor**" (under "**Leave game**").*

## Scripting basics

Before we get to describing this particular scene, let's go over some basic aspects of scripting in Ylands.

Scripts are attached to objects in scene.

These objects are of two types:

* entities - solid objects you see in the game ( a tree, table, grass, wolf etc.)
* Game Logic objects (GL) - these are special objects that perform certain actions (emit particles, play sounds, detect player or other entity entering them and much more)

**NOTE**

*Any entity can have a script attached unless it is a group of entities or a stackable entity. If you need to attach a script to a stackable entity, you must set it first as* unique *in its properties.*

Object's script can be added or edited by pressing the green button at the bottom of its properties window (or by **double clicking an object while holding Left Shift key**). Scripting in the editor is actually a "**visual scripting**". You place and connect together various tiles representing actions and events which are then processed by the game.

There two main type of tiles:

**events**

Event is an "entry point" into a code. It is executed when a specific action happens with the parent object (the one to which the script is attached) or even when something more generic occurs. To these events are attached instructions which are executed from top to bottom after this event "happens".

**instructions**

Each instruction is tile that performs an action. Usually you need to provide it with various parameters to specify what exactly you want it to do or with what object.

In this scene there are three scripted interactions:

## The Lever

When you switch on or off the lever, the door next to it will either open or close. That is done by this simple script attached to the lever, which contains two events:

**On switch on**

this event is executed when the lever is switched on. When that happens, it either opens or closes (based on its current state) the door we selected via eyedropper tool present within the open/close instruction tile.

**On switch off**

this event does the same action as the one above but it is triggered when this lever is switched off.

We created this very simple script by drag and dropping these tiles from their respective categories on the left side (**Events** and **Entities/Actions**) and attaching them to each other. Then we selected the door in the scene.

## The Door

There are many more ways to interact with objects then just by using a lever. You can use any events to trigger any other action. In this case opening or closing the door lights or extinguishes the torch.

Look again at the events we set up in the door's script and you'll immediately see what it does.

If you open the Events section on the left, you will be presented will all the events this object (Wooden door) supports. The **On Open** and **On Close** events are shown in black because they are already used in the script. Note that every event can be used only once in each script.

## The Golden Penguin

When you pick up the golden penguin a penguin statue will appear in front of you.

The script behind looks a bit more complicated, but there's no need to worry - it can be easily explained.

* The golden penguin has a script with an event that is executed when someone picks it up (when the pick action is finished, to be exact).
* At that point it spawns an entity we chose from a list (Penguin statue) at the specified position and with the specified rotation.
* When you put the **Spawn entity** tile in the script, you will notice that that it requires you to provide coordinates for its position.
* What we did here is that we use one instruction to provide the values another instruction requires.
* Because the **Get position** instruction gives us position coordinates, we place a dummy object (Game logic object called **Reference point**) where we want the statue to spawn, read its position by using **Get position** instruction and use the result as the position where the penguin statue will be placed. If this, at this point, is too difficult for you to understand, don't worry about it. You can always just type in the values manually.

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Tutorial_-_Entity_interactions&oldid=332431>"

[Category](offline_stub "Special:Categories"):

* [Ylands Tutorial](offline_stub "Category:Ylands Tutorial")