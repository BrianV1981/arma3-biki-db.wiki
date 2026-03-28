From Bohemia Interactive Community

(Redirected from [Ylands Game logic - Controller](index "Ylands Game logic - Controller"))  

Categories: [Game Logic](offline_stub "Category:Game Logic")[Ylands 1.6](offline_stub "Category:Ylands 1.6")

# Description

Controller allows to animate objects using Visual scripting and is responsible for capturing players input. Any object with controller assigned can be then possessed and controlled by a player. In order to achieve smooth movement, controlled objects are simulated locally on the client and automatically synchronized with the server. Due to the multiplayer constraints, the controller script is severally limited in comparison to "standard" visual scripting, we call this local scripting.

* Controller allows players to posses an object.
  + An object can be controlled (possessed) only by one player.
  + One controller can be assigned to multiple objects.
  + Controller is active even if the object is not possessed.

# Object and Controller setup

In order to make an object eligible for possession, first it has to be animated and allow "possession". Optionally it is possible to also setup a collision envelope, so that the object will collide with world.

1. Select an object you wish to control
2. Set the object as "Animated"
3. Enable "Can be possessed" atribute
4. Optionally: Set collision envelope

* [![Object setup](/wikidata/images/thumb/f/fa/Ylands-Editor-Controller_1.png/86px-Ylands-Editor-Controller_1.png)](offline_stub "Object setup")

  Object setup

### Collision setup

Enabling collision envelope will enable the object to collide with terrain and other entities. Currently the controller is using modified character controller, so the envelope shape is limited to capsule.

* Envelope parameters
  + **Snaps to platforms** - Whenever the object can snap to other platforms
  + **Slope limit** - Limits the collider to only climb slopes that are less steep (in degrees) than the indicated value.
  + **Step offset** - The collider will step up a stair only if it is closer to the ground than the indicated value.
  + **Skin width** - Two colliders can penetrate each other as deep as their Skin Width.

* Envelope size and position can be tweaked using the "Edit" button
  + **Center** - Collider offset in world space.
  + **Radius** - Width of the collider.
  + **Height** - Capsule Collider height.

##### Note

* Object forward direction is aligned with its Z axis. It is possible to use "Edit pivot" on welds to change its orientation.

* [![Object setup](/wikidata/images/thumb/c/c9/Ylands-Editor-Controller_2.png/85px-Ylands-Editor-Controller_2.png)](offline_stub "Object setup")

  Object setup
* [![Object axes](/wikidata/images/thumb/7/73/Ylands-Editor-Controller_3.png/120px-Ylands-Editor-Controller_3.png)](offline_stub "Object axes")

  Object axes
* [![Collision envelope](/wikidata/images/thumb/7/79/Ylands-Editor-Controller_4.png/120px-Ylands-Editor-Controller_4.png)](offline_stub "Collision envelope")

  Collision envelope

### Controller setup

Setup of Controller itself is actually simple. However it is possible to assign [**Custom controls**](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls") to a controller, enabling custom actions of those Custom Controls to be used by the Controller via [**Get key action**](Ylands_Tile_-_Controller_-_get_key_action "Ylands:Tile - Controller - get key action") instruction.

* **Custom Controls** - Target Custom Controls
* **Toggle Controls automatically** - Whenever Custom controls will be automatically enabled when object is possessed.

# Controller and possession assign

Any object eligible for possession, must have a controller assigned first. Objects with controller can be then possessed/unpossessed by any player at will.

* [**Get / Set controller**](Ylands_Tile_-_Controller_-_get-set_controller "Ylands:Tile - Controller - get-set controller") - allows to assign controller to a object.
* [**Get / Set possessed object**](Ylands_Tile_-_Controller_-_get-set_possesed_object "Ylands:Tile - Controller - get-set possesed object") - allows to posses a object.

#### Note

* It is possible to use [**None**](Ylands_Tile_-_Null_literal "Ylands:Tile - Null literal") to remove a controller or stop possession.

# Controller script

Controller scripting is using so called "local scripting", which is severally limited in comparison to "standard" scripting. These limitations are imposed by client-server prediction which ensures that controlled objects move smoothly on all clients.

### Controller variables

Member variables of the local script are of two types - states and parameters.

* **State variable**
  + Default variable type local to the script.
  + Cannot be modified or read from outside of the local script.
  + Useful for internal controller calculations (i.e. final velocity).

* **Parameter variable**
  + Must be enabled in properties when creating new variable.
  + Can be modified only from outside of the local script via [**Set parameter**](Ylands_Tile_-_Controller_-_get-set_parameter "Ylands:Tile - Controller - get-set parameter") instruction.
  + Useful for differentiating controller parameters for different possessed objects (i.e. car acceleration).

* [![variable](/wikidata/images/thumb/c/c3/Ylands-Editor-Controller_5.png/120px-Ylands-Editor-Controller_5.png)](offline_stub "variable")

  variable

### Controller instructions

The aim of controller script is to modify controlled object orientation and velocity based on player input. However it is up to the scripter to ensure how the input will be translated into the resulting object movement.

#### Player input

* [**Get primary input**](Ylands_Tile_-_Controller_-_get_primary_input "Ylands:Tile - Controller - get primary input") - Unnormalized primary horizontal and vertical input.
  + **Keyboard** - keys WSAD, value 0 or 1
  + **Gamepad** - right stick, values 0 to 1
  + **Mobile** - virtual joystick, values 0 to 1

* [**Get secondary input**](Ylands_Tile_-_Controller_-_get_secondary_input "Ylands:Tile - Controller - get secondary input") - Unnormalized secondary horizontal and vertical input.
  + **Mouse** - X/Y movement, values 0 to (theoretical) infinity
  + **Gamepad** - left stick, values 0 to 1
  + **Mobile** - X/Y screen finger movement, values 0 to (theoretical) infinity

* [**Get key action**](Ylands_Tile_-_Controller_-_get_key_action "Ylands:Tile - Controller - get key action") - Returns whenever selected Custom key action is triggered.
  + Appropriate [**Custom controls**](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls") must be linked to the Controller.

##### Note

* Gamepad is currently partially supported in Ylands.

#### Other instructions

* [**Get/Set orientation**](Ylands_Tile_-_Controller_-_is_grounded "Ylands:Tile - Controller - is grounded") - Returns whenever the object is touching ground or other object.
* [**Get/Set orientation**](Ylands_Tile_-_Controller_-_get_position "Ylands:Tile - Controller - get position")
* [**Get/set velocity**](Ylands_Tile_-_Controller_-_get-set_velocity "Ylands:Tile - Controller - get-set velocity")
* [**Get/Set orientation**](Ylands_Tile_-_Controller_-_get-set_orientation "Ylands:Tile - Controller - get-set orientation")

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), Custom controller, [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), Controller, [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Game_logic_-_Controller&oldid=350109>"

[Categories](offline_stub "Special:Categories"):

* [Game Logic](offline_stub "Category:Game Logic")
* [Ylands 1.6](offline_stub "Category:Ylands 1.6")