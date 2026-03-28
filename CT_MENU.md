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
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | CT_MENU (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

[Eden Editor](offline_stub "Category:Eden Editor") context menu which is opened with right click. Same problems as [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU"). When created as part of class controls it is visible and functional until clicked on/clicked on another part of the display and thereupon deleted. When listed as an independed class similar to controls and controlsBackground, like in 3den, it is not created at all. Also, the menu commands ([menuAdd](menuAdd "menuAdd"), [menuSize](menuSize "menuSize"), etc) don't seem to work on it.

* [![Eden Editor right click menu](/wikidata/images/thumb/d/dc/a3_ct_menu.jpg/240px-a3_ct_menu.jpg)](offline_stub "Eden Editor right click menu")

  [Eden Editor](offline_stub "Category:Eden Editor") right click menu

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
#define CT_MENU 46
```

### A

#### arrow

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Path to .paa file or procedural texture.

```
arrow = "";
```

### I

#### itemSpacingH

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
itemSpacingH = 0;
```

#### itemSpacingW

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
itemSpacingW = 0;
```

#### Items

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   First entry is an items[] array listing all entry classes. Afterwards come the entry classes themselves. There has to be a Default class. See [Eden Editor: Entity Context Menu](Eden_Editor__Entity_Context_Menu "Eden Editor: Entity Context Menu") for more information.

| Properties | | |
| --- | --- | --- |
| Name | Type | Remark |
| Entry | class | Name can be anything |

**Custom Items Class**

| Properties | | |
| --- | --- | --- |
| Name | Type | Remark |
| text | string |  |
| action | string | Has to contain valid sqf command(s) |
| conditionShow | string | [Simple Expression](Simple_Expression "Simple Expression"). Refer to [Eden Editor: Entity Context Menu](Eden_Editor__Entity_Context_Menu "Eden Editor: Entity Context Menu") |

```
class Items
{
	items[]=
	{
		"entry1",
		"entry2"
	};
	class Separator
	{
		value=0;
	};
	class entry1
	{
		text = "My first entry";
		action = "systemchat ""Selected first entry."";";
		conditionShow="hoverObject";
	};
	class entry2
	{
		text = "My second entry";
		action = "systemchat ""Selected second entry."";";
		conditionShow="1";
	};
	class Default
	{
		text="";
		data="Empty";
		enable=0;
	};
};
```

### P

#### pictureCheckboxEnabled

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Path to .paa file or procedural texture.

```
pictureCheckboxEnabled = "";
```

#### pictureCheckboxDisabled

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Path to .paa file or procedural texture.

```
pictureCheckboxDisabled = "";
```

#### pictureRadioEnabled

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Path to .paa file or procedural texture.

```
pictureRadioEnabled = "";
```

#### pictureRadioDisabled

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Path to .paa file or procedural texture.

```
pictureRadioDisabled = "";
```

### R

#### rowHeight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
rowHeight = 0.025;
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use c"Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

None

## Other Examples

```
class ContextMenu
{
	idc=1100;
	type=CT_MENU;
	shadow=1;
	sizeEx="4.32 * (1 / (getResolution select 3)) * pixelGrid * 0.5";
	font="RobotoCondensedLight";
	colorBorder[]={0,0,0,0};
	colorBackground[]={0.1,0.1,0.1,1};
	colorText[]={1,1,1,1};
	colorSelect[]={0,0,0,1};
	colorSelectBackground[]=
	{
		"(profilenamespace getvariable ['GUI_BCG_RGB_R',0.77])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_G',0.51])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_B',0.08])",
		1
	};
	colorDisabled[]={1,1,1,0.25};
	colorPicture[]={1,1,1,1};
	colorPictureSelect[]={0,0,0,1};
	colorPictureDisabled[]={1,1,1,0.5};
	arrow="\a3\3DEN\Data\Controls\ctrlMenu\arrow_ca.paa";
	rowHeight=0;
	itemSpacingW=0.0099999998;
	itemSpacingH=0.0099999998;
	pictureCheckboxEnabled="\a3\3DEN\Data\Controls\CtrlMenu\pictureCheckboxEnabled_ca.paa";
	pictureCheckboxDisabled="#(argb,8,8,3)color(0,0,0,0)";
	pictureRadioEnabled="\a3\3DEN\Data\Controls\CtrlMenu\pictureRadioEnabled_ca.paa";
	pictureRadioDisabled="#(argb,8,8,3)color(0,0,0,0)";
	class Items
	{
		items[]=
		{
			"entry1",
			"entry2"
		};
		class Separator
		{
			value=0;
		};
		class entry1
		{
			text = "My first entry";
			action = "systemchat ""Selected first entry."";";
			conditionShow="hoverObject";
		};
		class entry2
		{
			text = "My second entry";
			action = "systemchat ""Selected second entry."";";
			conditionShow="1";
		};
		class Default
		{
			text="";
			data="Empty";
			enable=0;
		};
	};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_MENU&oldid=342185>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")