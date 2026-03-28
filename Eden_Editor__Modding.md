From Bohemia Interactive Community

Category: [Eden Editor: Modding](offline_stub "Category:Eden Editor: Modding")

[Eden Editor](offline_stub "Category:Eden Editor") is a powerful modding tool for designing scenarios, but what makes it truly unique is that the editor itself is moddable. Custom addons can add or modify almost all features, using configs, user interface controls, scripting commands and event handlers.

⚠

While the public name is *Eden Editor*, the system name is *3DEN*.*

:   ** The system name is different because during the development, a neutral technical name had to be used while public name was not selected yet. 3DEN is acronym for **3D** **E**ditor **N**ew*.

## Workspace

Editor Workspace is a standard scenario where editing takes places. [Time simulation](timeMultiplier "timeMultiplier") is paused, but everything else works exactly like in an other scenario - it can contain [objects](Object "Object"), [markers](Eden_Editor__Marker "Eden Editor: Marker") and other entities, scripts can be executed there, weather can be set, etc.

However, this state is not permanent. When preview starts, the workspace scenario is closed and is replaced by preview scenario. Returning back to the editor ends the preview and opens the workspace scenario again, but completely fresh - for example none of previously saved variables will be available again. The same happens when a new terrain is loaded.

[![3den workspace mission.png](/wikidata/images/3/37/3den_workspace_mission.png)](offline_stub)

Because of this, you have to be really careful when working with scenario-specific data. All of the following information will be lost when scenario ends:

* [missionNamespace](missionNamespace "missionNamespace") (global) and object variables
* [Object](addEventHandler "addEventHandler") and [mission](addMissionEventHandler "addMissionEventHandler") event handlers
* [Scheduled](Scheduler#Scheduled_Environment "Scheduler") scripts
* Anything which is not set and saved by the editor (e.g., objects created by [createVehicle](createVehicle "createVehicle"), weather set by [setOvercast](setOvercast "setOvercast"), etc.)

## Addon

Any extension of the Eden Editor has to be configured in an addon, not in a scenario (e.g., in [Description.ext](Description.ext "Description.ext") or scenario scripts). The reason is obvious - Eden edits scenarios, not the other way around.
A scenario can be edited with two kinds of addons installed:

* **Standard addon** - pretty much anything you use place or activate in the scenario - soldiers, vehicles, terrains, gameplay enhancements, etc.
* **Editor addon** - editor plug-in, like new [attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes"), tools, etc.

When you publish a mission, standard addons are still required. When you place a soldier from a specific addon, player still needs to have that addon installed to see the soldier. However, editor addons are not required anymore. They add some functionality for the scenario designer, but player doesn't care about them.

[![3den addons.png](/wikidata/images/0/00/3den_addons.png)](offline_stub)

### Addon Configuration

When expanding or modifying Eden Editor configs, make sure you have **3DEN** addon in the list of required addons. Without it, the game could load your addon before the 3DEN addon, which could in turn lead to unpredictable issues.

When scenario designer uses some object from an addon, that addon will be automatically added to the list of addons required by the scenario. Make sure your editor plug-ins don't contain any objects which can be placed in the editor!

```
class CfgPatches
{
	class My3DENAddon
	{
		units[] = {}; // No objects must belong to the addon. CfgVehicles should ideally not be present at all.
		weapons[] = {};
		requiredVersion = 1.0;
		requiredAddons[] = {3DEN}; // 3DEN must be among required addons!
		is3DENmod = 1;	/* IMPORTANT! This will mark the missions saved with modded editor, so that when such missions are loaded into unmodded 3DEN,
						the user will get a warning of possible loss of custom attributes and prompted to install missing editor mod(s) */
	};
};
```

⚠

At this moment, required addons are calculated only based on objects used in the scenario. In the future, other assets like weapons, equipment, etc. might be checked as well.

## Configuration

Following pages explain selected options in detail:

* [Cfg3DEN](Eden_Editor__Cfg3DEN "Eden Editor: Cfg3DEN")
* [Setting Attributes](Eden_Editor__Setting_Attributes "Eden Editor: Setting Attributes")
* [Configuring Attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes")
* [Configuring User Interface](Eden_Editor__Configuring_User_Interface "Eden Editor: Configuring User Interface")
* [Configuring Menu Bar](Eden_Editor__Configuring_Menu_Bar "Eden Editor: Configuring Menu Bar")
* [Configuring Context Menu](Eden_Editor__Entity_Context_Menu "Eden Editor: Entity Context Menu")
* [Available Attribute Controls](Eden_Editor__Configuring_Attributes__Controls "Eden Editor: Configuring Attributes: Controls")
* [Eden Scripting Commands](offline_stub "Category:Command Group: Eden Editor")
* [Eden Event Handlers](Arma_3__Event_Handlers__Eden_Editor "Arma 3: Event Handlers: Eden Editor")
* [Eden Actions](Eden_Editor__Actions "Eden Editor: Actions")
* [Configuring Tutorials](Eden_Editor__Configuring_Tutorials "Eden Editor: Configuring Tutorials")

Retrieved from "<https://community.bistudio.com/wiki?title=Eden_Editor:_Modding&oldid=342225>"

[Category](offline_stub "Special:Categories"):

* [Eden Editor: Modding](offline_stub "Category:Eden Editor: Modding")