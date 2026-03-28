From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | CT_XLISTBOX (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

Sideways listbox with only one entry visible at a time. More similar to [CT_COMBO](CT_COMBO "CT COMBO"). This control should probably not be used at all because of its poor usability. The user has to click through all entries to find the correct one. Use [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX"), [CT_COMBO](CT_COMBO "CT COMBO") or [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") instead.

* [![A CT_XLISTBOX.](/wikidata/images/thumb/6/68/WuChaoRen_ctXListBox.png/240px-WuChaoRen_ctXListBox.png)](offline_stub "A CT_XLISTBOX.")

  A CT_XLISTBOX.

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
#define CT_XLISTBOX 42
```

### A

#### arrowEmpty

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
arrowEmpty = "\A3\ui_f\data\gui\cfg\slider\arrowEmpty_ca.paa";
```

#### arrowFull

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
arrowFull = "\A3\ui_f\data\gui\cfg\slider\arrowFull_ca.paa";
```

### B

#### border

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
border = "\A3\ui_f\data\gui\cfg\slider\border_ca.paa";
```

### C

#### color

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
color[] = {1,1,1,0.6};
```

#### colorActive

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorActive[] = {1,1,1,1};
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

#### colorPictureSelected

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPictureSelected[] = {1,1,1,1};
```

#### colorSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelect[] = {0.95,0.95,0.95,1};
```

#### cycle

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
cycle = 1;
```

### I

#### Items

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   List of default items. Supports most [Listbox commands](offline_stub "Category:Command Group: GUI Control - ListBox") as a config entry.

```
class Items
{
	class Item0
	{
		text = "LOL";
		picture = "\a3\Ui_f\data\Map\Markers\Military\warning_CA.paa";
		color[] = {1,0,1,1};
		colorPicture[] = {0,1,1,1};
		data = "WTF";
		value = 42;
		default = 0;
	};
	class AnotherItem
	{
		text = "O RLY";
		default = 1;
	};
};
```

### S

#### soundSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
soundSelect[] = {"\A3\ui_f\data\sound\RscListbox\soundSelect",0.09,1};
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscXListBox

```
class RscXListBox
{
	deletable = 0;
	fade = 0;
	idc = -1;
	type = CT_XLISTBOX;
	x = 0.1;
	y = 0.1;
	color[] = {1,1,1,0.6};
	colorActive[] = {1,1,1,1};
	colorDisabled[] = {1,1,1,0.25};
	colorSelect[] = {0.95,0.95,0.95,1};
	colorText[] = {1,1,1,1};
	soundSelect[] =
	{
		"\A3\ui_f\data\sound\RscListbox\soundSelect",
		0.09,
		1
	};
	colorPicture[] = {1,1,1,1};
	colorPictureSelected[] = {1,1,1,1};
	colorPictureDisabled[] = {1,1,1,0.25};
	colorPictureRight[] = {1,1,1,1};
	colorPictureRightSelected[] = {1,1,1,1};
	colorPictureRightDisabled[] = {1,1,1,0.25};
	tooltipColorText[] = {1,1,1,1};
	tooltipColorBox[] = {1,1,1,1};
	tooltipColorShade[] = {0,0,0,0.65};
	style = ST_CENTER + LB_TEXTURES + SL_HORZ;
	shadow = 2;
	arrowEmpty = "\A3\ui_f\data\gui\cfg\slider\arrowEmpty_ca.paa";
	arrowFull = "\A3\ui_f\data\gui\cfg\slider\arrowFull_ca.paa";
	border = "\A3\ui_f\data\gui\cfg\slider\border_ca.paa";
	w = 0.14706;
	h = 0.039216;
	font = "RobotoCondensed";
	sizeEx = GUI_TEXT_SIZE_MEDIUM;
};
```

## Other examples

```
class _CT_XLISTBOX
{
  access = 0; // Control access (0 - ReadAndWrite, 1 - ReadAndCreate, 2 - ReadOnly, 3 - ReadOnlyVerified)
  idc = CT_XLISTBOX; // Control identification (without it, the control won't be displayed)
  type = CT_XLISTBOX; // Type is 42
  style = SL_HORZ + ST_CENTER + LB_TEXTURES; // Style
  default = 0; // Control selected by default (only one within a display can be used)
  blinkingPeriod = 0; // Time in which control will fade out and back in. Use 0 to disable the effect.

  x = 12 * GUI_GRID_CENTER_W + GUI_GRID_CENTER_X; // Horizontal coordinates
  y = 17 * GUI_GRID_CENTER_H + GUI_GRID_CENTER_Y; // Vertical coordinates
  w = 10 * GUI_GRID_CENTER_W; // Width
  h = 1 * GUI_GRID_CENTER_H; // Height

  color[] = {1,1,1,1}; // Arrow color
  colorActive[] = {1,0.5,0,1}; // Selected arrow color

  sizeEx = GUI_GRID_CENTER_H; // Text size
  font = GUI_FONT_NORMAL; // Font from CfgFontFamilies
  shadow = 0; // Shadow (0 - none, 1 - N/A, 2 - black outline)
  colorText[] = {1,1,1,1}; // Text color
  colorSelect[] = {1,0.5,0,1}; // Selected text color
  colorDisabled[] = {1,1,1,0.5}; // Disabled text color

  tooltip = "CT_XLISTBOX"; // Tooltip text
  tooltipColorShade[] = {0,0,0,1}; // Tooltip background color
  tooltipColorText[] = {1,1,1,1}; // Tooltip text color
  tooltipColorBox[] = {1,1,1,1}; // Tooltip frame color

  arrowEmpty = "\A3\ui_f\data\gui\cfg\slider\arrowEmpty_ca.paa"; // Arrow
  arrowFull = "\A3\ui_f\data\gui\cfg\slider\arrowFull_ca.paa"; // Arrow when clicked on
  border = "\A3\ui_f\data\gui\cfg\slider\border_ca.paa"; // Fill texture

  soundSelect[] = {"\A3\ui_f\data\sound\RscListbox\soundSelect",0.09,1}; // Sound played when an item is selected

  onCanDestroy = "systemChat str ['onCanDestroy',_this]; true";
  onDestroy = "systemChat str ['onDestroy',_this]; false";
  onSetFocus = "systemChat str ['onSetFocus',_this]; false";
  onKillFocus = "systemChat str ['onKillFocus',_this]; false";
  onKeyDown = "systemChat str ['onKeyDown',_this]; false";
  onKeyUp = "systemChat str ['onKeyUp',_this]; false";
  onMouseButtonDown = "systemChat str ['onMouseButtonDown',_this]; false";
  onMouseButtonUp = "systemChat str ['onMouseButtonUp',_this]; false";
  onMouseButtonClick = "systemChat str ['onMouseButtonClick',_this]; false";
  onMouseButtonDblClick = "systemChat str ['onMouseButtonDblClick',_this]; false";
  onMouseZChanged = "systemChat str ['onMouseZChanged',_this]; false";
  onMouseMoving = "";
  onMouseHolding = "";

  onLBSelChanged = "systemChat str ['onLBSelChanged',_this]; false";
  onLBDblClick = "systemChat str ['onLBDblClick',_this]; false";
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_XLISTBOX&oldid=258316>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")