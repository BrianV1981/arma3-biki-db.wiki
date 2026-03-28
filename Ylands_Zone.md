From Bohemia Interactive Community

(Redirected from [Ylands Zone](index "Ylands Zone"))  

Category: [Game Logic Type](offline_stub "Category:Game Logic Type")

# Overview

Zones are used for defining a specific space within the map.
Common Zones:

* [**Environment**](Ylands_Game_logic_-_Environment "Ylands:Game logic - Environment")
* [**Impassable Barrier**](Ylands_Game_logic_-_Impassable_barrier "Ylands:Game logic - Impassable barrier")
* [**Play Area**](Ylands_Game_logic_-_Play_area "Ylands:Game logic - Play area")
* [**Trigger Zone**](Ylands_Game_logic_-_Trigger_zone "Ylands:Game logic - Trigger zone")

# Properties

* Zones can be grouped with other objects, but they cannot be welded.

### Position and Rotation

* Zones all have position and rotation.
* Capsules cannot be rotated by typing in angles or using the Rotate mode. It will reset back to (0,0,0) for the rotation.
* There are several ways to rotate a capsule so it is wider than tall. The zone can be grouped and the group can be rotated. Alternatively, the zone can be set to animated and a rotation animator can rotate it 90 degrees around the X or Z axis.

### Enabled

* This property controls the traditional function of the zone.
* Zones can be disabled but still be visible in-game.

### Animated

* All Zones can be animated.
* This allows changes to be made to the [position / rotation / scale](Ylands_Tile_-_Game_logic_position-rotation-scale "Ylands:Tile - Game logic position-rotation-scale") using script tiles.

### Zone shape

* The shape of the zone can be set to:
  + Block   
     [![Ylands Zone Block Example.png](/wikidata/images/thumb/3/30/Ylands_Zone_Block_Example.png/200px-Ylands_Zone_Block_Example.png)](offline_stub)
  + Capsule   
     [![Ylands Zone Capsule Example.png](/wikidata/images/thumb/9/9a/Ylands_Zone_Capsule_Example.png/200px-Ylands_Zone_Capsule_Example.png)](offline_stub)
  + Sphere   
     [![Ylands Zone Sphere Example.png](/wikidata/images/thumb/b/ba/Ylands_Zone_Sphere_Example.png/200px-Ylands_Zone_Sphere_Example.png)](offline_stub)

### Radius / Dimensions

* This changes the size of the Zone.
* For capsules, the radius must be less than (or equal to) half of the height.
* Impassable Barriers cannot be larger than 96 in any dimension.

### Visible

* Makes the Zone visible even in-game.

### Color

* Color of Zone boundaries (when visible).
* Alpha for this color determines the transparency of the Zone. An alpha value of 0 is invisible and an alpha value of 255 (or 1 using the [Color Tile](Ylands_Tile_-_Color_new "Ylands:Tile - Color new")) is no longer transparent. 55 is the default alpha value.

### Notes

* [AI Behaviour](Ylands_Game_logic_-_AI_Behavior "Ylands:Game logic - AI Behavior") can use an invisible zone for the Loiter behavior type. This zone is also not visible within the Editor.
* [Water Volume](Ylands_Game_logic_-_Water_volume "Ylands:Game logic - Water volume") does not behave like other zones, but is similar to a block zone and it can be scaled similarly.
* [Particle Effects](Ylands_Game_logic_-_Particle_effect "Ylands:Game logic - Particle effect") can also be scaled similarly.

# Related Game Logic

* The Game Logics with zones can be stored and recalled with a [Game Logic Template](Ylands_Game_logic_-_Game_logic_template "Ylands:Game logic - Game logic template").
* Zones can be animated using [Position Animators](Ylands_Game_logic_-_Animator_position "Ylands:Game logic - Animator position"), [Rotation Animators](Ylands_Game_logic_-_Animator_rotation "Ylands:Game logic - Animator rotation"), and [Paths](Ylands_Game_logic_-_Path "Ylands:Game logic - Path").
* Multiple Zones can be labelled with a [Game Logic Label](Ylands_Game_logic_-_Logic_label "Ylands:Game logic - Logic label"). This can be useful when changing the properties of many Zones at the same time, or specifying a subset of the Zones.

# Related Instructions

* [Get / Set Enabled](Ylands_Tile_-_Game_logic_enabled "Ylands:Tile - Game logic enabled")
* [Get / Set Position, Rotation, or Scale](Ylands_Tile_-_Game_logic_position-rotation-scale "Ylands:Tile - Game logic position-rotation-scale")
* [Get / Set Visible Zone base](Ylands_Tile_-_Get-Set_zone_visible "Ylands:Tile - Get-Set zone visible")
* [Get / Set Color Zone base](Ylands_Tile_-_Get-Set_zone_color "Ylands:Tile - Get-Set zone color")

Retrieved from "<https://community.bistudio.com/wiki?title=Ylands:Zone&oldid=332414>"

[Category](offline_stub "Special:Categories"):

* [Game Logic Type](offline_stub "Category:Game Logic Type")