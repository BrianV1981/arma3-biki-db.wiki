From Bohemia Interactive Community

(Redirected from [Ylands Actors](index "Ylands Actors"))  

Category: [Entity Tools](offline_stub "Category:Entity Tools")

# Overview

Unlike Entities, Actors can use [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior") to seem alive. There are 4 categories of Actors:

* NPCs
* Animals
* Mutants
* Monsters

### Properties

* Like Entities, Actors have **Position**, **Rotation**, **HP**, and **Interactions**. They can be placed in a **Group**. Like Unique Entities, Actors can have **Placed Particles**.
* Unlike Entities, they cannot have a **Stack Value**, cannot be set to **Pickable**, cannot be set as **Animated**, nor put in a **Weld**. All Actors can have **AI Behaviour**. They can have a **Description** which appears below the Actor's name and a **Health Bar** or **Text** above their heads.
* Animals, Mutants, and Monsters have **Color**, **Damage** and **Resistances** sections. The drops for these can be removed by unchecking "Destroyed Entities in World Drop Items" in the Game Settings.
* Animals and Mutants can be Domesticated and their **Default Domestication Level** can be set.
* Only NPCs can have an editable **Appearance**, **Equipment** and **Inventory**. There is also an option to **Drop Items on Death**. Their **Default Interaction** is [Trading](Ylands_Trade "Ylands:Trade") unless it is [removed using scripting](Ylands_Tile_-_Can_character_trade "Ylands:Tile - Can character trade") or [overwritten with a custom interaction](Ylands_Tile_-_Set_entity_interactions "Ylands:Tile - Set entity interactions").

# Related Game Logic

* [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior")

# Actor Events

All actors have some unique [Event Tiles](Ylands_Tile_category_-_Events "Ylands:Tile category - Events"):

* [On Damage Received/On Do Damage](Ylands_Tile_-_On_Damage_Entity_Event "Ylands:Tile - On Damage Entity Event")
* [On Kill/On Was Killed](Ylands_Tile_-_On_Kill_Entity_Event "Ylands:Tile - On Kill Entity Event")
* [On Custom Interaction](Ylands_Tile_-_On_Interact_Event "Ylands:Tile - On Interact Event")
* [On Color Change](Ylands_Tile_-_On_Paint_Event "Ylands:Tile - On Paint Event")
* [On Color Revert](Ylands_Tile_-_On_Revert_Color_Event "Ylands:Tile - On Revert Color Event")

Animals, Mutants, and Monsters:

* [On Attack](Ylands_Tile_-_On_NPC_attack "Ylands:Tile - On NPC attack")

Animals and Mutants:

* [On Feed Animal](Ylands_Tile_-_On_Feed_Animal_Event "Ylands:Tile - On Feed Animal Event")
* [On Mount/On Dismount](Ylands_Tile_-_On_Mount-Dismount_Entity_Event "Ylands:Tile - On Mount-Dismount Entity Event")

NPCs:

* [On Trade](Ylands_Tile_-_On_Trade_Entity_Event "Ylands:Tile - On Trade Entity Event")

# Related Instructions

Most of the [Script Tiles](Ylands_Script_tiles_list "Ylands:Script tiles list") relating to entities (See the full list [here](Ylands_Tile_category_-_Entities "Ylands:Tile category - Entities")) can be used on Actors, but there are some script tiles that are more relevant:

* [Get AI Behaviour/Set AI Behaviour](Ylands_Tile_-_AI_-_Get-set_entity "Ylands:Tile - AI - Get-set entity")
* [Get Health Bar Visibility/Set Health Bar Visibility](Ylands_Tile_-_Get-Set_healthbar_visibility "Ylands:Tile - Get-Set healthbar visibility")

For Animals and Mutants:

* [Domestication](Ylands_Tile_-_Get-set_domestication_level "Ylands:Tile - Get-set domestication level")
* [Animal Owner](Ylands_Tile_-_Get-set_animal_owner "Ylands:Tile - Get-set animal owner")
* [Character Controlled Entity](Ylands_Tile_-_Character_controlled_entity "Ylands:Tile - Character controlled entity")

For NPCs:

* [Get Character Inventory](Ylands_Tile_-_Character_inventory "Ylands:Tile - Character inventory")
* [Get Character Equipment](Ylands_Tile_-_Character_equipment "Ylands:Tile - Character equipment")
* [Can Character Trade](Ylands_Tile_-_Can_character_trade "Ylands:Tile - Can character trade")
* [Play Emote](Ylands_Tile_-_Play_emote "Ylands:Tile - Play emote")

### Notes

* Although Actors cannot be animated or use script tiles related to animation, such as [Aim](Ylands_Tile_-_Aim_to_object "Ylands:Tile - Aim to object") or [Follow](Ylands_Tile_-_Follow_object "Ylands:Tile - Follow object"), they can be moved and rotated with [Set Position and Set Rotation](Ylands_Tile_-_Entity_position-rotation "Ylands:Tile - Entity position-rotation") or [Transform Position and Transform Rotation](Ylands_Tile_-_Transform_position-rotation "Ylands:Tile - Transform position-rotation").
* [Set Position](Ylands_Tile_-_Entity_position-rotation "Ylands:Tile - Entity position-rotation") followed by [Set AI Behaviour](Ylands_Tile_-_AI_-_Get-set_entity "Ylands:Tile - AI - Get-set entity") to Stand will usually make the NPC walk to the correct position and the other Actors will teleport to that position. If the AI is set to stand before the position is set, the Actor will teleport to the set position and then walk back to the original location they were when the AI behaviour was changed to Stand. This can be fixed by using a separate AI Behaviour Game Logic set to Stand.

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Actors&oldid=332423>"

[Category](offline_stub "Special:Categories"):

* [Entity Tools](offline_stub "Category:Entity Tools")