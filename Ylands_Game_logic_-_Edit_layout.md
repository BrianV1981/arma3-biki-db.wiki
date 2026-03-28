From Bohemia Interactive Community

(Redirected from [Ylands Game logic - Edit layout](index "Ylands Game logic - Edit layout"))  

Category: [Editor: How To](offline_stub "Category:Editor: How To")

# Overview

Edit Layout GUI allows the player to design their own **[Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window")** or **[Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD")** game logics.

[![](/wikidata/images/thumb/c/c1/Ylands-Editor-edit_layout-overview.jpg/720px-Ylands-Editor-edit_layout-overview.jpg)](offline_stub)

Edit Layout overview

# Layout widgets

Layout widgets can be added and stacked on each other (with top widget in the list being on the bottom layer) or organized in a parent-child manner by dragging and dropping one widget on top of the other. The player can create multiple levels of widgets this way. Child widget's position and rotation are relative to it's parent in layout editor as well as in scripting.

* [![Parent-child structure example](/wikidata/images/thumb/1/1a/Ylands-Editor-CustomUI-widgetlist.png/120px-Ylands-Editor-CustomUI-widgetlist.png)](offline_stub "Parent-child structure example")

  Parent-child structure example
* [![Widget list drag-and-drop reorder example](/wikidata/images/thumb/6/6e/Ylands-Editor-CustomUI-widgetsdnd.png/120px-Ylands-Editor-CustomUI-widgetsdnd.png)](offline_stub "Widget list drag-and-drop reorder example")

  Widget list drag-and-drop reorder example

## Transform properties

Apart from manually setting the **position**, **size** and **rotation** of a widget, the player can also choose from preset alignment and resize models by clicking on the **Align & Stretch** icon.

These options, arranged as pictured, allow the player to anchor the widget in the position or stretch it to size relative to it's parent. This way, even when (for example, through scripting) the player changes the size of the parent widget, it's child will automatically adjust according to the transform options.

* [![Transform options](/wikidata/images/thumb/4/43/Ylands-Editor-transform-tools.jpg/120px-Ylands-Editor-transform-tools.jpg)](offline_stub "Transform options")

  Transform options

## Widget types

### Empty

Works primarily as a border for other widgets. It is by itself not visible to the player.

### Image

Add an image to the layout canvas. This can be either one of the default shapes or an imported image via **Image Library** game logic.

* **Image properties**
  + **Image** - select an available image from the list
  + **Native size** - set the original size of the image
  + **Color** - set color of the image from the color palette
  + **Type** - select the fill type of the image area.
    - Simple - stretches the image over the entire image area.
    - Sliced - preserves the original aspect of the border areas of the image if applicable.
    - Tiled - fills the image area with tiles made of the original sized image
    - Filled - the player can define how much of the image is shown in the image area with the value in a range of 0-1. The player may utilize this in creation of, for example, custom loading and health bars.

### Text

* **Text properties**
  + **Align horizontal** - select whether the text should be aligned in the left, center or right of the text area
  + **Align vertical** - select whether the text should be aligned in the top, center or bottom of the text area
  + **Size** - size of the text
  + **Color** - color of the text
  + **Text** - text to be displayed in the text area

### Button

Custom Window game logic only.

* **Button properties**
  + **Image** - select the shape of the button from the list
  + **Color normal** - select the color and alpha of the button in normal state
  + **Color highlighted** - select the color and alpha of the button when on-hover
  + **Color pressed** - select the color and alpha of the button while pressed down
  + **Color disabled** - select the color and alpha of the button in the disabled state
  + **Event data** - script data for the parameter of the event tile **On Button Clicked**

### Input

Custom Window game logic only.

* + **Color normal** - select the color and alpha of the input widget in normal state
  + **Color highlighted** - select the color and alpha of the input widget when on-hover
  + **Color pressed** - select the color and alpha of the input widget while pressed down
  + **Color disabled** - select the color and alpha of the input widget in the disabled state
  + **Input text** - text used as the input. Can be set in the layout editor as a default answer and later changed by the player on interaction
  + **Placeholder text** - text displayed while the Input text is empty

# See also

For details on use in regards to either **Custom HUD** or **Custom Window**, please check their respective Wiki pages:

* [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD")
* [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window")

---

| [Ylands](offline_stub "Category:Ylands") - [Editor](Ylands_Editor "Ylands:Editor") | |
| --- | --- |
| [Editor](offline_stub "Category:Editor: How To") | [Animated objects](Ylands_Animated_objects "Ylands:Animated objects"), Custom UI, [Entity welding](Ylands_Entity_welding "Ylands:Entity welding"), [Game export](Ylands_Game_export "Ylands:Game export"), [Game ID](Ylands_Change_Game_ID "Ylands:Change Game ID"), [Monetization](Ylands_Monetization_description "Ylands:Monetization description"), [MIDI music](Ylands_MIDI_track "Ylands:MIDI track"), [Optimizations](Ylands_Best_practices "Ylands:Best practices"), [Common Problems](Ylands_Common_problems_FAQ "Ylands:Common problems FAQ"), [FAQ](Ylands_Editor_FAQ "Ylands:Editor FAQ") |
| [Script](offline_stub "Category:Script: How To") | [Introduction](Ylands_Visual_scripting_introduction "Ylands:Visual scripting introduction"), [Conventions](Ylands_Script_conventions "Ylands:Script conventions"), [Client script](Ylands_Client_Script "Ylands:Client Script"), [Text scripting](Ylands_Text_scripting_introduction "Ylands:Text scripting introduction"), [Custom controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Storage Data](Ylands_Persistent_Storage "Ylands:Persistent Storage"), [Game set](Ylands_Game_set "Ylands:Game set"), [Leaderboards](Ylands_Leaderboards "Ylands:Leaderboards"), [Matchmaking](Ylands_Matchmaking "Ylands:Matchmaking"), [Map markers](Ylands_Map_markers "Ylands:Map markers") |
| [Game logic](offline_stub "Category:Game Logic") | [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior"), [Ask Player](Ylands_Game_logic_-_Ask_Player "Ylands:Game logic - Ask Player"), [Controller](Ylands_Game_logic_-_Controller "Ylands:Game logic - Controller"), [Custom Camera](Ylands_Game_logic_-_Custom_Camera "Ylands:Game logic - Custom Camera"), [Custom Controls](Ylands_Game_logic_-_Custom_controls "Ylands:Game logic - Custom controls"), [Custom HUD](Ylands_Game_logic_-_Custom_HUD "Ylands:Game logic - Custom HUD"), [Custom Window](Ylands_Game_logic_-_Custom_window "Ylands:Game logic - Custom window"), [Data Set](Ylands_Game_logic_-_Data_set "Ylands:Game logic - Data set"), [Dialogue](Ylands_Game_logic_-_Dialogue "Ylands:Game logic - Dialogue"), [Entity Label](Ylands_Game_logic_-_Entity_label "Ylands:Game logic - Entity label"), [Entity Storage](Ylands_Game_logic_-_Entity_storage "Ylands:Game logic - Entity storage"), [Entity Template](Ylands_Game_logic_-_Entity_template "Ylands:Game logic - Entity template"), [Environment](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment"), [Event Listener](Ylands_Game_logic_-_Event_listener "Ylands:Game logic - Event listener"), [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"), [Game Logic Storage](Ylands_Game_logic_-_Game_logic_storage "Ylands:Game logic - Game logic storage"), [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template"), [Global Storage](Ylands_Game_logic_-_Global_storage "Ylands:Game logic - Global storage"), [Group Template](Ylands_Game_logic_-_Group_template "Ylands:Game logic - Group template"), [Image Library](Ylands_Game_logic_-_Custom_Image_Library "Ylands:Game logic - Custom Image Library"), [Impassable Barrier](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier"), [Light](Ylands_Game_logic_-_Light "Ylands:Game logic - Light"), [Melee Attack Effect](Ylands_Game_logic_-_Melee_attack_effect "Ylands:Game logic - Melee attack effect"), [Particle Effect](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect"), [Particle Template](Ylands_Game_logic_-_Particle_template "Ylands:Game logic - Particle template"), [Path](Ylands_Game_logic_-_Path "Ylands:Game logic - Path"), [Play Area](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area"), [Player Role](Ylands_Game_logic_-_Player_role "Ylands:Game logic - Player role"), [Player Team](Ylands_Game_logic_-_Player_team "Ylands:Game logic - Player team"), [Position Animator](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Post Process](Ylands_Game_logic_-_Custom_Post_Process "Ylands:Game logic - Custom Post Process"), [Reference Point](Ylands_Game_logic_-_Reference_point "Ylands:Game logic - Reference point"), [Resource](Ylands_Game_logic_-_Resource "Ylands:Game logic - Resource"), [Rotation Animator](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), [Script Module](Ylands_Game_logic_-_Script_Module "Ylands:Game logic - Script Module"), [Skill](Ylands_Game_logic_-_Skill "Ylands:Game logic - Skill"), [Sound Effect](Ylands_Game_logic_-_Sound_effect "Ylands:Game logic - Sound effect"), [Spawn Point](Ylands_Game_logic_-_Spawn_point "Ylands:Game logic - Spawn point"), [Time Trigger](Ylands_Game_logic_-_Time_trigger "Ylands:Game logic - Time trigger"), [Transaction](Ylands_Game_logic_-_Transaction "Ylands:Game logic - Transaction"), [Trigger Zone](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone"), [Voice Chat Channel](Ylands_Game_logic_-_Voice_Chat_Channel "Ylands:Game logic - Voice Chat Channel"), [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") |
| [Script tiles](offline_stub "Category:Instructions") | [Game](Ylands_Tile_Category_-_Game "Ylands:Tile Category - Game"), [Entities](Ylands_Tile_Category_-_Entities "Ylands:Tile Category - Entities"), [Game Logic](Ylands_Tile_Category_-_Game_Logic "Ylands:Tile Category - Game Logic"), [Logic](Ylands_Tile_Category_-_Logic "Ylands:Tile Category - Logic"), [Loops](Ylands_Tile_Category_-_Loops "Ylands:Tile Category - Loops"), [Instructions](Ylands_Tile_Category_-_Instructions "Ylands:Tile Category - Instructions"), [Number](Ylands_Tile_Category_-_Number "Ylands:Tile Category - Number"), [Vector](Ylands_Tile_Category_-_Vector "Ylands:Tile Category - Vector"), [Color](Ylands_Tile_Category_-_Color "Ylands:Tile Category - Color"), [String](Ylands_Tile_Category_-_String "Ylands:Tile Category - String"), [Array](Ylands_Tile_Category_-_Array "Ylands:Tile Category - Array") |
| [Misc](offline_stub "Category:Ylands: How To") | [WIKI FAQ](Ylands_WIKI_FAQ "Ylands:WIKI FAQ") |

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Custom_UI_-_Edit_layout&oldid=332426>"

[Category](offline_stub "Special:Categories"):

* [Editor: How To](offline_stub "Category:Editor: How To")