From Bohemia Interactive Community

(Redirected from [ArmA: Editing](index "ArmA: Editing"))  

Category: [ArmA: Armed Assault: Editing](offline_stub "Category:ArmA: Armed Assault: Editing")

**[Armed Assault](offline_stub "Category:ArmA: Armed Assault")** offers many possibilities to **add new content** to it. You can [create missions](ArmA__Mission_Editing "ArmA: Mission Editing"), [introduce new vehicles](ArmA__Addon_Editing "ArmA: Addon Editing"), enhance your missions and addons with the large [scripting](Scripting "Scripting") capabilities or create a whole new [total conversion](ArmA__Total_Conversions "ArmA: Total Conversions") - a game in the game.

Many [addon groups](ArmA__Addon_Groups "ArmA: Addon Groups") have formed and kept alive [Operation Flashpoint](offline_stub "Category:Operation Flashpoint") until the release of [Armed Assault](offline_stub "Category:ArmA: Armed Assault"). The **nearly unlimited capabilities** of addon and mission editing have brought completely different scenarios into the game than what it was originally designed for. Various mods have been created by creative members of the community.

[Armed Assault](offline_stub "Category:ArmA: Armed Assault") means to even **extend these capabilities**. There are more possibilities when [editing addons](ArmA__Addon_Editing "ArmA: Addon Editing"), many [new commands](offline_stub "Category:Armed Assault: New Scripting Commands List") for [scripting](Scripting "Scripting") and additional features for [mission editors](ArmA__Mission_Editing "ArmA: Mission Editing").

## Getting Started

* [Creating addons](ArmA__Addon_Editing "ArmA: Addon Editing")
* [Creating missions](ArmA__Mission_Editing "ArmA: Mission Editing")
* [Scripting](Scripting "Scripting")
* [Creating islands](ArmA__Terrain_Editing "ArmA: Terrain Editing")

## Backward Compatibility

Although [Armed Assault](offline_stub "Category:ArmA: Armed Assault") is largely compatible with the original [Operation Flashpoint](offline_stub "Category:Operation Flashpoint") series of games, no editing functions should be assumed to be fully compatible, unless they are specifically linked as Articles or Subcategories to this page. There are a few changes which often break existing code:

* [String](String "String") and [Code](Code "Code") are now two distinct types (see [Code](Code "Code"))

## Forward Compatibility

[Arma 2](offline_stub "Category:Arma 2") will be largely compatible with [Armed Assault](offline_stub "Category:ArmA: Armed Assault"). To make porting of content from ArmA as simple as possible, there are few important things:

* using of undefined variable in scripts (nil value) will be in Arma 2 strictly reported as an error. All variables used in any scripts must be initialized before first use

* in Arma 2 namespaces will be introduced for user scripts and variables. There are many low level reasons to do this and most of the content will be not be affected by this in any negative way. However, in order to be prepared, it is very important to separate UI related scripts and code as much as possible and not simply share global variables between UI and missions as UI namespace needs to be handled differently.

* in order to maintain smooth frame rate in real-time content, time limit for all scripts in each frame is enforced by the engine in Arma 2. Generally speaking, in case of more demanding scripts, be prepared that their result may come way later and also there probably can suffer from significant latency. It is under evaluation if and how possibly allow user scripts to change how much time they may take from the CPU in every frame.

## What's new

### Mission Editing

* Official and Community [Tools](offline_stub "Category:ArmA: Community Tools"). Eg: PBO file handling and more.

### Addon Editing

* In addition to [Textures](Textures "Textures") used before, [Materials](Materials "Materials") define lighting properties and multiple texture layers
* [Model Config](Model_Config "Model Config") based animations
* [Heads-up-displays](HUD "HUD")

### Scripting

* Precompilation - [Code](Code "Code") is now distinct type

### Terrain Editing

Terrain Surface

* [Layered Terrain Surface Representation](Layered_Terrain_Surface_Representation "Layered Terrain Surface Representation")

### AI Modification

* Each unit type can define its own [FSM](FSM "FSM") (AI logic) defining how the unit behaves when acting as a part of the formation [Armed Assault: FormationFSM](offline_stub "Armed Assault: FormationFSM (page does not exist)")

Retrieved from "<https://community.bistudio.com/wiki?title=ArmA:_Armed_Assault:_Editing&oldid=353535>"

[Category](offline_stub "Special:Categories"):

* [ArmA: Armed Assault: Editing](offline_stub "Category:ArmA: Armed Assault: Editing")