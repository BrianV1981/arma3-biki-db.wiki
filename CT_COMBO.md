From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | CT_COMBO (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

A drop down menu. Compared to a [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") or [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") it can display many items without taking a lot of space. Disadvantage is that the user has to interact first with the control so see multiple entries.

* [![A normal CT_COMBO](/wikidata/images/thumb/1/1b/CT_COMBO.jpg/215px-CT_COMBO.jpg)](offline_stub "A normal CT_COMBO")

  A normal CT_COMBO
* [![A CT_COMBO can have a picture on the right and on the left](/wikidata/images/thumb/8/83/CT_COMBO_PICTURE_RIGHT.jpg/240px-CT_COMBO_PICTURE_RIGHT.jpg)](offline_stub "A CT_COMBO can have a picture on the right and on the left")

  A CT_COMBO can have a picture on the right and on the left
* [![Tooltips are also no problem](/wikidata/images/thumb/4/42/CT_COMBO_TOOLTIP.jpg/240px-CT_COMBO_TOOLTIP.jpg)](offline_stub "Tooltips are also no problem")

  Tooltips are also no problem

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Commands: Listbox](offline_stub "Category:Command Group: GUI Control - ListBox")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")
* [Events: Listbox](User_Interface_Event_Handlers#Listbox_events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_COMBO 4
```

### A

#### arrowEmpty

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Texture of the collapsed control.

```
arrowEmpty = "\A3\ui_f\data\GUI\RscCommon\rsccombo\arrow_combo_ca.paa";
```

#### arrowFull

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Texture of the expanded control.

```
arrowFull = "\A3\ui_f\data\GUI\RscCommon\rsccombo\arrow_combo_active_ca.paa";
```

### C

#### colorActive

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorActive[] = {1,0,0,1};
```

#### colorPicture

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPicture[] = {1,1,1,1};
```

#### colorPictureDisabled

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPictureDisabled[] = {1,1,1,0.25};
```

#### colorPictureRight

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPictureRight[] = {1,1,1,1};
```

#### colorPictureRightDisabled

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPictureRightDisabled[] = {1,1,1,0.25};
```

#### colorPictureRightSelected

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPictureRightSelected[] = {1,1,1,1};
```

#### colorPictureSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPictureSelect[] = {1,1,1,1};
```

#### colorPictureSelected

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPictureSelected[] = {1,1,1,1};
```

#### colorScrollbar

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorScrollbar[] = {1,0,0,1};
```

#### colorSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelect[] = {0,0,0,1};
```

#### colorSelect2Right

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelect2Right[] = {0,0,0,1};
```

#### colorSelectBackground

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelectBackground[] = {1,1,1,0.7};
```

#### colorSelectRight

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelectRight[] = {0,0,0,1};
```

#### colorTextRight

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorTextRight[] = {1,1,1,1};
```

#### ComboScrollBar

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The scrollbar that is visible when there are more elements than wholeHeight can display.

```
class ComboScrollBar
{
	color[] = {1,1,1,1};
	colorActive[] = {1,1,1,1};
	colorDisabled[] = {1,1,1,0.3};
	thumb = "\A3\ui_f\data\gui\cfg\scrollbar\thumb_ca.paa";
	arrowEmpty = "\A3\ui_f\data\gui\cfg\scrollbar\arrowEmpty_ca.paa";
	arrowFull = "\A3\ui_f\data\gui\cfg\scrollbar\arrowFull_ca.paa";
	border = "\A3\ui_f\data\gui\cfg\scrollbar\border_ca.paa";
	shadow = 0;
	scrollSpeed = 0.06;
	width = 0;
	height = 0;
	autoScrollEnabled = 0;
	autoScrollSpeed = -1;
	autoScrollDelay = 5;
	autoScrollRewind = 0;
};
```

### E

#### ExtendedTooltip

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
class ExtendedTooltip
{
	size = "0.028 * SafezoneH";
	colorPremium[] = {1,0.502,0,1};
	deletable = 0;
	fade = 0;
	access = 0;
	type = 13;
	idc = -1;
	style = 0;
	colorText[] = {1,1,1,1};
	class Attributes
	{
		font = "RobotoCondensed";
		color = "#ffffff";
		colorLink = "#D09B43";
		align = "left";
		shadow = 1;
	};
	x = 0;
	y = 0;
	h = 0.035;
	w = 0.1;
	text = "";
	shadow = 1;
};
```

### F

#### from

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Probably used in conjunction with to

```
from = 1982;
```

### G

#### gridType

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
gridType = "scaling";
```

### I

#### Items

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   List of entries.

| Items | | |
| --- | --- | --- |
| Name | Type | Remark |
| **text** | [String](String "String") | Displayed text (equal to [lbAdd](lbAdd "lbAdd")) |
| **value** | [Number](Number "Number") | Value of the entry (equal to [lbSetValue](lbSetValue "lbSetValue")) |
| **data** | [String](String "String") | Data of the entry (equal to [lbSetData](lbSetData "lbSetData")) |
| **picture** | [String](String "String") | Picture displayed on the left (equal to [lbSetPicture](lbSetPicture "lbSetPicture")) |
| **pictureRight** | [String](String "String") | Picture displayed on the right (equal to [lbSetPictureRight](lbSetPictureRight "lbSetPictureRight")) |
| **default** | [Number](Number "Number") | Sets this entry as the by default selected (equal to [lbSetCurSel](lbSetCurSel "lbSetCurSel")) |
| **color** | [Color (RGBA)](Color "Color") | Text color of the entry (equal to [lbSetColor](lbSetColor "lbSetColor")) |
| **tooltip** | [String](String "String") | Tooltip of the entry (equal to [lbSetTooltip](lbSetTooltip "lbSetTooltip")) |

```
class Items
{
	class Alphabet
	{
		text = "Sort alphabetically";
		default = 1;
	};
	class Mod
	{
		text = "Sort by mod";
	};
};
```

### M

#### maxHistoryDelay

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
maxHistoryDelay = 1;
```

### R

#### rows

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
rows = 2;
```

### S

#### soundCollapse

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Sound played when the combobox is collapsed.

```
soundCollapse[] = {"\A3\ui_f\data\sound\RscCombo\soundCollapse",0.1,1};
```

#### soundExpand

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Sound played when the combobox is expanded

```
soundExpand[] = {"\A3\ui_f\data\sound\RscCombo\soundExpand",0.1,1};
```

#### soundSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Sound played when an item from the combobox is selected.

```
soundSelect[] = {"\A3\ui_f\data\sound\RscCombo\soundSelect",0.1,1};
```

### T

#### to

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Probably used in conjunction with from

```
to = 2050;
```

### W

#### wholeHeight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Limits the height of the expanded combobox.

Number example:

```
wholeHeight = 0.45;
```

String example:

```
wholeHeight = "12 * 	5 * (pixelH * pixelGrid * 	0.50)";
```

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with class SomeClass;


---

**Missions:** Since Arma 3 v2.02 one can use [import](import__Config_ "import (Config)") SomeClass; to initialise a class. In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into [description.ext](Description.ext "Description.ext").

### RscCombo

```
class RscCombo
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_COMBO;
	colorSelect[] = {0,0,0,1};
	colorText[] = {1,1,1,1};
	colorBackground[] = {0,0,0,1};
	colorScrollbar[] = {1,0,0,1};
	colorDisabled[] = {1,1,1,0.25};
	colorPicture[] = {1,1,1,1};
	colorPictureSelected[] = {1,1,1,1};
	colorPictureDisabled[] = {1,1,1,0.25};
	colorPictureRight[] = {1,1,1,1};
	colorPictureRightSelected[] = {1,1,1,1};
	colorPictureRightDisabled[] = {1,1,1,0.25};
	colorTextRight[] = {1,1,1,1};
	colorSelectRight[] = {0,0,0,1};
	colorSelect2Right[] = {0,0,0,1};
	tooltipColorText[] = {1,1,1,1};
	tooltipColorBox[] = {1,1,1,1};
	tooltipColorShade[] = {0,0,0,0.65};
	soundSelect[] =
	{
		"\A3\ui_f\data\sound\RscCombo\soundSelect",
		0.1,
		1
	};
	soundExpand[] =
	{
		"\A3\ui_f\data\sound\RscCombo\soundExpand",
		0.1,
		1
	};
	soundCollapse[] =
	{
		"\A3\ui_f\data\sound\RscCombo\soundCollapse",
		0.1,
		1
	};
	maxHistoryDelay = 1;
	class ComboScrollBar : ScrollBar
	{
		color[] = {1,1,1,1};
	};
	style = ST_MULTI + ST_NO_RECT;
	font = "RobotoCondensed";
	sizeEx = GUI_TEXT_SIZE_MEDIUM;
	shadow = 0;
	x = 0;
	y = 0;
	w = 0.12;
	h = 0.035;
	colorSelectBackground[] = {1,1,1,0.7};
	arrowEmpty = "\A3\ui_f\data\GUI\RscCommon\rsccombo\arrow_combo_ca.paa";
	arrowFull = "\A3\ui_f\data\GUI\RscCommon\rsccombo\arrow_combo_active_ca.paa";
	wholeHeight = 0.45;
	colorActive[] = {1,0,0,1};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_COMBO&oldid=351463>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")