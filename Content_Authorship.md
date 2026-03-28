From Bohemia Interactive Community

Category: [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")

**Take On Helicopters**, as all previous Bohemia Interactive's products, strongly supports user-made content.
In order to give community creators easy way how to show authorship of their work, we're newly displaying 'Author' field in following menus:

* Campaigns
* SP Missions (e.g. Challenges, Time Trials, Tutorials and Templates)
* Worlds
* Vehicles (e.g. Helicopters, Soldiers, Objects - anything includable in category Units (F1) of 2D editor)

* [![Mission](/wikidata/images/thumb/e/e5/TakeOn_gui_author_mission.jpg/480px-TakeOn_gui_author_mission.jpg)](offline_stub "Mission")

  Mission
* [![World](/wikidata/images/thumb/7/77/TakeOn_gui_author_world.jpg/480px-TakeOn_gui_author_world.jpg)](offline_stub "World")

  World
* [![Vehicle](/wikidata/images/thumb/f/f6/TakeOn_gui_author_vehicle.jpg/484px-TakeOn_gui_author_vehicle.jpg)](offline_stub "Vehicle")

  Vehicle

## How to set authorship

It is all about one config parameter:

```
author = "Me";
```

While defined as [String](String "String"), content of this param is parsed and displayed as a [Structured Text](Structured_Text "Structured Text"). It means you can change color, size, or even include pictures.

Useful tips:

* Display area remains always same and content outside of this area simply won't be displayed.
* As users can change interface color, make sure your text will be visible on all possible backgrounds.

### Sample configs

Following samples explain where in config structure you should place your *author*. They present only excerpt of required params and cannot work as they are.

#### CfgMissions

Please note obsolete variant with PBO file included in Missions/Campaigns folder is not supported and *author* tag won't be read.

```
class CfgMissions
{
	// --- Campaigns
	class Campaigns
	{
		class MyCampaign
		{
			directory = "<path to folder with campaign description.ext>";
			author = "Me";
		};
	};

	// --- SP Missions (use can also use class TImeTrials or class Tutorial
	class Missions
	{
		class MyMyssion
		{
			directory = "<path to folder with mission description.ext>";
			author = "Me";
		};
	};
};
```

#### CfgWorlds

```
class CfgWorlds
{
	class MyWorld
	{
		worldName = <path to WRP file>;
		author = "Me";
	};
};
```

#### CfgVehicles

If you're inheriting from any official class, *author* param will be set to BI Studio. Don't forget to change it to claim you ownership.

```
class CfgVehicles
{
	class MyVehicle
	{
		model = <path to P3D file>;
		author = "Me";
	};
};
```

#### CfgMods

Large mods usually contains a lot of different content and setting author param with elaborate pictures or structured text could be difficult to maintain. To prevent this, they can put mod's CfgMods class in author param instead of actual text and system then automatically replaces it with author param defined in CfgMods.

```
class CfgMods
{
	class MyMod
	{
		author = "<t size='2'>Me</t>";
	};
};
class CfgVehicles
{
	class MyVehicle
	{
		// --- MyMod is found in CfgMods and it is replaced by structured text defined there
		author = "MyMod";
	};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=Content_Authorship&oldid=340321>"

[Category](offline_stub "Special:Categories"):

* [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")