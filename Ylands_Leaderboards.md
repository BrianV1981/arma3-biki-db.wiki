From Bohemia Interactive Community

(Redirected from [Ylands Leaderboards](index "Ylands Leaderboards"))  

Category: [Script: How To](offline_stub "Category:Script: How To")

# Overview

**Leaderboards** is extension of [**Persistent storage**](Ylands_Persistent_Storage "Ylands:Persistent Storage") allowing to store a specific value per player in a **automatically sorted database**. Whenever a new **value** is **submitted** to the database, it is compared with other entries and **ranked** accordingly. This **ranking** can be then **queried** from the database either individually **per player** or in form of a **ranked list**. Furthermore its is also possible to **constrain** the query to a specific **time period** - day, week, month and all time.

* **Leaderboards** are variables stored in [**Persistent storage**](Ylands_Persistent_Storage "Ylands:Persistent Storage")
  + Leaderboard variables can be either **Game** or [**Game set**](Ylands_Game_set "Ylands:Game set") specific.
  + Leaderboard variables are limited to 3 decimal **float** type.
  + Current **maximum** ranked leaderboard length is **500**.

### New leaderboard variable

**Leaderboard** variables are defined in similar manner as [**Game or Game set variables**](Ylands_Persistent_Storage "Ylands:Persistent Storage") and **same rules** apply here.

* Use editor **toolbar** to open Game or Game set storage.
* Click **Add new leaderboard** button to add new variable to storage.
* Set variable **name** and **sorting** method.
* **Important**
  + New variable is **committed** to Game storage right after variable settings are **confirmed**.
  + Once committed, storage variables **cannot be deleted**, only marked as "obsolete" (to assure continuous game compatibility).

* [![Game storage](/wikidata/images/thumb/0/01/Ylands-Editor-leaderboard_1.png/120px-Ylands-Editor-leaderboard_1.png)](offline_stub "Game storage")

  Game storage

* Once declared, leaderboard variables can be then utilized by instructions found in Visual scripting under **Game** -> **Leaderboard** category.

### Setting a score

In order to provide the leaderboard any relevant data, it is necessary to assign score to one or more players. Each score is then compared to other entries and sorted accordingly.

##### Time period

* In order to be able to create **time-specific** leaderboards, all values are actually stored and updated in **4 leaderboards** - daily, weekly, monthly and all time.
* Whenever a **new value** is stored using [**update**](Ylands_Tile_-_Leaderboard_-_get-set_score "Ylands:Tile - Leaderboard - get-set score") instruction, it is **automatically propagated** in all time periods.
* Daily, weekly and monthly leaderboards are periodically reset according to their time scope.

##### Instructions

* [**Update score**](Ylands_Tile_-_Leaderboard_-_get-set_score "Ylands:Tile - Leaderboard - get-set score") - will **automatically** update the score in **all** time **periods**.
* [**Set score**](Ylands_Tile_-_Leaderboard_-_get-set_score "Ylands:Tile - Leaderboard - get-set score") - allows to set a **specific** **score** value for **given time** period.

### Player information query

Once a score is committed to the database, it is possible to query for player score ranking, either **individually** or for a **segment** from the leadeboard.

* [**Get position**](Ylands_Tile_-_Leaderboard_-_get_position "Ylands:Tile - Leaderboard - get position") - will return a specific [**player info**](Ylands_Tile_-_Leaderboard_-_player_info "Ylands:Tile - Leaderboard - player info") object, which can be then parsed for more data.
* [**Player info**](Ylands_Tile_-_Leaderboard_-_player_info "Ylands:Tile - Leaderboard - player info")
  + **Get name** - returns name of target player.
  + **Get score** - returns current score value.
  + **Get ranking** - returns current score rank (max 500).
  + **Get update time** - returns when score was last updated ([UTC format](Ylands_Tile_-_Get_UTC_date "Ylands:Tile - Get UTC date"))

* [**Get segment**](Ylands_Tile_-_Leaderboard_-_get_segment "Ylands:Tile - Leaderboard - get segment") - will return a segment object containing given leaderboard range. Segment object can be then parsed for individual player info objects.
  + **Get Items** - allows to parse the segment in to an array of individual Player info objects.
  + **Get Max rank** - returns current highest rank achieved (max 500)

* **Important**
  + If there are **no** valid leaderboard **entries**, both instructions will return [**null**](Ylands_Tile_-_Null_literal "Ylands:Tile - Null literal") object.
  + **Lowest** leaderboard rank is **1**, which applies **also** for **segment** query.

* [![Example](/wikidata/images/thumb/e/e4/Ylands-Editor-leaderboard_2.png/120px-Ylands-Editor-leaderboard_2.png)](offline_stub "Example")

  Example

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), Leaderboards, [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Leaderboards&oldid=332422>"

[Category](offline_stub "Special:Categories"):

* [Script: How To](offline_stub "Category:Script: How To")