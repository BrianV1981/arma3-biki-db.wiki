From Bohemia Interactive Community

Category: [Spearhead 1944](offline_stub "Category:Spearhead 1944")

## Vehicle class SPE_Module_Indirect_Fire_Support no longer exists

Unfortunately an unintentional class name change slipped into 1.0.1 hotfix - please excuse the mishap!

ⓘ

We will revert the class name change in the next update, but will retain these temporary test classes for backwards compatibility.
In simple terms - no change from your end needed with the next update!

Simple solution:

1. Load the mission in Eden
2. Force load despite the missing class
3. Place the module again and configure it as desired

Advanced solution:

1. Locate your mission folder
2. **Make a backup of your mission (copy the folder to another location)**
3. Open the mission.sqm in a text editor - best with a good one like Notepad++ or similar
4. Search for below terms and replace them (one by one or mass replacement)

SPE_Module_AI_Systems => SPE_Module_AI_Systems_Hotfix
SPE_Module_Indirect_Fire_Support => SPE_Module_Indirect_Fire_Support_Hotfix

1. Save the mission.sqm file
2. Export your mission again/upload to workshop

## Vehicle class SPE_Module_AI_Systems no longer exists

See one above.

## IFS module is not fully working

Add the following code in the [init.sqf](Event_Scripts#init.sqf "Event Scripts")

0 <spawn>
{
// Wait for other initializations
<sleep> 15;
// Fix for clients not initializing scripts
<if> ([!](__a)<isServer>) <then> { [] <call> SPE_MissionUtilityFunctions_fnc_IFS_Init };
// Fix for null variable on clients
<if> (<isServer>) <then> { <publicVariable> "SPE_IFS_availableCalls" };
// Fix for AI not utilizing supports
<if> (<isServer>) <then>
{
<if> (<isNil> "SPE_IFS_AmountMultiplier") <then>
{
SPE_IFS_AmountMultiplier [=](a___b) [[0.33,0.5,1], [0.33,0.5,1]];
};
<publicVariable> "SPE_IFS_AmountMultiplier";
};
// Fix for player respawn
<if> (<hasInterface>) <then>
{
<player> <addEventHandler> ["Respawn",{ [_this](Magic_Variables#this) <spawn> SPE_MissionUtilityFunctions_fnc_IFS_onPlayerRespawn }];
};
};

## Random headgear assigned to units

To disable headgear randomization, insert the following code in the unit's init field:

[this](Magic_Variables#this_2) <setVariable> ["BIS_enableRandomization", <false>];

## AI gets spawned inside bocage objects

As of version 1.0.1 bocage objects have building positions. They were originally added to support the destruction states of the bocage.

Now scripts/missions may spawn AI inside them due to building position often used by spawning AI script. Unfortunately the AI inside can't get out and can hardly get killed.

If you have access to the scripts that work with buildings positions you can filter out/exclude these bocage objects like this:

<private> _validBuildings [=](a___b) _nearBuildings <select> { [!](__a)([_x](Magic_Variables#x) <isKindOf> "spe_bocage_base") };

In the example _nearBuildings would be a list (array) of objects.

Usually AI spawning scripts are putting units inside building they will have something that looks like this:

<private> _nearestObjects [=](a___b) <nearestObjects> [_position, ["BUILDING","HIDE"], 100];
<private> _objectsWithBuildingPositions [=](a___b) (_nearestObjects <select> {<count> ([_x](Magic_Variables#x) <buildingPos> -1) [>](a_greater_b) 0});

or this

<private> _nearestTerrainObjects [=](a___b) <nearestTerrainObjects> [_position, ["BUILDING","HIDE"], 100];
<private> _terrainObjectsWithBuildingPositions [=](a___b) _nearestTerrainObjects <select> { <count> ([_x](Magic_Variables#x) <buildingPos> -1) [>](a_greater_b) 0 };

You would filter then these like:

<private> _objectsWithBuildingPositions [=](a___b) _objectsWithBuildingPositions <select> { [!](__a)([_x](Magic_Variables#x) <isKindOf> "spe_bocage_base") };

or

<private> _terrainObjectsWithBuildingPositions [=](a___b) _terrainObjectsWithBuildingPositions <select> { [!](__a)([_x](Magic_Variables#x) <isKindOf> "spe_bocage_base") };

## Recruited or spawned AI won't revive others / cannot get revived

Visit [Spearhead 1944 Enhanced Revive](Spearhead_1944_Enhanced_Revive__ER_#Handle_recruited_AI "Spearhead 1944 Enhanced Revive (ER)") for detailed information.

Retrieved from "<https://community.bistudio.com/wiki?title=Spearhead_1944_Known_Issues_and_Workarounds&oldid=370198>"

[Category](offline_stub "Special:Categories"):

* [Spearhead 1944](offline_stub "Category:Spearhead 1944")