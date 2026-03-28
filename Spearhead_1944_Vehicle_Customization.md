From Bohemia Interactive Community

Category: [Spearhead 1944](offline_stub "Category:Spearhead 1944")

The [Spearhead 1944](Spearhead_1944 "Spearhead 1944") Vehicle Customization Menu was first introduced in the scenario **Panzerkampfwagen**. In order to add the feature to your scenario follow the steps on this page.

The [Spearhead 1944](Spearhead_1944 "Spearhead 1944") vehicle customization feature allows the player to customize one or multiple selected vehicles and is fully **multiplayer compatible**

Customization includes:

* Selecting a different vehicle from a defined list
* Changing the paint job, if any are available
* Adjust the parts shown such as additional shields, camo nets or armor

In addition to that, each vehicle can have a custom *Vehicle Description* displaying additional information to the player.

Lastly, each vehicle will have a *Vehicle Strength*. This value is calculated from the vehicles config *cost* property and set into relation of all vehicles that can be selected.

* [![spe vehicle customization 0.jpg](/wikidata/images/thumb/8/8a/spe_vehicle_customization_0.jpg/120px-spe_vehicle_customization_0.jpg)](offline_stub)
* [![spe vehicle customization 1.jpg](/wikidata/images/thumb/7/7c/spe_vehicle_customization_1.jpg/120px-spe_vehicle_customization_1.jpg)](offline_stub)
* [![spe vehicle customization 2.jpg](/wikidata/images/thumb/3/3a/spe_vehicle_customization_2.jpg/120px-spe_vehicle_customization_2.jpg)](offline_stub)
* [![spe vehicle customization 3.jpg](/wikidata/images/thumb/f/f7/spe_vehicle_customization_3.jpg/120px-spe_vehicle_customization_3.jpg)](offline_stub)
* [![spe vehicle customization 4.jpg](/wikidata/images/thumb/4/4a/spe_vehicle_customization_4.jpg/120px-spe_vehicle_customization_4.jpg)](offline_stub)
* [![spe vehicle customization 5.jpg](/wikidata/images/thumb/2/28/spe_vehicle_customization_5.jpg/120px-spe_vehicle_customization_5.jpg)](offline_stub)
* [![spe vehicle customization 6.jpg](/wikidata/images/thumb/b/b4/spe_vehicle_customization_6.jpg/120px-spe_vehicle_customization_6.jpg)](offline_stub)

## Setup

For this example we are going to add an [action](addAction "addAction") to two tanks that are then available to all players.

1. Place two tanks with the name SPE_o_Player_Tank_SP and SPE_o_Player_Tank_MP in [Eden Editor](Eden_Editor "Eden Editor")
2. Create a file called [init.sqf](init.sqf "init.sqf") in the scenario folder, see [Event Scripts](Event_Scripts "Event Scripts")
3. Paste the following code into the file

#define VEHICLE_CLASSES ["SPE_PzKpfwIII_J", "SPE_PzKpfwIII_L", "SPE_PzKpfwIII_M", "SPE_PzKpfwVI_H1", "SPE_Jagdpanther_G1"]
#define VEHICLE_DESCRIPTIONS ["STR_SPE_DESC_PZKPFWIII_J", "STR_SPE_DESC_PZKPFWIII_L", "STR_SPE_DESC_PZKPFWIII_M", "STR_SPE_DESC_PZKPFWVI_H1", "STR_SPE_DESC_JAGDPANTHER_G1"]
{
[_x](Magic_Variables#x) <addAction>
[
<localize> "STR_SPE_UTILITYFUNCTIONS_VEHICLECUSTOMIZATION_ACTION_TITLE",
{
<params> ["_target"];
[
"init",
_target,
VEHICLE_CLASSES,
VEHICLE_DESCRIPTIONS,
["SPE_GroupID"]
] <call> SPE_missionUtilityFunctions_fnc_vehicleCustomization;
}
];
} <forEach> [SPE_o_Player_Tank_SP, SPE_o_Player_Tank_MP];

1. Preview the scenario and approach one of the tanks
2. Now select the action entry and open the menu

## Function Documentation

[_mode, _vehicle, _vehicleClasses, _vehicleDescriptions, _variablesToCopy, _params] <call> SPE_missionUtilityFunctions_fnc_vehicleCustomization;

* _mode - [String](String "String"): Defines the mode. Use **init** to open the UI. The other modes are used internally.
* _vehicle - [Object](Object "Object"): Defines the vehicle that can be customized
* _vehicleClasses - [Array](Array "Array") of [Strings](String "String"): The vehicle classes that will be available for selection
* _vehicleDescriptions - [Array](Array "Array") of [Strings](String "String"): The description for each vehicle class. Order needs to match the order of *_vehicleClasses*
* _variablesToCopy - [Array](Array "Array") of [Strings](String "String"): Variables that will be copied upon switching the vehicle from the *old* to the *new* vehicle. These variables will automatically be made public
* _params - [Array](Array "Array") - **Internal use only!**

## Restrictions

Some limitations were implemented to prevent faulty behaviour. These consist of:

* The vehicle needs to be [alive](alive "alive")
* There must be at least one vehicle class defined
* The [speed](speed "speed") of the vehicle needs to be smaller than 1
* Only one player at a time can customize a vehicle
* In [multiplayer](isMultiplayer "isMultiplayer") the vehicle has to be empty
* In [multiplayer](isMultiplayer "isMultiplayer") only one player can customize a vehicle. The first player opening the menu will block other players from doing so until it's closed

**Appropriate [hints](hint "hint") are displayed to inform the player why customization is currently not possible**

Retrieved from "<https://community.bistudio.com/wiki?title=Spearhead_1944_Vehicle_Customization&oldid=373962>"

[Category](offline_stub "Special:Categories"):

* [Spearhead 1944](offline_stub "Category:Spearhead 1944")