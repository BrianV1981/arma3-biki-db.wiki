From Bohemia Interactive Community

(Redirected from [Ylands Visual scripting introduction](index "Ylands Visual scripting introduction"))  

Category: [Script: How To](offline_stub "Category:Script: How To")

# Game objects

In Ylands editor you will encounter two basic kinds of objects which you can place into the scene and that will help you create your own level / scenario / game. Those are **Entities** and **Game logics**. Both are very important and by having a closer look at them, we will show you how they can be useful to you.

## Entities

These are objects you normally see in the game when you play. It can be tree, building block, animal or NPC character. When you place them into the scene inside editor and then play this custom level, all those objects will behave the same way as you are used to in any other Ylands game. You will be able to cut down trees, kill animals, that will run around as usual, and so on. In general, entities are objects that create the environment of your level.

## Game logic

These are special objects that are visible only in the editor and help you control your game. For example Trigger zone is object that marks certain area, and when it is entered or leaved by some player, it can perform various actions. Game logics are invisible when the level is being played, but they still react to player or events and perform what they are designed to do.

## Object selection and properties

Both Entities and Game logics can be, when placed into the scene, edited and adjusted. **Object properties panel** can be opened by simply **double-clicking** any object, or by selecting it and clicking on **Object properties** button in **Object selection** panel. Depending on what object are you editing, you will be shown parameters which you can change. For example, when editing a tree you will be able to modify it is color, hitpoints or choose to make it indestructible. Or, if the object you are editing is a door, you can select if it is locked or wide open.

Some Game logics, like Trigger zone, can't change it is color or can't be made indestructible, since the player will never see them while playing or be able to focus them. But you can change their size or shape and modify what type of objects is going to trigger them.

* [![Object selection panel](/wikidata/images/thumb/a/a9/Ylands-Editor-object_selection_panel.png/100px-Ylands-Editor-object_selection_panel.png)](offline_stub "Object selection panel")

  Object selection panel
* [![Object properties panel](/wikidata/images/thumb/7/76/Ylands-Editor-object_properties_panel.png/99px-Ylands-Editor-object_properties_panel.png)](offline_stub "Object properties panel")

  Object properties panel

## Visual scripting

The best thing about Game logics and Entities is that they are able to interact with each other. You can place door near Trigger zone and make the door to be unlocked when player walks trough the Trigger zone. Or you can replace Trigger zone with lever and unlock the door when player pulls levelers handle. Or the door can be unlocked only when player enters the Trigger zone with some specific item in his inventory. The possibilities are endless.

The thing that glues Entities and Game logics together is **Visual scripting**.

# Visual scripting basics

Visual scripting is simple but powerful tool for creating custom games. Scripting is object oriented and underlying code is based on [Java Script](https://www.w3schools.com/js/js_syntax.asp), which will in future be possible to edit directly. Because of this we will try to adhere to similar [conventions](Ylands_Script_conventions "Ylands:Script conventions").

Visual scripting code can be attached to any object in the game, which means that you can add custom script to both Entities and Game logics to make them behave the way you want. To start scripting, **double-click** some object while holding **SHIFT**, or select it first and then click **Edit script** in the Object selection panel.

Scripts are assembled from "**script tiles**" (or just **tiles**), which can serve various purposes. Scripting itself is performed by looking for script tiles that contain desired function from the menu on the left and then dragging those pieces of code to the area on the right, where those pieces can be assembled into functioning code. Let's have a closer look on what kinds of tiles you may encounter.

## Script tiles

Visual scripting code is composed from script **tiles**. There are three basic types of tiles: **events**, **instructions** and **literals**. Tiles can be snapped together to create a **sequence**, but sequence is **valid** only when it starts with **event** tile, otherwise it won't execute. Also, lonely tiles which are not part of any valid sequence are not executed either.

For example - doors, when opened by player, will execute **On Open** event. So, if door entity has a script and in this script there are instructions attached to On Open event, the code (tiles) under it will execute every time a player will open this door. If the code sequence don't include the On Open event tile, the game wouldn't know when this sequence is supposed to execute and it never would.

* **Tile** - One piece of visual scripting code
  + **Event** - Special tiles, serving as anchor for instruction blocks. Each Entity and Game logic object has a specific set of events. Just like with Object properties, there was no sense for Trigger zone to have option for changing it is color, there is no sense for it to have for example On Open event available. These will be available only for door-like objects. On the other hand, Trigger zone will have events On Trigger Enter and On Trigger Exit, which would make no sense on doors.
  + **Instruction** - Command tiles performing various functions. They can be attached to other tiles. Most of the tiles are instructions and their functions will be explained separately. Functions are of two types - **expression** and **statement**. The difference between two is that expression instruction returns a value and it has to be placed inside another instruction as input. Statement is standalone instruction which, on other hand, has to placed in sequence.
  + **Literal** - Tiles with fixed value, that can be placed inside instruction tiles as an input. They can contain texts, boolean values (true / false), reference to specific entity in the scene etc.
* **Sequence** - An assembly of tiles.

* [![Tiles](/wikidata/images/thumb/7/70/Ylands-Editor-VS_intro1.png/120px-Ylands-Editor-VS_intro1.png)](offline_stub "Tiles")

  Tiles
* [![Expression vs statement](/wikidata/images/thumb/7/75/Ylands-Editor-VS_intro1-1.png/120px-Ylands-Editor-VS_intro1-1.png)](offline_stub "Expression vs statement")

  Expression vs statement
* [![Sequence](/wikidata/images/thumb/d/db/Ylands-Editor-VS_intro2.png/120px-Ylands-Editor-VS_intro2.png)](offline_stub "Sequence")

  Sequence

# Working with tiles

New tiles are dragged from left panel to the working area on the right. To quickly search for desired tile, search bar can be used. Tiles can be snapped / unsnapped together via mouse dragging. Literals are inserted in instruction tiles and usually serve as input value for that instruction. **Event tiles** can be placed freely in the canvas and serve as starting point of a sequence. Already existing tiles can be **duplicated** by holding **CTR** while dragging. To pull **single** tile from sequence hold **SHIFT** while dragging. For easy navigation trough complex script, use key **F** to cycle trough top-level tiles of stacks.

* [![Click to see animation](/wikidata/images/thumb/f/f9/Ylands-Editor-VS_intro3.gif/120px-Ylands-Editor-VS_intro3.gif)](offline_stub "Click to see animation")

  Click to see animation

# Scripting examples

## Scripted game logic

In a simple scene, we have a wall with a torch and trigger zone. We want the torch to react to players presence, so we will setup a trigger zone that upon entering will lit the torch and after leaving it, the torch will be extinguished.

After placing the trigger zone into the level and opening script editor (double-click the trigger zone while holding shift), specific tiles for both actions (Light and Extinguish) can be found in category **Entities** -> **Actions**. For those actions to be executed they have to be attached to corresponding events **On Trigger Enter** and **On Trigger Leave**, which can be found in **Events** category. To select target for an instruction, click the **eyedropper** in entity literal, which will then allow you to pick an entity from scene.

* [![Example - trigger zone](/wikidata/images/thumb/7/72/Ylands-Editor-VS_intro_example1.png/120px-Ylands-Editor-VS_intro_example1.png)](offline_stub "Example - trigger zone")

  Example - trigger zone

## Scripted entity

Scripts on entities work in the same manner as on game logics. After opening script editor, list of appropriate events can be used to execute various instructions. In this scene, we want a lever to open and close doors. So we will edit lever script and add **Open** instruction to **n Switch On** event and **Close** instruction to **On Switch Off** event, both events can be found again in Events category and both instructions in Entities -> Actions.

* [![Example - entity events](/wikidata/images/thumb/0/0c/Ylands-Editor-VS_intro_example2.png/120px-Ylands-Editor-VS_intro_example2.png)](offline_stub "Example - entity events")

  Example - entity events

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | Introduction, [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Visual_scripting_introduction&oldid=332391>"

[Category](offline_stub "Special:Categories"):

* [Script: How To](offline_stub "Category:Script: How To")