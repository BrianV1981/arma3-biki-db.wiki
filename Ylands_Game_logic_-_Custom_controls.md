From Bohemia Interactive Community

(Redirected from [Ylands Game logic - Custom controls](index "Ylands Game logic - Custom controls"))  

Categories: [Game Logic](offline_stub "Category:Game Logic")[Ylands 1.4](offline_stub "Category:Ylands 1.4")

# Overview

Custom controls allows the user to customize the controls (i.e key bindings) of a custom game.

* Custom controls allow to disable any of the **default actions**.
* Custom controls allow to define **custom triggers** and **custom actions**.
* Custom controls can be stacked over each other.
* Custom controls can be shared via compositions.

[![Ylands-Editor-CC-scheme.png](/wikidata/images/thumb/b/b1/Ylands-Editor-CC-scheme.png/600px-Ylands-Editor-CC-scheme.png)](offline_stub)

### Triggers

Each time player uses any kind of Human Interface Device (keyboard, mouse or mobile device) a trigger is fired. There are two types of triggers - custom and default triggers.

* **Default triggers** - are default user controls (as defined in game options) which trigger **default game actions**.

* **Custom triggers** - are custom user controls defined only for the purpose of current Custom game, but alone they will do nothing.

### Actions

When a trigger is fired (default or custom), in order to take effect a corresponding action has to be fired to actually make any impact on the game.

* **Default actions** - are the actual default user actions embedded in the game, such as firing a weapon or driving a car.
  + Can be disabled using the Custom Controls Manager.

* **Custom actions** - are actions defined by Game creator.
  + Custom action can use both **default** or **custom** **triggers** to be instigated.
  + In order to have any effect, each custom action has to be scripted via [**Event Listener**](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener").

### Properties

* **Active for new player** - whenever the Controls are active for the player from start.

# Custom Controls

When placed to scene, **Custom Controls** can be edited by clicking the **Edit controls** button found in selection properties panel.

[![Ylands-Editor-CC-overview.png](/wikidata/images/thumb/1/17/Ylands-Editor-CC-overview.png/600px-Ylands-Editor-CC-overview.png)](offline_stub)

## Default actions + Context

List of default actions. When "Filter by selected context" is checked, all the actions will be filtered according to the selected **Context**. In order to disable any default action, just simply un-check the checkbox next to the name of that action.

### Context

Context is a category of controls related to specific control mode, for example when sailing a ship or riding a horse. When selecting a context from drop-down menu, the preview in the middle will change accordingly. Preview allows to check the controls layout and verify whether the control elements are not obstructing each other (mobile only).

## Custom triggers + Custom actions

Both custom triggers and custom action can be defined in corresponding tabs.

### Adding Custom Trigger

[![](/wikidata/images/thumb/0/0f/Ylands-Editor-CC-addbutton.png/300px-Ylands-Editor-CC-addbutton.png)](offline_stub)

Trigger properties

It is possible to add new trigger by simply pressing the + button at the end of the trigger list. Any trigger can be then edited by using the properties panel found at the other side of the screen. It is necesarry to define the controls for both PC and mobile. PC is supporting keyboard and mouse. Mobile on other hand does not have these and has to have all the control elements present on the screen in form of buttons.

* **Name** - name of the custom trigger.

* **PC properties**
  + Default key - the key used for this trigger on PC.

* **Mobile properties**
  + Button position - position of the button on mobile device.
  + Sprite - image used for the button.
  + Button text - or text, if no image is used.
  + Button background - background color.
  + Button foreground - foreground color.

### Adding Custom Action

[![](/wikidata/images/thumb/d/dd/Ylands-Editor-CC-addaction.png/300px-Ylands-Editor-CC-addaction.png)](offline_stub)

Action properties

Actions are managed in same manner as custom triggers. However actions does not have to be always active and can be enabled or disabled via scripting.

* **Active** - determines whether the action is active (available) by default.
  + Actions can be enabled / disabled via Visual Scripting using the Get / Set Custom Action instruction.

* **Name** - name of the action.
* **ID** - internal identifier, used in scripting.
* **Trigger type** - haptic requirements of the action.
* **Trigger** - allows to select a trigger from the list.
  + Default - available default triggers.
  + Custom - all the custom triggers.

* **PC**
  + Show hint - whether to show the hint on players HUD in game.
  + Hint - hint text.

**Mobile**

* + Hint - text under the button.

# Scripting Custom Controls

**Custom Actions** can be scripted either directly in Custom Controls game logic or via [**Event Listener**](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener").

* Custom Controls can be a activated using [**Set Custom Controls Active**](Ylands_Tile_-_Get-Set_Custom_Controls_active "Ylands:Tile - Get-Set Custom Controls active")
* Active Custom Controls stack on top of each other.
  + Any number of Custom Controls can be enabled (individually for each player).
  + Default action is disabled if it is disabled at least in one of the active Custom controls.

### Custom controls

Each Custom Action will be represented by corresponding event in the Visual Scripting. Or it is possible to use generic *On Custom Action'* event and parse the key by its corresponding Action **Action ID**.

### Event listener

[![](/wikidata/images/thumb/4/42/Ylands-Editor-CC-eventScript.png/300px-Ylands-Editor-CC-eventScript.png)](offline_stub)

Scripting

To scripting custom actions from [**Event Listener**](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), set it to listen to **Player Action** event **On Custom Key Action**. Corresponding Event will be then available in Visual Scripting and can be used. To distinguish between different Custom Actions, **Action ID** event parameter can be used. This parameter is corresponding with **ID** defined via Controls Manager and it is passed along while the Custom Action is triggered.

### Instructions

Both Default nad Custom Actions can be enabled or disabled in runtime via Visual Scripting.

* [**Get / Set Custom Controls Active**](Ylands_Tile_-_Get-Set_Custom_Controls_active "Ylands:Tile - Get-Set Custom Controls active")
* [**Enable Custom Key Action**](Ylands_Tile_-_Enable_Custom_Key_Action "Ylands:Tile - Enable Custom Key Action")
* [**Enable Default Key Action**](Ylands_Tile_-_Enable_Default_Key_Action "Ylands:Tile - Enable Default Key Action")

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), [Custom UI](Ylands_Custom_UI_-_Edit_layout "Ylands:Custom UI - Edit layout"), [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), Custom controls, [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), Custom Controls, [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Game_logic_-_Custom_controls&oldid=350089>"

[Categories](offline_stub "Special:Categories"):

* [Game Logic](offline_stub "Category:Game Logic")
* [Ylands 1.4](offline_stub "Category:Ylands 1.4")