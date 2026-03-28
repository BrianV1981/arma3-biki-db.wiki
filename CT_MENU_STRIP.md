From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | CT_MENU_STRIP (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

Control with expandable sublists. The top bar in 3den uses this CT.

* [![CT_MENU_STRIP in Eden Editor.](/wikidata/images/thumb/0/04/a3_ct_menu_strip.jpg/240px-a3_ct_menu_strip.jpg)](offline_stub "CT_MENU_STRIP in Eden Editor.")

  CT_MENU_STRIP in [Eden Editor](offline_stub "Category:Eden Editor").

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Commands: Menu](offline_stub "Category:Command Group: GUI Control - Menu")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_MENU_STRIP 47
```

### A

#### arrow

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Icon used to navigate from second to third level.

```
arrow = "\a3\3DEN\Data\Controls\ctrlMenu\arrow_ca.paa";
```

### C

#### colorBorder

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the border drawn around the menu strip and the flyout.

```
colorBorder[] = { 0, 0, 0, 0 };
```

#### colorPicture

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Default picture color.

```
colorPicture[] = { 1, 1, 1, 1 };
```

#### colorPictureDisabled

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Picture color when menu strip is disabled.

```
colorPictureDisabled[] = { 1, 1, 1, 0.5 };
```

#### colorPictureSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Picture color when entry is selected. All levels!

```
colorPictureSelect[] = { 0, 0, 0, 1 };
```

#### colorSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Text color when entry is selected. All levels!

```
colorSelect[] = { 0, 0, 0, 1 };
```

#### colorSelectBackground

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Background color when entry is selected. Only sub first level.

```
colorSelectBackground[] = {
	"(profileNamespace getVariable ['GUI_BCG_RGB_R', 0.77])",
	"(profileNamespace getVariable ['GUI_BCG_RGB_G', 0.51])",
	"(profileNamespace getVariable ['GUI_BCG_RGB_B', 0.08])",
	1
};
```

#### colorStripBackground

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Background color.

```
colorStripBackground[] = { 0, 0, 0, 0 };
```

#### colorStripDisabled

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Does not seem to do anything.

```
colorStripDisabled[] = { 1, 1, 1, 0.25 };
```

#### colorStripSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Does not seem to do anything.

```
colorStripSelect[] = { 0, 0, 0, 1 };
```

#### colorStripSelectBackground

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Background color when entry is selected. First level only!

```
colorStripSelectBackground[] = {
	"(profileNamespace getVariable ['GUI_BCG_RGB_R', 0.77])",
	"(profileNamespace getVariable ['GUI_BCG_RGB_G', 0.51])",
	"(profileNamespace getVariable ['GUI_BCG_RGB_B', 0.08])",
	1
};
```

#### colorStripText

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Text color

```
colorStripText[] = { 1, 1, 1, 1 };
```

### I

#### Items

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   List of entries ordered in subclasses. The Default class needs to be defined.

```
class Items
{
	items[] = { "MissionNew" }; // First level entries
	class MissionNew
	{
		action = "systemChat str _this"; 									// Action that is called when entry is selected. _this contains the control and the path to the entry e.g. [control#10, [0, 1, 5]]
		data = "Data";														// Data, see menuSetData, menuData. String only. If set in Eden Editor it means that the functionality is handle in engine
		default = "true";													// Sets the default state of the entry. Needs type property to be defined
		opensNewWindow = 1;													// ... is added to the action, indicating that a new window will be opened. In this example, displayed text would be "New..."
		picture = "\a3\3DEN\Data\Displays\Display3DEN\ToolBar\new_ca.paa";	// Picture displayed to the left
		shortcuts[] = {"512 + 0x31"};										// Shortcut that will automatically execute attached action
		text = "New";														// Text displayed
		type = "Checkbox2";													// Control type used for indicating the selection state. Only "Checkbox" seems to work
		value = 1337;														// Value, see menuSetValue, menuValue. Number only
		weblink = "https:// arma3.com/";									// URL, see menuSetURL, menuURL
	};

	class Default; // Default entry. Needs to be defined otherwise error is shown upon creation of the display
	class Separator; // Needs to be defined to create a separator
};
```

#### itemSpacingH

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Vertical distance between two entries. Will cause icons and text to not be aligned anymore if anything else than default value is used. Real use is unknown and should probably not be changed.

```
itemSpacingH = 0.01;
```

#### itemSpacingW

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Horizontal distance between two entries. (Seems to have no effect)

```
itemSpacingW = 0.01;
```

### P

#### pictureCheckboxDisabled

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Icon shown if entry was disabled. Seems to have no effect since there is no way to disable an entry.

```
pictureCheckboxDisabled = "#(argb,8,8,3)color(0,0,0,0)";
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

## Other Examples

```
class MenuStrip
{
	idc = 120;
	type = CT_MENU_STRIP;
	colorStripBackground[] = { 0, 0, 0, 1 };
	colorStripText[] = { 1, 1, 1, 1 };
	colorStripSelect[] = { 0, 0, 0, 1 };
	colorStripSelectBackground[] =
	{
		"(profilenamespace getvariable ['GUI_BCG_RGB_R', 0.77])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_G', 0.51])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_B', 0.08])",
		1
	};

	colorStripDisabled[] = { 1, 1, 1, 0.25 };
	x = "safezoneX";
	y = "safezoneY";
	w = "safezoneW - 	5 * (pixelW * pixelGrid * 0.50)";
	h = "5 * (pixelH * pixelGrid * 0.50)";
	colorStripBackground[] = { 0, 0, 0, 0 };
	colorBackground[] = { 0.1, 0.1, 0.1, 1 };
	font = "RobotoCondensedLight";
	colorBorder[] = { 0, 0, 0, 0 };
	colorText[] = { 1, 1, 1, 1 };
	colorSelect[] = { 0, 0, 0, 1 };
	colorSelectBackground[] =
	{
		"(profilenamespace getvariable ['GUI_BCG_RGB_R', 0.77])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_G', 0.51])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_B', 0.08])",
		1
	};
	colorDisabled[] = { 1, 1, 1, 0.25 };
	colorPicture[] = { 1, 1, 1, 1 };
	colorPictureSelect[] = { 0, 0, 0, 1 };
	colorPictureDisabled[] = { 1, 1, 1, 0.5 };
	arrow = "\a3\3DEN\Data\Controls\ctrlMenu\arrow_ca.paa";
	rowHeight = 0;
	itemSpacingW = 0.0099999998;
	itemSpacingH = 0.0099999998;
	pictureCheckboxEnabled = "\a3\3DEN\Data\Controls\CtrlMenu\pictureCheckboxEnabled_ca.paa";
	pictureCheckboxDisabled = "#(argb,8,8,3)color(0,0,0,0)";
	pictureRadioEnabled = "\a3\3DEN\Data\Controls\CtrlMenu\pictureRadioEnabled_ca.paa";
	pictureRadioDisabled = "#(argb,8,8,3)color(0,0,0,0)";
	class Items
	{
		items[] =
		{
			"entry1",
			"entry2",
			"entry3",
		};

		class entry1
		{
			text = "First Entry";
			items[] =
			{
				"sub1_1",
				"sub1_2"
			};
		};

		class sub1_1
		{
			text = "First Sub Entry";
			action = "systemchat ""Sub entry one."";";
		};

		class sub1_2
		{
			text = "Second Sub Entry";
		};

		class entry2
		{
			text = "Entry 2, no sub menu";
			action = "systemchat ""Entry 2."";";
		};

		class entry3
		{
			text = "Fancy entry 3";
			action = "systemchat ""Entry 3."";";
			data = "CustomData";
			shortcuts[] =
			{
				"512 + 0x31" // CTRL+N
			};

			picture = "\a3\3DEN\Data\Displays\Display3DEN\ToolBar\new_ca.paa";
		};

		class Default;
		class Separator;
	};
};
```

```
class RscMenuStrip
{
	idd = -1;
	movingEnable = true;
	enableSimulation = true;
	onLoad = "";
	onUnload = "";
	class Controls
	{
		class MenuStrip : ctrlMenuStrip
		{
			idc = 1000;
			x = safeZoneX;
			y = (safeZoneY + (safezoneH * 0.132));
			w =  safezoneW;
			h = (safezoneH  * 0.03);
			class Items
			{
				items[] = // First Level Entries, when editing an existing menu strip, one can use the += operator to add new entries without overwriting the old ones
				{
					"Menu1",
					"Menu2"
				};

	 			class Menu1
				{
					text = "Menu 1";
					items[] = // Second Level Entries
					{
						"WebLink"
					};
				};

				class Menu2
				{
					text = "Menu 2";
					items[] = // Second Level Entries
					{
						"SayHello",
						"PlayMusic"
					};
				};

				class WebLink
				{
					text = "Go to Arma 3 Webpage"; // Display name of menu entry
					picture = "\A3\Ui_f\data\Logos\arma3_white_ca.paa"; // Picture shown in front of text
					weblink = "https:// arma3.com/"; // Opens a web page in default webbrowser
					opensNewWindow = 1; // Adds ... after text, indicating that this menu entry will open a new display
				};

				class SayHello
				{
					text = "Say Hello";
					action = "systemChat 'Hello World!'"; // Code executed when entry is clicked
				};

				class PlayMusic
				{
					text = "Play Music";
					picture = "\a3\Modules_F_Curator\Data\portraitMusic_ca.paa";
					action = "playMusic 'Track15_MainTheme'";
				};

				class Default;
				class Separator;
			};
		};
	};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_MENU_STRIP&oldid=377981>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")