From Bohemia Interactive Community

(Redirected from [Ylands Game logic - Skills](index "Ylands Game logic - Skills"))  

Categories: [Game Logic](offline_stub "Category:Game Logic")[Ylands 1.3](offline_stub "Category:Ylands 1.3")

# Description

* Allows creators to make their own custom skills and actions
* You can assign a skill to any player role or assign it to player via visual scripting
* If there are skill present in your game, you can see a skill list in your inventory screen and you can change hotbar to skill hotbar by pressing ~

# Properties

### Description

* A short description of your skill

### Icon

* Skill icon that will represent the skill in skill list and hotbar

### Overrides mode

* Enable this if you want the skill execution to completely override player motion input and state (e.g., walking, flying)
* If you enable this option, it might be a good idea to add an animation, since no default animation will show
* **Note:** This option muset be enabled if you want the "Movement" element to work!

### Duration

* Determines how long the skill lasts (will also affect the timeline)
* **Note:** If you have elements on the timeline and set the duration to be shorter than the position of those elements, they will be deleted!

### Cooldown

* Set cooldown - how long you have to wait until the same skill can be used again

### Entry condition

* Set up condition a player must meet to execute the skill

### Entry cost

* Resource cost required to enter skill. Set up target resource and how much skill execution costs

### Interruption

* Set up what will interupt this skill

### Is Charged

* Turns on charge settings, where you can set up individual charge states and their duration

### Loops in

* Sets up whether the skill loops and in which state
* None - skill does not loop
* Last charge state - Last charge state loops as long as the button is held
* Skill execution - Skill execution loops as long as the button is held

### Is Modal

* Turns on modal settings, where you can set up modal states
* You are able to select modal skills in the skill hotbar to enter a "mode" from which you can execute elements on timeline via default action button.(Default LMB on PC)

# Elements

* This is a list of elements creator can put on the timeline to create their custom skill

### Marker

* Serves as a reference point for visual scripting
* Put it anywhere on a timeline to run custom script at specified time

### Sound

* Plays chosen sound effect
* Can be instant or looped (switch is located top left, above properties)

### Full Body Animation

* Adds a full body animation chosen from the list
* When chosen, animation is automatically set to its default duration
* You can shorten or lengthen the animation
* When shortening, the animation will cut off at the end point
* When lengthening, the character will be stuck in the last animation frame until it ends
* If you lengthen the animation, the part that is longer than its default duration will be highlighted in red

### Upper Body Animation

* Same as full body animation, but only affects the upper part of character's body

### Movement

* **Note**: You have to check the **Override mode** option in properties for this element to work!
* Movement is a timeline element that moves characters based on set time and velocity (X,Y,Z)
* If you set up one movement element on timeline, start and end of timeline will be considered a zero vector and player will move between them and its element.
* If you set up two ore more movement elements on timeline, you will move based on set velocity and time between those elements. Imagine setting up a first movement element at time 1, velocity (0,0,0) and second element at time 2, velocity (0,10,0). At time 1, player will start moving and during the 1 second, they will move 10 units up.

### Particle

* Plays chosen particle effect
* You can either choose a particle effect in the editor and edit it, or choose a prepared template from game logic

### Melee hit

* Element that lets you define a sector around player that returns entities in that sector.
* You can then manipulate those entities in visual scripting
* Melee hit will detect obstructions and will not hit entities behind items and walls

### Movement restriction

* Allows restricting player movement
* No running or no moving

### Change Speed

* Allows making player faster or slower

### Hide Item

* Hides any item currently held in hand

### Aiming Mode

* Switches to aiming mode, shows crosshair to see where exactly character is looking, useful for raycasts and projectiles

### Raycast Hit

* Casts a ray in camera direction or direction of the crosshair when aiming mode is active
* You can manipulate objects or position hit by your raycast in visual scripting

### Projectile

* Shoots a projectile from player position, either in direction of where character is looking, or crosshair in aiming mode
* Choose entity that will be used as a projectile by selecting a entity template
* You can specify what will happen after projectile hits/misses/hits ground in visual scripting

### Shape Hit

* Element that lets you define a sector around player that returns entities in that sector.
* You can then manipulate those entities in visual scripting
* Shape hit will not detect obstructions and will hit entities behind walls.

### Modify Resource

* Modifies chosen resource (adds or subtracts value)

### Resource Cost

* Checks if player has enough of resource to continue executing skill
* If they do, specified resource value is subtracted and skill continues
* If they don't , skill is interrupted

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), Skill, [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Game_logic_-_Skill&oldid=350094>"

[Categories](offline_stub "Special:Categories"):

* [Game Logic](offline_stub "Category:Game Logic")
* [Ylands 1.3](offline_stub "Category:Ylands 1.3")