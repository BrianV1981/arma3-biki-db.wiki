From Bohemia Interactive Community

(Redirected from [Ylands Game set](index "Ylands Game set"))  

Category: [Script: How To](offline_stub "Category:Script: How To")

# Overview

Game set is a "**bundle**" of custom **games** linked together. All games included in a Game set can **share** same [**Storage**](Ylands_Persistent_Storage "Ylands:Persistent Storage") and, if there are available instances, Players can be transferred between those games.

* To be fully included in the set, custom **game have to be uploaded** onto workshop.
* Player transfer can be achieved only between already running game instances. It is not possible to transfer player when game is run locally.
  + Game instance = game running on official dedicated server.
  + Target instance is chosen automatically.
  + If there wont be any instance available, new instance will be spawned automatically.

### Game set storage

* Work similar way as [**Storage**](Ylands_Persistent_Storage "Ylands:Persistent Storage"), but can be accessed from any game in the set.
* Game set storage **data** are always **unique to a specific player**.
* Storage data can be updated only if owning player is actually connected to the game (it will not work on disconnected players).

### One game/workshop account

In order to have all the rights when publishing Game set and its subset games, it is important to use same account in game and on workshop - **these accounts have to be linked**. There are several reasons for this:

* When uploading a game to workshop, the **game owner** has to be **same** as **user** logged on to **Workshop**.
* If a **game** is a **member** of **Game set**, the **user** publishing it has to be also **author** of that **Game set**.

**If the Ylands account and the workshop account are not properly linked, the workshop will refuse to accept the uploaded game, because the owner of the game and the owner of workshop account are not same.**

## Create and modify Game set

### New Game set

First step in order to have one more custom games in one set is to create new Game set.

* Enter editor.
* Navigate Editor menu -> Game set manager to open Game set window
* Click "Create game set" button and enter name

### Add game

All games to be included in a set need to be added to the set "locally" and then published to Workshop.

* Open Custom game which you want to include in a set
* Open a game set by clicking the "Edit" button.
* If currently opened custom game is not part of the game set "Add current game" button should be available.
* Add current game to game set -> game should appear in the list with note "Added locally"
  + Local games are not yet part of the Game set
  + In order to update the Game set with new game on back-end, it is necesery to publish that games to workshop.
* [**Export the game**](Ylands_Game_export "Ylands:Game export").
* Publish (or update) the game onto Workshop.
* Open the Game set manager and observe the published game in the list without "Added locally" note.

* [![Game set manager](/wikidata/images/thumb/6/62/Ylands-Game-set-1.png/120px-Ylands-Game-set-1.png)](offline_stub "Game set manager")

  Game set manager
* [![Game set manager](/wikidata/images/thumb/6/68/Ylands-Game-set-2.png/120px-Ylands-Game-set-2.png)](offline_stub "Game set manager")

  Game set manager

### Remove game

In order to remove the game from a set, it have to be removed "locally" and then uploaded to workshop.

* Open the game you want to remove.
* Open Game set manager and select related Game set.
* Click remove.
* [**Export the game**](Ylands_Game_export "Ylands:Game export").
* Update the game onto Workshop.

* [![Game set manager](/wikidata/images/thumb/8/81/Ylands-Game-set-3.png/120px-Ylands-Game-set-3.png)](offline_stub "Game set manager")

  Game set manager

# Game set storage

### Add Game set variables

All games used in a Game set can share same [**Storage**](Ylands_Persistent_Storage "Ylands:Persistent Storage").

* Use "Storage" tab in Game set properties to modify the storage.
* Use "Add new variable" button to add new variable to storage.
* Set variable name, type and default value.
* **Important**
  + Pay attention to variable type setting, this cannot be changed later!
  + New variable is committed to Game storage right after variable settings are confirmed.
  + Once committed, storage variables cannot be deleted, only marked as "obsolete" (to assure continuous game compatibility).
* Storage variables will become available in Visual scripting under Variables -> Game set category.
* Game storage variables can be used in same way as entity storage variables, but in this case the owner always have to be a player.

* [![Game set storage](/wikidata/images/thumb/a/a4/Ylands-Game-set-Storage-1.png/120px-Ylands-Game-set-Storage-1.png)](offline_stub "Game set storage")

  Game set storage
* [![Game set variables](/wikidata/images/thumb/3/3e/Ylands-Game-set-Storage-2.png/120px-Ylands-Game-set-Storage-2.png)](offline_stub "Game set variables")

  Game set variables

# Transfer player between games

* Once a game is part of a Game set it possible to transfer players between these games via Visual scripting.
* Relevant [**script instructions**](Ylands_Tile_-_Reserve_game_session "Ylands:Tile - Reserve game session") can be found in category Game -> Multiplayer in Visual scripting.
  + Reserve game session - This instruction will try to reserve a session for given players.
  + Dispatch game session - This instruction will dispatch players to reserved session.
* To obtain [**Game ID**](Ylands_Change_Game_ID "Ylands:Change Game ID") (Guid) open the Game set and click **Get ID** button.

* [![Instructions](/wikidata/images/thumb/2/2e/Ylands-Game-set-session-1.png/120px-Ylands-Game-set-session-1.png)](offline_stub "Instructions")

  Instructions
* [![Example](/wikidata/images/thumb/3/30/Ylands-Game-set-session-2.png/120px-Ylands-Game-set-session-2.png)](offline_stub "Example")

  Example
* [![Obtain game ID](/wikidata/images/thumb/1/1d/Ylands-Game-set-session-3.png/120px-Ylands-Game-set-session-3.png)](offline_stub "Obtain game ID")

  Obtain game ID

## See also

* [**Start Matchmaking**](Ylands_Tile_-_Matchmaking "Ylands:Tile - Matchmaking")
* [**Reserve session**](Ylands_Tile_-_Reserve_game_session "Ylands:Tile - Reserve game session")
* [**Matchmaking**](Ylands_Matchmaking "Ylands:Matchmaking")

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), Game set, [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Game_set&oldid=332401>"

[Category](offline_stub "Special:Categories"):

* [Script: How To](offline_stub "Category:Script: How To")