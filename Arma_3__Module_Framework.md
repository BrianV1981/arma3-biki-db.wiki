From Bohemia Interactive Community

(Redirected from [Arma 3: Module Framework](index "Arma 3: Module Framework"))  

Categories: [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")[Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")

This page can be considered a hub when it comes to Modules.
Here you will find everything you need to know when it comes to creating modules, available modules in Arma 3 and existing module documentation.

## General Information

* Modules are executed before initServer.sqf, initPlayerLocal.sqf and initPlayerServer.sqf (See [Initialisation Order](Initialisation_Order "Initialisation Order"))
* Modules are very easy to set up, even for unexperienced users
* They can easily be used to create mission templates

## Create a Module by Script

A module can be created using [createUnit](createUnit "createUnit") (do **not** use [createVehicle](createVehicle "createVehicle") or [createAgent](createAgent "createAgent")). Same as normal units, a [Group](Group "Group") must be created first.  
Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.86") [1.86](offline_stub "Category:Introduced with Arma 3 version 1.86") the variable [BIS_fnc_initModules](BIS_fnc_initModules "BIS fnc initModules")_disableAutoActivation must be set to [false](false "false") in its init to allow its init code to run.

**Example:**

<private> _moduleGroup [=](a___b) <createGroup> <sideLogic>;
"ModuleSmokeWhite_F" <createUnit> [
<getPosATL> <player>,
_moduleGroup,
"this setVariable ['BIS_fnc_initModules_disableAutoActivation', false, true];"
];

## Creating a Module

Arma 3 introduces a module framework which aims to simplify the configuration of modules and the way their functions are executed (Globally,[JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting"))

### Create a Module Addon

* Make a folder named *TAG_addonName* a create a *config.cpp* file in it.
* Inside, declare a CfgPatches class with your addon and its modules (in the *units* array). Without this, the game would not recognise the addon.
* Make sure the addon and all objects start with your tag, e.g. TAG_.

**Example**

```
class CfgPatches
{
	class TAG_addonName
	{
		units[] = { "TAG_ModuleNuke" };
		requiredVersion = 1.0;
		requiredAddons[] = { "A3_Modules_F" };
	};
};
```

### Module Category

* Modules are placed into basic categories which makes finding a desired module easier.

You can use on of the existing categories *(See table to the right)* or create your own category (see example below).

| class | displayName |
| --- | --- |
| *Effects* | Effects |
| *Events* | Events |
| *Modes* | Gameplay Modes |
| *GroupModifiers* | Group Modifiers |
| *Intel* | Intel |
| *NO_CATEGORY* | Misc |
| *Multiplayer* | Multiplayer |
| *ObjectModifiers* | Object Modifiers |
| *Sites* | Sites |
| *StrategicMap* | Strategic |
| *Supports* | Supports |

**Example**

```
class CfgFactionClasses
{
	class NO_CATEGORY;
	class TAG_explosions: NO_CATEGORY
	{
		displayName = "Explosions";
	};
};
```

### Creating the Module Config

* All in-game objects (soldiers, vehicles, buildings, logics, modules, ...) are defined in *CfgVehicles* class.
* **All modules must inherit from Module_F** parent class, either directly or through some additional sub-parent.
* Modules functions are by default **not** executed when in [Eden Editor](offline_stub "Category:Eden Editor") workspace. It can be enabled using **is3DEN** property, but that will also change format of function params.

**Example:**
Show text

```
class CfgVehicles
{
	class Logic;
	class Module_F : Logic
	{
		class AttributesBase
		{
			class Default;
			class Edit;					// Default edit box (i.e. text input field)
			class Combo;				// Default combo box (i.e. drop-down menu)
			class Checkbox;				// Default checkbox (returned value is Boolean)
			class CheckboxNumber;		// Default checkbox (returned value is Number)
			class ModuleDescription;	// Module description
			class Units;				// Selection of units on which the module is applied
		};

		// Description base classes (for more information see below):
		class ModuleDescription
		{
			class AnyBrain;
		};
	};

	class TAG_Module_Nuke : Module_F
	{
		// Standard object definitions:
		scope = 2;										// Editor visibility; 2 will show it in the menu, 1 will hide it.
		scopeCurator = 2;								// Zeus visibility
		displayName = "Nuclear Explosion";				// Name displayed in the menu
		icon = "\TAG_addonName\data\icon_Nuke_ca.paa";	// Map icon. Delete this entry to use the default icon.
		category = "Effects";

		function = "TAG_fnc_moduleNuke";	// Name of function triggered once conditions are met
		functionPriority = 1;				// Execution priority, modules with lower number are executed first. 0 is used when the attribute is undefined
		isGlobal = 1;						// 0 for server only execution, 1 for global execution, 2 for persistent global execution
		isTriggerActivated = 1;				// 1 for module waiting until all synced triggers are activated
		isDisposable = 1;					// 1 if modules is to be disabled once it is activated (i.e. repeated trigger activation will not work)
		is3DEN = 1;							// 1 to run init function in Eden Editor as well
		curatorCanAttach = 1;				// 1 to allow Zeus to attach the module to an entity
		curatorInfoType = "RscDisplayAttributeModuleNuke"; // Menu displayed when the module is placed or double-clicked on by Zeus

		// 3DEN Attributes Menu Options
		canSetArea = 1;						// Allows for setting the area values in the Attributes menu in 3DEN
		canSetAreaShape = 1;				// Allows for setting "Rectangle" or "Ellipse" in Attributes menu in 3DEN
		canSetAreaHeight = 1;				// Allows for setting height or Z value in Attributes menu in 3DEN
		class AttributeValues
		{
			// This section allows you to set the default values for the attributes menu in 3DEN
			size3[] = { 100, 100, -1 };		// 3D size (x-axis radius, y-axis radius, z-axis radius)
			isRectangle = 0;				// Sets if the default shape should be a rectangle or ellipse
		};

		// Module attributes (uses https://community.bistudio.com/wiki/Eden_Editor:_Configuring_Attributes#Entity_Specific):
		class Attributes : AttributesBase
		{
			// Arguments shared by specific module type (have to be mentioned in order to be present):
			class Units : Units
			{
				property = "TAG_Module_Nuke_Units";
			};

			// Module-specific arguments:
			class Yield : Combo
			{
				property = "TAG_Module_Nuke_Yield";				// Unique property (use "<tag>_<moduleClass>_<attributeClass>" format to ensure that the name is unique)
				displayName = "Nuclear weapon yield";			// Argument label
				tooltip = "How strong will the explosion be";	// Tooltip description
				typeName = "NUMBER";							// Value type, can be "NUMBER", "STRING" or "BOOL"
				defaultValue = "50";							// Default attribute value. Warning: this is an expression, and its returned value will be used (50 in this case).

				// Listbox items
				class Values
				{
					class 50Mt	{ name = "50 megatons";	value = 50; };
					class 100Mt	{ name = "100 megatons"; value = 100; };
				};
			};

			class Name : Edit
			{
				displayName = "Name";
				tooltip = "Name of the nuclear device";
				property = "TAG_Module_Nuke_Name";
				// Default text for the input box:
				defaultValue = """Tsar Bomba"""; // Because this is an expression, one must have a string within a string to return a string
			};

			class ModuleDescription : ModuleDescription {}; // Module description should be shown last
		};

		// Module description (must inherit from base class, otherwise pre-defined entities won't be available)
		class ModuleDescription : ModuleDescription
		{
			description = "Short module description";	// Short description, will be formatted as structured text
			sync[] = { "LocationArea_F" };				// Array of synced entities (can contain base classes)

			class LocationArea_F
			{
				description[] = { // Multi-line descriptions are supported
					"First line",
					"Second line"
				};
				position = 1;	// Position is taken into effect
				direction = 1;	// Direction is taken into effect
				optional = 1;	// Synced entity is optional
				duplicate = 1;	// Multiple entities of this type can be synced
				synced[] = { "BluforUnit", "AnyBrain" };	// Pre-defined entities like "AnyBrain" can be used (see the table below)
			};

			class BluforUnit
			{
				description = "Short description";
				displayName = "Any BLUFOR unit";	// Custom name
				icon = "iconMan";					// Custom icon (can be file path or CfgVehicleIcons entry)
				side = 1;							// Custom side (determines icon color)
			};
		};
	};
};
```

[↑ Back to spoiler's top](#bikisp69c190dc03fcd)

[![](/wikidata/images/thumb/3/3c/A3_modules_info.jpg/230px-A3_modules_info.jpg)](offline_stub)

[2D Editor](2D_Editor "2D Editor"): The description is available after clicking on "Show Info" button when editing the module

[![](/wikidata/images/thumb/d/d8/A3_3den_ModuleDescription.jpg/230px-A3_3den_ModuleDescription.jpg)](offline_stub)

[Eden Editor](offline_stub "Category:Eden Editor"): The description is available after opening the modules' attributes window

Pre-defined sync preview entities can be:

| Class | Descripton |
| --- | --- |
| *Anything* | Any object - persons, vehicles, static objects, etc. |
| *AnyPerson* | Any person. Not vehicles or static objects. |
| *AnyVehicle* | Any vehicle. No persons or static objects. |
| *GroupModifiers* | Group Modifiers |
| *AnyStaticObject* | Any static object. Not persons or vehicles. |
| *AnyBrain* | Any AI or player. Not empty objects |
| *AnyAI* | Any AI unit. Not players or empty objects |
| *AnyPlayer* | Any player. Not AI units or empty objects |
| *EmptyDetector* | Any trigger |

### Configuring the Module Function

* Place  *class CfgFunctions* to *config.cpp*. See [Arma 3: Functions Library](Arma_3__Functions_Library "Arma 3: Functions Library") for more info about functions configuration.

**Example**  
Show text

```
class CfgFunctions
{
	class TAG
	{
		class Effects
		{
			file = "\TAG_addonName\functions";
			class moduleNuke {};
		};
	};
};
```

### Writing the Module Function

* Create the *functions* folder within the addon folder and place *.sqf or *.fsm files there.
* Example: *\TAG_addonName\functions\fn_moduleNuke.sqf*
* Input parameters differ based on value of *is3DEN* property.

**Default Example** (is3DEN = 0)  
Show text

<params> [
["_logic", <objNull>, [<objNull>]], // Argument 0 is module logic
["_units", [], [[]]], // Argument 1 is a list of affected units (affected by value selected in the 'class Units' argument))
["_activated", <true>, [<true>]] // True when the module was activated, false when it is deactivated (i.e., synced triggers are no longer active)
];
// Module specific behavior. Function can extract arguments from logic and use them.
<if> (_activated) <then>
{
// Attribute values are saved in module's object space under their class names
<private> _bombYield [=](a___b) _logic <getVariable> ["Yield", -1]; // (as per the previous example, but you can define your own)
<hint> <format> ["Bomb yield is: %1", _bombYield]; // will display the bomb yield, once the game is started
};
// Module function is executed by spawn command, so returned value is not necessary, but it is good practice.
<true>;

**Example Eden Editor** (is3DEN = 1)  
Show text

When **is3DEN = 1** is set in module config, different, more detailed params are passed to the function.

<params> [
["_mode", "", [""]],
["_input", [], [[]]]
];
<switch> _mode <do>
{
// Default object init
<case> "init"[:](a___b)
{
_input <params> [
["_logic", <objNull>, [<objNull>]], // Module logic
["_isActivated", <true>, [<true>]], // True when the module was activated, false when it is deactivated
["_isCuratorPlaced", <false>, [<true>]] // True if the module was placed by Zeus
];
// ... code here...
};
// When some attributes were changed (including position and rotation)
// Fires when module is initially placed in 3DEN
<case> "attributesChanged3DEN"[:](a___b) {
_input <params> [
["_logic", <objNull>, [<objNull>]]
];
// ... code here...
};
// When added to the world (e.g., after undoing and redoing creation)
<case> "registeredToWorld3DEN"[:](a___b) {
_input <params> [
["_logic", <objNull>, [<objNull>]]
];
// ... code here...
};
// When removed from the world (i.e., by deletion or undoing creation)
<case> "unregisteredFromWorld3DEN"[:](a___b) {
_input <params> [
["_logic", <objNull>, [<objNull>]]
];
// ... code here...
};
// When connection to object changes (i.e., new one is added or existing one removed)
<case> "connectionChanged3DEN"[:](a___b) {
_input <params> [
["_logic", <objNull>, [<objNull>]]
];
// ... code here...
};
// When object is being dragged
<case> "dragged3DEN"[:](a___b) {
_input <params> [
["_logic", <objNull>, [<objNull>]]
];
// ...code here...
};
};
<true>;

[↑ Back to spoiler's top](#bikisp69c190dc36ba5)

⚠

Zeus place-able modules are local to the client that placed the module.

## Module Properties

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

If you use the [Eden Editor](offline_stub "Category:Eden Editor") please visit [Eden Editor: System](Eden_Editor__System "Eden Editor: System").

| Property Name | Description |
| --- | --- |
| *Name* | The name of a module can be used to refer to the object in script code. Like all variable names, the name must not contain any spaces or reserved characters. You should try to make it something meaningful and avoid conflicts. Note that if a variable exists with an identical name, no warning will be given and the name will refer to the variable first, rather than the named unit. If you copy and paste a named entity, the duplicate will be automatically have an underscore and number appended to it is name to avoid conflicts. |
| *Initialization* | Any [script](Scripting "Scripting") code placed in this box will be executed as the mission begins. Script code is extremely powerful and useful - it allows you to create many effects and change aspects of the mission that would not be possible using only the graphical interface of the mission editor. For example, to make a soldier begin the mission unarmed, add "[removeAllWeapons](removeAllWeapons "removeAllWeapons") [this](Magic_Variables#this_2 "Magic Variables")" (without the quotation marks) to it is initialization string. Any [expressions](Expression "Expression") in the initialization field must return [nothing](Nothing "Nothing"), or an error message will prevent the unit dialogue from closing. |
| *Description* | The description property is not used by modules. However, it is used by some functions and it changes the tooltip in [Eden Editor](offline_stub "Category:Eden Editor") when hovering over the module icon. |
| *Probability of Presence* | Defines how likely it is that the entity will exist each time the mission is played. This can be used to add a bit of randomness to missions. Moving the slider all the way to the right means the object will always be there, all the way to the left means the unit will never appear. Note the *Condition of Presence* must also return true if the entity is to appear in the mission. |
| *Condition of Presence* | This is a script code condition which must return true in order for the object to appear in the mission. By default this reads "true" which means the object will appear as defined by it is *Probability of Presence*. For an example, if you wanted a unit to appear only if the mission is being played in Veteran mode, place "![cadetMode](cadetMode "cadetMode")" (without quotation marks) in it is Condition of Presence box. A unit with a Condition of Presence that returns false will not exist in the mission, irrespective of its *Probability of Presence*. |
| *Placement Radius* | Changes the object's starting position to a random point within a circle of this radius, in metres. This can be used to add some randomness to your mission. For grouped units, the placement radius is only used by the group leader, and group members with a special setting of *None* (or *In Cargo* for a group without suitable vehicle). |

## Module Documentation

Here you can find links to modules which are documented on this wiki.

### Arma 2

* [Simple Support Module](Simple_Support_Module "Simple Support Module")
* [Ambient Animals](Ambient_Animals "Ambient Animals")
* [Environment - Colors](Environment_-_Colors "Environment - Colors")
* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

### Arma 3

Last updated: [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

| Module Name | Category | Addon | Function | Description |
| --- | --- | --- | --- | --- |
| Hide Terrain Objects | Environment | Arma 3 | [BIS_fnc_moduleHideTerrainObjects](BIS_fnc_moduleHideTerrainObjects "BIS fnc moduleHideTerrainObjects") |  |
| Edit Terrain Object | Environment | Arma 3 | [BIS_fnc_moduleEditTerrainObject](BIS_fnc_moduleEditTerrainObject "BIS fnc moduleEditTerrainObject") |  |
| Timeline | Keyframe Animation | Arma 3 |  |  |
| Rich Curve | Keyframe Animation | Arma 3 |  |  |
| Rich Curve Key | Keyframe Animation | Arma 3 |  |  |
| Rich Curve Key Control Point | Keyframe Animation | Arma 3 |  |  |
| Camera | Keyframe Animation | Arma 3 |  |  |
| Smoke Grenade | Effects | Arma 3 | [BIS_fnc_moduleGrenade](BIS_fnc_moduleGrenade "BIS fnc moduleGrenade") | Create a smoke shell. |
| Chem light | Effects | Arma 3 | [BIS_fnc_moduleGrenade](BIS_fnc_moduleGrenade "BIS fnc moduleGrenade") | Create a chem light. |
| Tracers | Effects | Arma 3 | [BIS_fnc_moduleTracers](BIS_fnc_moduleTracers "BIS fnc moduleTracers") | Shoot tracers upwards to create an illusion of battle. |
| Plankton | Effects | Arma 3 | [BIS_fnc_moduleEffectsEmitterCreator](BIS_fnc_moduleEffectsEmitterCreator "BIS fnc moduleEffectsEmitterCreator") | Plankton module creates an underwater plankton effect around player. |
| Bubbles | Effects | Arma 3 | [BIS_fnc_moduleEffectsEmitterCreator](BIS_fnc_moduleEffectsEmitterCreator "BIS fnc moduleEffectsEmitterCreator") | Creates underwater bubbles on position of the module. Unless you set the position of the module manually (via script commands), bubbles will be created at the bottom. |
| Cartridges | Effects | Arma 3 | [BIS_fnc_moduleEffectsEmitterCreator](BIS_fnc_moduleEffectsEmitterCreator "BIS fnc moduleEffectsEmitterCreator") | Creates empty cartridges on the position of the module. |
| Smoke | Effects | Arma 3 | [BIS_fnc_moduleEffectsEmitterCreator](BIS_fnc_moduleEffectsEmitterCreator "BIS fnc moduleEffectsEmitterCreator") | Creates smoke on a position of the module. |
| Fire | Effects | Arma 3 | [BIS_fnc_moduleEffectsEmitterCreator](BIS_fnc_moduleEffectsEmitterCreator "BIS fnc moduleEffectsEmitterCreator") | Creates fire on a position of the module. |
| Date | Events | Arma 3 | [BIS_fnc_moduleDate](BIS_fnc_moduleDate "BIS fnc moduleDate") | Set mission date. |
| Weather | Environment | Arma 3 | [BIS_fnc_moduleWeather](BIS_fnc_moduleWeather "BIS fnc moduleWeather") | Set mission weather. Certain changes can take some time to appear. |
| Save Game | Events | Arma 3 | [BIS_fnc_moduleSaveGame](BIS_fnc_moduleSaveGame "BIS fnc moduleSaveGame") | Set the mission progress. Will replace the previous automatic save. User save won't be affected. |
| Radio Chat | Events | Arma 3 | [BIS_fnc_moduleChat](BIS_fnc_moduleChat "BIS fnc moduleChat") | Show a chat message. |
| Volume | Events | Arma 3 | [BIS_fnc_moduleVolume](BIS_fnc_moduleVolume "BIS fnc moduleVolume") | Set mission sound/music volume. Changes won't affect user options. |
| Generic radio message | Events | Arma 3 | [BIS_fnc_moduleGenericRadio](BIS_fnc_moduleGenericRadio "BIS fnc moduleGenericRadio") | Show a chat message. |
| Set Callsign | Group Modifiers | Arma 3 | [BIS_fnc_moduleGroupID](BIS_fnc_moduleGroupID "BIS fnc moduleGroupID") | Assign group callsign. Each group has to have a unique callsign - assigning an existing one will remove it from the group which used it previously. |
| Combat Get In | Group Modifiers | Arma 3 | [BIS_fnc_moduleCombatGetIn](BIS_fnc_moduleCombatGetIn "BIS fnc moduleCombatGetIn") |  |
| High Command - Commander | Others | Arma 3 |  | Set person as a high commander, giving him an ability to control whole groups. |
| Skip time | Environment | Arma 3 | [BIS_fnc_moduleSkiptime](BIS_fnc_moduleSkiptime "BIS fnc moduleSkiptime") | Skip mission time. |
| Create Task | Intel | Arma 3 | [BIS_fnc_moduleTaskCreate](BIS_fnc_moduleTaskCreate "BIS fnc moduleTaskCreate") | Add a task to synced objects or to larger pool of units. |
| Set Task Description | Intel | Arma 3 | [BIS_fnc_moduleTaskSetDescription](BIS_fnc_moduleTaskSetDescription "BIS fnc moduleTaskSetDescription") | Set task description. |
| Set Task Destination | Intel | Arma 3 | [BIS_fnc_moduleTaskSetDestination](BIS_fnc_moduleTaskSetDestination "BIS fnc moduleTaskSetDestination") | Set task destination. |
| Set Task State | Intel | Arma 3 | [BIS_fnc_moduleTaskSetState](BIS_fnc_moduleTaskSetState "BIS fnc moduleTaskSetState") | Set task state. |
| Create Diary Record | Intel | Arma 3 | [BIS_fnc_moduleCreateDiaryRecord](BIS_fnc_moduleCreateDiaryRecord "BIS fnc moduleCreateDiaryRecord") | Create a diary record for synced objects or for larger a pool of units. |
| Headquarters Entity | Intel | Arma 3 | [BIS_fnc_moduleHQ](BIS_fnc_moduleHQ "BIS fnc moduleHQ") | Virtual headquarters unit which can be used for playing radio messages. |
| Military Symbols | Others | Arma 3 |  |  |
| Zone Restriction | Others | Arma 3 | [BIS_fnc_moduleZoneRestriction](BIS_fnc_moduleZoneRestriction "BIS fnc moduleZoneRestriction") | Set punishment for leaving the Area of Operation. |
| Trident | Others | Arma 3 | [BIS_fnc_moduleTrident](BIS_fnc_moduleTrident "BIS fnc moduleTrident") | Set diplomacy options. When involved sides start killing each other, they won't be punished by a negative rating. Once too many kills are reached, the sides will turn hostile. |
| Unlock Object | Others | Arma 3 | [BIS_fnc_moduleUnlockObject](BIS_fnc_moduleUnlockObject "BIS fnc moduleUnlockObject") | Unlock addons of synced objects for the curator. E.g., when synced to a BLUFOR soldier, all BLUFOR soldiers will be unlocked, because they belong to the same addon. |
| Unlock Area | Others | Arma 3 | [BIS_fnc_moduleUnlockArea](BIS_fnc_moduleUnlockArea "BIS fnc moduleUnlockArea") | Unlock area for curator unit spawning. |
| Friendly Fire | Others | Arma 3 | [BIS_fnc_moduleFriendlyFire](BIS_fnc_moduleFriendlyFire "BIS fnc moduleFriendlyFire") | Set punishment for killing friendly units. |
| Sector | Multiplayer | Arma 3 | [BIS_fnc_moduleSector](BIS_fnc_moduleSector "BIS fnc moduleSector") |  |
| Respawn Position | Multiplayer | Arma 3 | [BIS_fnc_moduleRespawnPosition](BIS_fnc_moduleRespawnPosition "BIS fnc moduleRespawnPosition") | Add a respawn position. |
| Vehicle Respawn | Multiplayer | Arma 3 | [BIS_fnc_moduleRespawnVehicle](BIS_fnc_moduleRespawnVehicle "BIS fnc moduleRespawnVehicle") | Set vehicle respawn parameters. |
| Show / Hide | Object Modifiers | Arma 3 | [BIS_fnc_moduleShowHide](BIS_fnc_moduleShowHide "BIS fnc moduleShowHide") | Show/hide synced objects. They will become invisible and their simulation will be disabled. |
| Set Position / Rotation | Object Modifiers | Arma 3 | [BIS_fnc_modulePositioning](BIS_fnc_modulePositioning "BIS fnc modulePositioning") | Set position and rotation of synced objects. |
| Set Skill | Object Modifiers | Arma 3 | [BIS_fnc_moduleSkill](BIS_fnc_moduleSkill "BIS fnc moduleSkill") | Set AI skill of synced objects. Has no effect on players. |
| Set Character Damage | Object Modifiers | Arma 3 | [BIS_fnc_moduleHealth](BIS_fnc_moduleHealth "BIS fnc moduleHealth") | Set damage of synced persons. |
| Set Vehicle Damage | Object Modifiers | Arma 3 | [BIS_fnc_moduleDamage](BIS_fnc_moduleDamage "BIS fnc moduleDamage") | Set damage of synced vehicles. |
| Set Vehicle Fuel | Object Modifiers | Arma 3 | [BIS_fnc_moduleFuel](BIS_fnc_moduleFuel "BIS fnc moduleFuel") | Set fuel of synced vehicles. |
| Set Ammo | Object Modifiers | Arma 3 | [BIS_fnc_moduleAmmo](BIS_fnc_moduleAmmo "BIS fnc moduleAmmo") | Set total ammo of synced objects. Affects only ammo of their weapons, not ammo carried in cargo space (e.g., ammo boxes). |
| Set Mode | Object Modifiers | Arma 3 | [BIS_fnc_moduleMode](BIS_fnc_moduleMode "BIS fnc moduleMode") | Set behavior pattern of synced objects. |
| Set Rank | Object Modifiers | Arma 3 | [BIS_fnc_moduleRank](BIS_fnc_moduleRank "BIS fnc moduleRank") | Set military rank of synced objects. |
| Set AI Mode | Object Modifiers | Arma 3 | [BIS_fnc_moduleAI](BIS_fnc_moduleAI "BIS fnc moduleAI") | Enable/disable AI modes. |
| Add Rating / Score | Object Modifiers | Arma 3 | [BIS_fnc_moduleRating](BIS_fnc_moduleRating "BIS fnc moduleRating") | Add rating to synced objects. Rating is automatically awarded for killed enemies and players can see it in the debriefing screen. Shooting friendlies will lead to a negative rating and turning hostile to your own units. |
| Open / Close Doors | Object Modifiers | Arma 3 | [BIS_fnc_moduleDoorOpen](BIS_fnc_moduleDoorOpen "BIS fnc moduleDoorOpen") | Open/close door of synced objects. |
| Simulation Manager | Object Modifiers | Arma 3 | [BIS_fnc_moduleSimulationManager](BIS_fnc_moduleSimulationManager "BIS fnc moduleSimulationManager") | Keep all AI units disabled until someone from the player's group gets near. |
| Open Strategic Map | Strategic | Arma 3 | [BIS_fnc_moduleStrategicMapOpen](BIS_fnc_moduleStrategicMapOpen "BIS fnc moduleStrategicMapOpen") | Open a strategic map. |
| Support Requester | Supports | Arma 3 | [BIS_fnc_moduleSupportsInitRequester](BIS_fnc_moduleSupportsInitRequester "BIS fnc moduleSupportsInitRequester") | Supports framework. A support requester unit has to be synchronized with the Requester module. The Requester module has to be synchronized with Provider module(s). A Provider module has to be synchronized with a support provider unit(s), unless a Virtual Provider module is used. |
| Firing Drill | Firing Drills | Arma 3 | [BIS_fnc_moduleFiringDrill](BIS_fnc_moduleFiringDrill "BIS fnc moduleFiringDrill") |  |
| Posters | Others | Arma 3 | [BIS_fnc_modulePoster](BIS_fnc_modulePoster "BIS fnc modulePoster") | Creates posters and leafets on walls of buildings. Those buildings are made indestructible. |
| Animals | Others | Arma 3 Zeus | [BIS_fnc_moduleAnimals](BIS_fnc_moduleAnimals "BIS fnc moduleAnimals") | Creates a group of animals and handles their basic behavior. Deleting the module will delete the animals as well. |
| Close Air Support (CAS) | Effects | Arma 3 Zeus | [BIS_fnc_moduleCAS](BIS_fnc_moduleCAS "BIS fnc moduleCAS") | Send an air strike on the module position. It will take a few seconds before the plane arrives at the module's position. Unless it is destroyed, it will be deleted after flying away. |
| Game Master | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCurator](BIS_fnc_moduleCurator "BIS fnc moduleCurator") | Zeus logic which provides access to the 3D real-time editor. |
| Manage Addons | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorAddAddons](BIS_fnc_moduleCuratorAddAddons "BIS fnc moduleCuratorAddAddons") | Manage addons (i.e. object packs) available to Zeus. |
| Manage Resources | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorAddPoints](BIS_fnc_moduleCuratorAddPoints "BIS fnc moduleCuratorAddPoints") | Add or subtract resources available to Zeus. They are required for placing or editing objects. |
| Add Editing Area | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorAddEditingArea](BIS_fnc_moduleCuratorAddEditingArea "BIS fnc moduleCuratorAddEditingArea") | Add an area inside of which Zeus is allowed to place or edit objects. |
| Restrict Editing Around Players | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorAddEditingAreaPlayers](BIS_fnc_moduleCuratorAddEditingAreaPlayers "BIS fnc moduleCuratorAddEditingAreaPlayers") |  |
| Set Editing Area Type | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorSetEditingAreaType](BIS_fnc_moduleCuratorSetEditingAreaType "BIS fnc moduleCuratorSetEditingAreaType") | Set whether editing in all editing areas is allowed or restricted. |
| Add Camera Area | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorAddCameraArea](BIS_fnc_moduleCuratorAddCameraArea "BIS fnc moduleCuratorAddCameraArea") | Add an area inside of which Zeus can move with the camera. |
| Set Camera Position | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorSetCamera](BIS_fnc_moduleCuratorSetCamera "BIS fnc moduleCuratorSetCamera") | Move the Zeus camera to the module position. |
| Add Editable Objects | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorAddEditableObjects](BIS_fnc_moduleCuratorAddEditableObjects "BIS fnc moduleCuratorAddEditableObjects") | Add objects which Zeus can edit. |
| Set Editing Costs | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorSetCoefs](BIS_fnc_moduleCuratorSetCoefs "BIS fnc moduleCuratorSetCoefs") | Set coefficients for operations Zeus can perform. The object cost is multiplied by these. Use a large negative value (e.g. -1e10) to disable the operation. |
| Set Costs (Default) | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorSetCostsDefault](BIS_fnc_moduleCuratorSetCostsDefault "BIS fnc moduleCuratorSetCostsDefault") |  |
| Set Costs (Side) | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorSetCostsSide](BIS_fnc_moduleCuratorSetCostsSide "BIS fnc moduleCuratorSetCostsSide") | Simplified definition of object costs. Can be combined with other "Set Costs" modules (e.g., cost of a BLUFOR soldier can be defined by "Set Costs - Sides" and "Set Costs - Soldiers & Vehicles" module. All matching values are multiplied together). |
| Set Costs - Soldiers & Vehicles | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorSetCostsVehicleClass](BIS_fnc_moduleCuratorSetCostsVehicleClass "BIS fnc moduleCuratorSetCostsVehicleClass") | Simplified definition of object costs. Can be combined with other "Set Costs" modules (e.g., cost of a BLUFOR soldier can be defined by "Set Costs - Sides" and "Set Costs - Soldiers & Vehicles" module. All matching values are multiplied together). |
| Add Icon | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorAddIcon](BIS_fnc_moduleCuratorAddIcon "BIS fnc moduleCuratorAddIcon") | Show icon visible only to a specific Zeus. |
| Set Attributes - Objects | Zeus | Arma 3 Zeus | [BIS_fnc_moduleCuratorSetAttributes](BIS_fnc_moduleCuratorSetAttributes "BIS fnc moduleCuratorSetAttributes") | Set which attributes are available for objects. The attribute window is accessed when Zeus double-clicks LMB on an object. |
| Post-Process | Environment | Arma 3 Zeus | [BIS_fnc_modulePostprocess](BIS_fnc_modulePostprocess "BIS fnc modulePostprocess") | Set a scene Post-Processing effect (e.g. color correction or film grain) |
| IR Grenade | Effects | Arma 3 Zeus | [BIS_fnc_moduleGrenade](BIS_fnc_moduleGrenade "BIS fnc moduleGrenade") |  |
| Time Acceleration | Environment | Arma 3 Zeus | [BIS_fnc_moduleTimeMultiplier](BIS_fnc_moduleTimeMultiplier "BIS fnc moduleTimeMultiplier") |  |
| Flare | Effects | Arma 3 Zeus | [BIS_fnc_moduleProjectile](BIS_fnc_moduleProjectile "BIS fnc moduleProjectile") | Creates a signal flare on the module position (visible only at night). |
| End Scenario | Scenario Flow | Arma 3 Zeus | [BIS_fnc_moduleEndMission](BIS_fnc_moduleEndMission "BIS fnc moduleEndMission") | End the scenario for all players. |
| Scenario Name | Scenario Flow | Arma 3 Zeus | [BIS_fnc_moduleMissionName](BIS_fnc_moduleMissionName "BIS fnc moduleMissionName") | Set the scenario name. It's shown to every player upon joining and after each respawn. |
| Zeus Lightning Bolt | Zeus | Arma 3 Zeus | [BIS_fnc_moduleLightning](BIS_fnc_moduleLightning "BIS fnc moduleLightning") | Creates a lightning strike powerful enough to destroy an object where it impacts. |
| Cover Map | Others | Arma 3 Zeus | [BIS_fnc_moduleCoverMap](BIS_fnc_moduleCoverMap "BIS fnc moduleCoverMap") | Highlight an Area of Operations in the map by enclosing it and covering the unused part. |
| Create Radio Channel | Others | Arma 3 Zeus | [BIS_fnc_moduleRadioChannelCreate](BIS_fnc_moduleRadioChannelCreate "BIS fnc moduleRadioChannelCreate") | Creates a custom radio channel for the given sides / Zeus players. |
| Zone Protection | Scenario Flow | Arma 3 Zeus | [BIS_fnc_moduleZoneProtection](BIS_fnc_moduleZoneProtection "BIS fnc moduleZoneProtection") | Prevents players from entering the given area. |
| Countdown | Scenario Flow | Arma 3 Zeus | [BIS_fnc_moduleCountdown](BIS_fnc_moduleCountdown "BIS fnc moduleCountdown") |  |
| Respawn Tickets | Scenario Flow | Arma 3 Zeus | [BIS_fnc_moduleRespawnTickets](BIS_fnc_moduleRespawnTickets "BIS fnc moduleRespawnTickets") | Set the number of respawn tickets available to each side. |
| Bleed Tickets | Scenario Flow | Arma 3 Zeus | [BIS_fnc_moduleBleedTickets](BIS_fnc_moduleBleedTickets "BIS fnc moduleBleedTickets") | Allow ticket bleeding when one side is holding the majority of sectors. |
| Ordnance | Effects | Arma 3 Zeus | [BIS_fnc_moduleProjectile](BIS_fnc_moduleProjectile "BIS fnc moduleProjectile") | Create an artillery shell on the module position. It will take a few seconds until it hits the ground. |
| Time Trial | Time Trials | Arma 3 Karts | [BIS_fnc_moduleTimeTrial](BIS_fnc_moduleTimeTrial "BIS fnc moduleTimeTrial") |  |
| Spawn AI | Others | Arma 3 Helicopters | [BIS_fnc_moduleSpawnAI](BIS_fnc_moduleSpawnAI "BIS fnc moduleSpawnAI") |  |
| Spawn AI: Spawnpoint | Others | Arma 3 Helicopters | [BIS_fnc_moduleSpawnAIPoint](BIS_fnc_moduleSpawnAIPoint "BIS fnc moduleSpawnAIPoint") |  |
| Spawn AI: Sector Tactic | Others | Arma 3 Helicopters | [BIS_fnc_moduleSpawnAISectorTactic](BIS_fnc_moduleSpawnAISectorTactic "BIS fnc moduleSpawnAISectorTactic") |  |
| Spawn AI: Options | Others | Arma 3 Helicopters | [BIS_fnc_moduleSpawnAIOptions](BIS_fnc_moduleSpawnAIOptions "BIS fnc moduleSpawnAIOptions") |  |
| Sling Load | Others | Arma 3 Helicopters | [BIS_fnc_moduleSlingload](BIS_fnc_moduleSlingload "BIS fnc moduleSlingload") |  |
| EndGame Objectives Instance | Objectives | Arma 3 Marksmen | [BIS_fnc_moduleHvtObjectives](BIS_fnc_moduleHvtObjectives "BIS fnc moduleHvtObjectives") |  |
| End Game Simple Objective | Objectives | Arma 3 Marksmen | [BIS_fnc_moduleHvtObjectives](BIS_fnc_moduleHvtObjectives "BIS fnc moduleHvtObjectives") |  |
| End Game Start Game Objective | Objectives | Arma 3 Marksmen | [BIS_fnc_moduleHvtObjectives](BIS_fnc_moduleHvtObjectives "BIS fnc moduleHvtObjectives") |  |
| End Game - End Game Objective | Objectives | Arma 3 Marksmen | [BIS_fnc_moduleHvtObjectives](BIS_fnc_moduleHvtObjectives "BIS fnc moduleHvtObjectives") |  |
| Combat Patrol Init | Combat Patrol | Arma 3 Malden | [BIS_fnc_CPInit](BIS_fnc_CPInit "BIS fnc CPInit") | Initializes the Combat Patrol mode upon scenario start. |
| Combat Patrol Location Add | Combat Patrol | Arma 3 Malden |  | Adds a new selectable location to the map. |
| Combat Patrol Location Remove | Combat Patrol | Arma 3 Malden |  | Removes the nearest location in a 1000m radius from the map selection. |
| Combat Patrol Location Reposition | Combat Patrol | Arma 3 Malden |  | Moves the nearest location in a 1000m radius to this module's position. |
| Combat Patrol Azimuth Blacklist | Combat Patrol | Arma 3 Malden |  | Blacklists the nearest location's in a 1000m radius azimuth range so it can't be used for the starting / ending position or reinforcements spawning point. |
| Civilian Presence | Ambient | Arma 3 Tac-Ops | [BIS_fnc_moduleCivilianPresence](BIS_fnc_moduleCivilianPresence "BIS fnc moduleCivilianPresence") |  |
| Civilian Presence Spawnpoint | Ambient | Arma 3 Tac-Ops | [BIS_fnc_moduleCivilianPresenceUnit](BIS_fnc_moduleCivilianPresenceUnit "BIS fnc moduleCivilianPresenceUnit") |  |
| Civilian Presence Position | Ambient | Arma 3 Tac-Ops | [BIS_fnc_moduleCivilianPresenceSafeSpot](BIS_fnc_moduleCivilianPresenceSafeSpot "BIS fnc moduleCivilianPresenceSafeSpot") |  |
| Vanguard: Starting Area | Gameplay Modes | Arma 3 Tanks | [BIS_fnc_moduleVanguardFob](BIS_fnc_moduleVanguardFob "BIS fnc moduleVanguardFob") |  |
| Vanguard: Score Persistence | Gameplay Modes | Arma 3 Tanks | [BIS_fnc_moduleVanguardScorePersistence](BIS_fnc_moduleVanguardScorePersistence "BIS fnc moduleVanguardScorePersistence") |  |
| Vanguard: Objective Area | Gameplay Modes | Arma 3 Tanks | [BIS_fnc_moduleVanguardObjective](BIS_fnc_moduleVanguardObjective "BIS fnc moduleVanguardObjective") |  |
| Old Man Sector | Old Man | Arma 3 Apex |  | Module for configuring sectors. All vehicles and groups placed inside will be persistently spawned. Sectors must not overlap! This module cannot be used without first adding the Old Man Init. module. |
| Old Man Patrol Area | Old Man | Arma 3 Apex |  | Module for randomly spawning groups in an area. Groups that have some unit synchronized are used as a template; units will randomly spawn in positions inside the patrol area. If you synchronize multiple groups, a random group will be selected. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Restricted Area | Old Man | Arma 3 Apex |  | Sets up restricted areas which will raise player's threat level if seen within it. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Relationship | Old Man | Arma 3 Apex |  | Set up the relationship with a given side. Do not set up for player's own side. This module cannot be used without first adding the Old Man Init. module. |
| Old Man QRF | Others | Arma 3 Apex |  | QRF Module. Synchronized units will be spawned on QRF activation. Only one instance of the module is allowed. It cannot be used without first adding the Old Man Init. module. |
| Old Man Smart Markers | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleSmartMarkers](BIS_fnc_OM_moduleSmartMarkers "BIS fnc OM moduleSmartMarkers") | Managing smart marker enhancements, interactive smart marker compositions, and LODing of the information. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Insurgent Agent | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleSyndikatAgent](BIS_fnc_OM_moduleSyndikatAgent "BIS fnc OM moduleSyndikatAgent") | Module manages insurgent resources. It generates attack events. It cannot be used without first adding the Old Man Init. module. |
| Old Man Insurgent Team | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleSyndikatTeam](BIS_fnc_OM_moduleSyndikatTeam "BIS fnc OM moduleSyndikatTeam") | Manages size of insurgent teams and income. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Insurgent Camp Position | Old Man | Arma 3 Apex |  | Defines the placement of a camp. Synchronize the position with a unit, which will serve as a template for the unit actually spawned in the camp. Behavior and waypoints will be inherited, as well as code from any synchronized init. script module. It cannot be used without first adding the Old Man Init. module. |
| Old Man Economy | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleEconomy](BIS_fnc_OM_moduleEconomy "BIS fnc OM moduleEconomy") | Manage player income and starting money. This module cannot be used without first adding the Old Man Init. module. |
| Oldman Action Queue | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleActionQueue](BIS_fnc_OM_moduleActionQueue "BIS fnc OM moduleActionQueue") | Action Queue can be used for the sequential execution of actions (scripts, dialogues) in a non-specified time. |
| Old Man Radio | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleRadio](BIS_fnc_OM_moduleRadio "BIS fnc OM moduleRadio") | Sets parameters for radio stations and what content will be aired. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Reputation | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleReputation](BIS_fnc_OM_moduleReputation "BIS fnc OM moduleReputation") | Reputation calculated in conjunction with the Relationship module. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Awareness | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleAwareness](BIS_fnc_OM_moduleAwareness "BIS fnc OM moduleAwareness") | Player's awareness regarding his relationship to the enemy via ambient radio chatter. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Protected Vehicle | Old Man | Arma 3 Apex |  | Vehicle that will be marked as stolen by a given side. It will elicit an appropriate response if taken. Note that all CSAT, NATO, and Gendarmerie vehicles are registered by default. This module must be synchronized to a vehicle. It cannot be used without first adding the Old Man Init. Module. |
| Old Man Init. Script | Old Man | Arma 3 Apex |  | Init. script applied to any unit synchronized with a module. Do not use system: Init. field. Instead, use the field in the lower part of the module. Script will be called every time a unit in the sector is created. |
| Old Man Init. | Old Man | Arma 3 Apex | [BIS_fnc_OM_init](BIS_fnc_OM_init "BIS fnc OM init") | Integral module for Old Man, enabling all functionality. If you create a new mission, do not forget the common description.ext to enable the rest of the functions. It is possible to include other missions directly into this mission. You must have them all in one folder, with the path mapped in this module. Furthermore, in each mission folder, you must have the missionName.sqf file included. For the name of the included mission, use the mission name, without the accompanying terrain suffix. |
| Old Man Night | Old Man | Arma 3 Apex |  | Synchronize units you want to spawn to the closest sector. According to the module settings, synchronized units will remain at night. Use this module for each sector that should be different from a sector in the daytime. It cannot be used without first adding the Old Man Init. module. |
| Old Man Intel | Old Man | Arma 3 Apex |  | Module for creating collectible intel. It adds a new diary record and can reveal sector markers. It cannot be used without first adding the Old Man Init. module. |
| Old Man Tracked Device | Old Man | Arma 3 Apex |  | Synchronize this module with any object that should be audible on the player's phone's geo-finder. The module itself will only prime the object. It will be despawned after. Do not use on vehicles or units inside a sector which can be despawned. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Drop-off Point | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleDepot](BIS_fnc_OM_moduleDepot "BIS fnc OM moduleDepot") | Player is able to unload/sell equipment inside of the sector area. Synchronize a container so it can be used to store items from inventory. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Rest Point | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleRestPoint](BIS_fnc_OM_moduleRestPoint "BIS fnc OM moduleRestPoint") | Player is able to rest at synchronized object(s). This module cannot be used without first adding the Old Man Init. module. |
| Old Man Mosquitoes | Old Man | Arma 3 Apex | [BIS_fnc_OM_Epicentrum](BIS_fnc_OM_Epicentrum "BIS fnc OM Epicentrum") | Creates an area infested with mosquitoes. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Market | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleMarket](BIS_fnc_OM_moduleMarket "BIS fnc OM moduleMarket") | Player is able to shop at a synchronized container when talking to a synchronized shopkeeper. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Random Conversations | Old Man | Arma 3 Apex |  | Synchronize one or two units to talk to each other or to the player. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Fast Travel | Old Man | Arma 3 Apex | [BIS_fnc_OM_moduleFastTravel](BIS_fnc_OM_moduleFastTravel "BIS fnc OM moduleFastTravel") | Module for handling player Fast Travel. This module cannot be used without first adding the Old Man Init. module. |
| Old Man Fast Travel Position | Old Man | Arma 3 Apex |  | Defines the position where the player should be transported to after Fast Travel. This module cannot be used without first adding the Old Man Init. module. |

Total number of modules: 154

ⓘ

Extraction script can be found on the [Biki Export Scripts](Biki_Export_Scripts#Modules "Biki Export Scripts") page.

### Take On Helicopters

* [Ambient Boats](Ambient_Boats "Ambient Boats")
* [Ambient Helicopters](Ambient_Helicopters "Ambient Helicopters")
* [Take On Helicopters: Editor Modules](offline_stub "Category:Take On Helicopters: Editor Modules")

Retrieved from "<https://community.bistudio.com/wiki?title=Modules&oldid=376217>"

[Categories](offline_stub "Special:Categories"):

* [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")
* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")