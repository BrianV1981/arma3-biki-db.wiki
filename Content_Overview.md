From Bohemia Interactive Community

Category: [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")

Overview is simple text describing game content in menu list.

## Overview.html

*Main article: [Overview.html](Overview "Overview.html")*

The overview.html contains simple mission description and picture visible in main menu mission selection.

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

## Config

[Take On Helicopters](Take_On_Helicopters "Take On Helicopters") introduces ability to define overviews in config, making overview.html obsolete.

Main motivation was to unify overviews in a style, so presentation of community content will look as well as of the official one. This was sometimes difficult before, as overview images were using custom frames or shadows, which community have no access to.

Among other advantages of new format are easy maintenance (config supports [macros](PreProcessor_Commands "PreProcessor Commands") and inheriting) and replacement of HTML [Control](Control "Control") with more versatile [Structured Text](Structured_Text "Structured Text").

It is compatible with:

* CfgMissions
  + Campaigns
  + Missions
  + TimeTrials
  + Tutorial
* CfgWorlds

Config overview cannot be used where no config exists, such as missions or campaigns placed directly in *Missions* or *Campaigns* folders.

* [![Config overview](/wikidata/images/thumb/3/38/tkoh_mission_overview_config.jpg/120px-tkoh_mission_overview_config.jpg)](offline_stub "Config overview")

  Config overview
* [![HTML overview](/wikidata/images/thumb/f/f7/tkoh_mission_overview_html.jpg/120px-tkoh_mission_overview_html.jpg)](offline_stub "HTML overview")

  HTML overview

### Params

#### overviewText

[String](String "String"), which is converted to [Structured Text](Structured_Text "Structured Text") in game.

```
overviewText = "This mission is extraodinarly splendid";
```

#### overviewPicture

Path to mission picture. It doesn't need any external preparation and only requirement are:

* 2:1 aspect ratio for *CfgMissions*
* 1:1 aspect ratio for *CfgWorlds*

```
overviewPicture = "hsim\missions_h\data\overview_us_core_ca.paa";
```

### Sample config

```
class CfgMissions
{
	class Campaigns
	{
		class BIS_HSim_US
		{
			directory = "hsim\missions_h\campaign";
			overviewText = "$STR_hsim_overview_us_campaign";
			overviewPicture = "hsim\missions_h\data\overview_us_core_ca.paa";
		};
	};
	class Missions
	{
		class Visit
		{
			directory = "HSim\Missions_H\campaign\missions\Proc_United_States_H.United_States_H";
			overviewText = "$STR_hsim_overview_missionVisit";
			overviewPicture = "hsim\missions_h\data\missionVisit_ca.paa";
		};
	};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=Content_Overview&oldid=338519>"

[Category](offline_stub "Special:Categories"):

* [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")