From Bohemia Interactive Community

(Redirected from [Arma 3 Mission Overview](index "Arma 3 Mission Overview"))  

Category: [Mission Editing](offline_stub "Category:Mission Editing")

ⓘ

For overview configuration in [Operation Flashpoint](offline_stub "Category:Operation Flashpoint"), [ArmA](offline_stub "Category:ArmA: Armed Assault") and [Arma 2](offline_stub "Category:Arma 2"), see [Overview.html](Overview "Overview.html").

Overview is short summary of a mission displayed in mission selection. It's the first thing player sees from a mission and should not be underestimated; well made overview can immediately capture player's attention, while poorly made one can make him ignore your mission forever.

The overview is visible in the following menus:

* **Play > Scenarios / Showcases / Challenges**
* **Play > Campaign**
* **Multiplayer Create Game** (only for hosts / admins)

## Displayed Information

[![A3 missionOverview.jpg](/wikidata/images/thumb/a/a9/A3_missionOverview.jpg/400px-A3_missionOverview.jpg)](offline_stub)

[![A3 customMissionOverview.jpg](/wikidata/images/thumb/4/42/A3_customMissionOverview.jpg/400px-A3_customMissionOverview.jpg)](offline_stub)

The overview consists of:

* **Name**
  + Mission name. Keep it short, because space in mission selection menu and in loading screens is limited.
* **Author**
  + Your name or nickname, used also in [Loading Screens](Loading_Screens "Loading Screens"). Displayed as "by <author>".
* **Preview picture**
  + Must be in [PAA](PAA "PAA") file format.
  + 2:1 aspect ratio (different aspect are rendered correctly as well, but won't cover the whole area).
  + Ideally 1024x512 pixels.
* **Description**
  + Short and snappy summary formatted as [Structured Text](Structured_Text "Structured Text").
* **Custom Description**
  + Allows addition of custom UI elements to mission description. Serves for example for displaying score reached in challenges.
  + Is displayed only when *overviewScript* parameter is defined in mission's class in CfgMissions. See Sample overviewScript.sqf.
  + Works only for SP missions (namely in Showcases, Challenges and Scenarios dialogue).
  + For custom IDCs only values higher than 10000 should be used.

## Configuration

Two ways how to [export a mission](Mission_Export "Mission Export") exists - either as mission [PBO](PBO "PBO"), or as addon PBO. Both are using [Description.ext](Description.ext "Description.ext"), but addon format also allows configuration in [Config.cpp](Config.cpp "Config.cpp"). Campaign missions are listed in [Campaign Description.ext](Campaign_Description.ext "Campaign Description.ext"), but missions still support Description.ext.

Entries defined in mission Description.ext have the largest priority and will overwrite those in Config.cpp / Campaign Description.ext

Single missions can be locked using [keys](Description.ext#keys "Description.ext"). In such cases, overview image is transparent and *overviewTextLocked* is used instead of *overviewText*. This applies only to single missions, not to mission folders, campaigns or campaign missions.

### [Description.ext](Description.ext "Description.ext")

```
briefingName = "The Final Countdown";
overviewText = "The nuke is still out there!";
overviewTextLocked = "Finish the Splendid campaign in order to unlock this mission.";
overviewPicture = "overviewPicture_ca.paa";
author = "Stranger";
```

### [Config.cpp](Config.cpp "Config.cpp")

```
class CfgMissions
{
	class Missions
	{
		// Mission subfolder (optional, mission can be defined straight away)
		class MySubfolder
		{
			displayName = "Comanche Missions";
			overviewText = "Scenarios involving your favorite helicopter.";
			overviewPicture = "\a3\fw_f\data\overviewPictureFolder_ca.paa";
			author = "Stranger";
 
			// Mission itself
			class MyMission
			{
				overviewText = "The nuke is still out there!";
				overviewPicture = "\FW\data\overviewPicture_ca.paa";
				overviewTextLocked = "Finish the Splendid campaign in order to unlock this mission.";
				author = "Stranger";
				overviewScript = "\FW\scripts\overviewScript.sqf";

				directory = "\FW\MyMission.Altis";
			};
		};
	};
	class Campaigns
 	{
		// Campaign; its missions are defined in campaign description.ext
		class Splendid
		{
			overviewText = "SURVIVE - ADAPT - WIN";
			overviewPicture = "\a3\missions_f\data\splendid_ca.paa";
			author = "Bohemia Interactive";

			directory = "\FW\Splendid";
		};
	};
};
```

### Sample overviewScript.sqf

#include "\A3\ui_f\hpp\defineCommonGrids.inc"
<params> ["_display", "_missionClassname"];
<private> _challengesOverviewGroup [=](a___b) _display <displayCtrl> 2302; // Custom UI elements should be created inside this group
<private> _newControl [=](a___b) _display <ctrlCreate> ["Rsctext", 10001, _challengesOverviewGroup]; // IDCs higher than 10000 should be used
_newControl <ctrlSetPosition> [0, 0, 21.5 [*](a___b) GUI_GRID_W, 3.5 [*](a___b) GUI_GRID_H [+](_) (0.5 [*](a___b) (<safeZoneH> <-> GUI_GRID_HAbs))];
_newControl <ctrlCommit> 0;
_newControl <ctrlSetText> "TEST";
_newControl <ctrlSetBackgroundColor> [1,0,0,0.5];

### [Campaign Description.ext](Campaign_Description.ext "Campaign Description.ext")

```
class Campaign
{
	firstBattle = Beginning;
	disableMP = 1;
	 
	briefingName = "Splendid";
	author = "Campaign author";
	overviewPicture = "\FW\data\overviewPicture_ca.paa";
	overviewText = "Campaign overview";
  
	class Beginning
	{
		name = "The Beginning";
		cutscene = ;
		firstMission = mission01;
		end1 = ;
		lost = ;
		 
		class mission01
		{
			briefingName = "Mission name";
			author = "Mission author";
			overviewPicture = "\FW\data\overviewPicture_ca.paa";
			overviewText = "Mission overview";

			template = mission01.Altis;
		};
	};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Mission_Overview&oldid=353569>"

[Category](offline_stub "Special:Categories"):

* [Mission Editing](offline_stub "Category:Mission Editing")