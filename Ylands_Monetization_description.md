From Bohemia Interactive Community

(Redirected from [Ylands Monetization description](index "Ylands Monetization description"))  

Category: [Editor: How To](offline_stub "Category:Editor: How To")

With the addition of custom monetization to Ylands, lot of new options were added for creators. On the other hand, since we want to give creators as much freedom as possible in creating any type of game they want, it also made the whole system much more complex and requires more detailed explanation.

Since Ylands can be played in many different ways (for example singleplayer, local multiplayer, rented dedicated server, sharegames and others), creators will have to take this fact into account. No custom game will be possible to play in all of those ways present in Ylands at once, because some of them are mutualy exlusive. That means that before actually creating a new game, it is good idea to first think what type of game is it going to be and how is it going to be played. This overview will summarize all available ways how to play a custom game in Ylands and what needs to be done to make available each of them to players. Although to fully grasp all the options, several terms need to be explained first. Many of them are completely new concepts in Ylands.

# World saving

In previous versions of Ylands, all custom games created in Editor had automatically this feature enabled. World saving is allowing every game to save all changes to the game world like buildings, terrain modifications and others. This way, we made life easier for many creators, because there was no extra scripting necessary to enable saving. When new game was started, it created it is own save file. Disadvantage of that system is, that players progress in different save files is being saved separately. Each save file created from that game becomes unique world on it is own and player cannot transfer his progress from one save file to another, even though it is the same game. This is valid also when this game is placed to dedicated server. Player who joins that server and makes some progress there, doesn't see the same progress when he joins to another server with the same game. As it is obvious, this system works well only for certain types of games (like friends building city together), but is unusable for games, where players don't do world modifications, where servers need to be interchangable and where it shouldn't matter to which server with that game player connects. That's the reason why we made the world saving option in Editor optional (with default off) and there was introduced a different way how to save progress of players.

# Persistent user data

Creators are now able to choose what kind of information are they going to save, to allow players to progress in their games and to enable them to continue where they left off no matter to which server they connect. Those data are stored separately from the server where players play. Creators need to script manually what is going to be saved and when, but it gives them much more freedom. Example scenario might be game, where players mine crystals, sell them for gold and for gold buy better equipment. Creator will need to store for each player amount of crystals he has, amount of gold and which equipment player already bought, but that should be everything. Player always spawns in the same looking world which he can't modify, loads his progress and continues in playing until his progress is saved again. In this case there would be no need for world saving, although both saving systems can be freely combined.

**See:** [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage")

# Automatic servers

In older versions of Ylands every game in a Workshop in order to be played was first downloaded to players machine, and then it could be played as for example singleplayer or local multiplayer. Now many of the Workshop games are allowed to be played online directly from the Workshop. Player just needs to find the game by searching for it in main menu and click play button. Automatic server of that game gets spawned (or player is connected to already existing one) and he can enjoy the game without it being downloaded to his machine. Please note, that not every game will spawn Automatic servers based on some other settings, mainly presence of World saving. When game has world saving enabled, it won't be spawning Automatic servers and matchmaking won't work for it. Players need to use multiplayer lobby, friend invites, direct join codes or local multiplayer in order to play that kind of game with other people.

# Monetization

Creators are now able to monetize pretty much anything in their games. New game logic Transaction was added to Ylands editor and creators can connect it to any feature that their game contains. Once the transaction game logic gets triggered by any player, he can make a purchase for coyns. Creator automatically receives 70% of coyns from any transaction that was made in his game, if that game run in our protected environment on any Rented dedicated server or Automatic server. It is up to the creators how wisely are they going to use monetization in their games.

# Protected game in Workshop (disabled local hosting)

Since monetization and Persistent user data are sensitive information that we can't allow anyone but game creator to tamper with, playing games from workshop needs to be secured. When game is being uploaded to workshop for the first time, creator can choose if that game is going to be Protected or not (if there is either monetization or Persistent user data, game is set to protected automatically and it cannot be changed). Protected game can be played only directly from workshop on one of our servers, no matter if it is Rented dedicated server or Automatic server. Protected game never gets downloaded to players machine, so player never has access to any sensitive information it contains.

If workshop game is unprotected, it can also be played on any of our servers, but it can also be downloaded to players machine, where he can play it as singleplayer or start a local multiplayer session where he acts as a host. In case the workshop game is unprotected, it can potentially reach wider audience, but it cannot contain any sensitive data like monetization, and creator must take into account the fact, that players can eventually reverse engineer his creation. Protected status of a game in workshop cannot be changed later (game must be removed from Workshop and uploaded there again if creator wants to change it) so games should be set to unprotected only if creator wants to make it completely freeware and doesn't have any further plans with it.

Since monetization and persistent user data cannot work outside of our protected workshop environment, we have made workshop export the default one in Ylands editor. Game can still be exported and played locally, but since it can behave differently in this mode, this option is available rather for testing purposes or for players who want to run their creations outside of Ylands workshop, not for common users.

# Use cases

From the creators point of view, there are 4 basic types of workshop game that you need to be aware of and take that into account all the consequences when deciding what kind of game you are going to make:

### 1. Game has world saving enabled and on workshop is unprotected

* game will not be spawning Automatic servers
* matchmaking will not be used to search for available multiplayer games
* game can be played on rented dedicated servers and it is save file can be freely downloaded and stored locally for later use
* game can be downloaded to players machine and played locally
* game can be played as Sharegame and it is save file can be freely downloaded and stored locally for later use
* game cannot have monetization
* game cannot have persistent user data

Notes: suitable for cooperative building with friends, no automatic servers but lot of other options how to play it, each server where the game runs will have unique world

### 2. Game has world saving enabled and on workshop is protected

* game will not be spawning Automatic servers
* matchmaking will not be used to search for available multiplayer games
* game can be played on rented dedicated servers but it is save file cannot be freely downloaded and stored locally for later use; once the game is removed from the server, all progress is irreversibly gone
* game cannot be downloaded to players machine and played locally
* game cannot be played as Sharegame
* game can have monetization
* game can have persistent user data

Notes: only way how to play this game is through rented dedicated servers and progress can be lost if game is replaced there, audience won't be very wide, monetization will probably not be very efficient here

### 3. Game doesn't have world saving enabled and on workshop is unprotected

* game will not be spawning Automatic servers
* matchmaking will be used to search for available multiplayer games
* game can be played on rented dedicated servers
* game can be downloaded to players machine and played locally
* game cannot be played as Sharegame
* game cannot have monetization
* game cannot have persistent user data

Notes: game with no option to save any kind of data, score or progress, suitable only for quick arena games or games like chess where people just play couple of rounds and don't care about saving of their progress

### 4. Game doesn't have world saving enabled and on workshop is protected

* game will be spawning Automatic servers
* matchmaking will be used to search for available multiplayer games
* game can be played on rented dedicated servers
* game cannot be downloaded to players machine and played locally
* game cannot be played as Sharegame
* game can have monetization
* game can have persistent user data

Notes: most suitable type of game for monetization, uses Automatic servers so it is the most accessible for players, saves their progress, servers are interchangable

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), Monetization, [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Monetization_description&oldid=332340>"

[Category](offline_stub "Special:Categories"):

* [Editor: How To](offline_stub "Category:Editor: How To")