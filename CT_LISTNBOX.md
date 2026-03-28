From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | CT_LISTNBOX (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

Similar to [CT_LISTBOX](CT_LISTBOX "CT LISTBOX"). Additionally this control supports multiple columns which all have their own text, data and value. Another feature is the ability to define [idcLeft](#idcLeft) and [idcRight](#idcRight) to add buttons to the currently selected row.

⚠

CT_LISTNBOX controls frequently cause unexpected issues with other controls if idcLeft and idcRight are set to -1. Use other values for idcLeft and idcRight to avoid these issues.

* [![The Arsenal uses CT_LISTNBOX for example.](/wikidata/images/thumb/e/e2/a3_arsenal_loadout_save.png/240px-a3_arsenal_loadout_save.png)](offline_stub "The Arsenal uses CT_LISTNBOX for example.")

  The Arsenal uses CT_LISTNBOX for example.
* [![This Arsenal control utilizes the abbility of CT_LISTNBOX to add buttons to rows.](/wikidata/images/thumb/e/e9/CT_LISTNBOX_buttons.jpg/149px-CT_LISTNBOX_buttons.jpg)](offline_stub "This Arsenal control utilizes the abbility of CT_LISTNBOX to add buttons to rows.")

  This Arsenal control utilizes the abbility of CT_LISTNBOX to add buttons to rows.
* [![Example for a CT_LISTNBOX with an image as the first column.](/wikidata/images/thumb/c/cc/WuChaoRen_000.png/240px-WuChaoRen_000.png)](offline_stub "Example for a CT_LISTNBOX with an image as the first column.")

  Example for a CT_LISTNBOX with an image as the first column.
* [![WuChaoRen 001.png](/wikidata/images/thumb/d/d5/WuChaoRen_001.png/240px-WuChaoRen_001.png)](offline_stub)
* [![CT_LISTNBOX with a column that is moved to the middle of the control.](/wikidata/images/thumb/e/e9/WuChaoRen_002.png/240px-WuChaoRen_002.png)](offline_stub "CT_LISTNBOX with a column that is moved to the middle of the control.")

  CT_LISTNBOX with a column that is moved to the middle of the control.
* [![WuChaoRen 003.png](/wikidata/images/thumb/d/db/WuChaoRen_003.png/240px-WuChaoRen_003.png)](offline_stub)

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Commands: ListNBox](offline_stub "Category:Command Group: GUI Control - ListNBox")
* [Commands: Listbox](offline_stub "Category:Command Group: GUI Control - ListBox")
* [BIS_fnc_initListNBoxSorting](BIS_fnc_initListNBoxSorting "BIS fnc initListNBoxSorting")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")
* [Events: Listbox](User_Interface_Event_Handlers#Listbox_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_LISTNBOX 102
```

### A

#### arrowEmpty

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
arrowEmpty = "#(argb,8,8,3)color(1,1,1,1)";
```

#### arrowFull

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
arrowFull = "#(argb,8,8,3)color(1,1,1,1)";
```

#### autoScrollDelay

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
autoScrollDelay = 5;
```

#### autoScrollRewind

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
autoScrollRewind = 0;
```

#### autoScrollSpeed

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
autoScrollSpeed = -1;
```

### C

#### canDrag

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
canDrag = 1;
```

#### color

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
color[] = {0.95,0.95,0.95,1};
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

#### colorPictureSelected

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPictureSelected[] = {1,1,1,1};
```

#### colorPlayerItem

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPlayerItem[] = {1,1,1,1};
```

#### colorScrollbar

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorScrollbar[] = {0.95,0.95,0.95,1};
```

#### colorSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelect[] = {1,1,1,1};
```

#### colorSelect2

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelect2[] = {0,0,0,1};
```

#### colorSelect2Right

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelect2Right[] = {1,1,1,1};
```

#### colorSelectBackground

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelectBackground[] = {1,1,1,0.25};
```

#### colorSelectBackground2

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelectBackground2[] = {1,1,1,0.3};
```

#### colorSelectRight

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelectRight[] = {1,1,1,1};
```

#### colorShadow

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorShadow[] = {0,0,0,0.5};
```

#### columns

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Define the left starting position of each column. The values are offsets ratios (not spacing ratios). Tip: Use {-0.01} in first column to fix unwanted offset, if desired.

```
columns[] = {"7.2 * (((safezoneW / safezoneH) min 1.2) / 40) + (safezoneX)","15.8 * (((safezoneW / safezoneH) min 1.2) / 40) + (safezoneX)"};
```

### D

#### disableOverflow

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Don't allow text to continue in next column.

```
disableOverflow = 1;
```

#### drawSideArrows

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Each row can be linked to 2 arrow buttons which are shown on the left and right of the row.

⚠

drawSideArrows attribute is irrelevant and does not control the appearance of the left and right arrows/buttons despite the intention, and it could be ignored all together. Instead, [idcLeft](#idcLeft) and [idcRight](#idcRight) attributes control these arrows/buttons.

```
drawSideArrows = 1;
```

### I

#### idcLeft

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The IDC of the control to be used for the left control that shows up in the selected row.

⚠

Buttons will only be drawn if **both** idcLeft and idcRight are defined. Furthermore, the position of the first column needs to be adjusted so that the button does not overlap with the text. The button's height will be adjusted to the rowHeight property of the CT_LISTNBOX and the button's x, y, w and h properties can be set to -1.

⚠

-1 is a valid idc for this attribute!

```
idcLeft = 24468;
```

#### idcRight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The IDC of the control to be used for the right control that shows up in the selected row.

⚠

-1 is a valid idc for this attribute!

```
idcRight = 24469;
```

#### idcx

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Used in the Arsenal, can be ignored.

```
idcx = 984;
```

#### Items

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   List of default items. See [CT_COMBO#Items](CT_COMBO#Items "CT COMBO") for more details.

```
class Items
{
	class Presence
	{
		text = "";
		value = 1;
		data = "value";
	};
	class Name
	{
		text = "Name";
		value = -1;
	};
	class Author
	{
		text = "Author";
		value = -1;
	};
};
```

### L

#### ListScrollBar

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
class ListScrollBar
{
	color[] = {1,1,1,0.6};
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

### M

#### maxHistoryDelay

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
maxHistoryDelay = 1;
```

#### MuteCheckBoxTemplate

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
class MuteCheckBoxTemplate
{
	x = 0;
	y = 0;
	w = "0.8 * (((safezoneW / safezoneH) min 1.2) / 40)";
	h = "0.8 * ((((safezoneW / safezoneH) min 1.2) / 1.2) / 25)";
	textureChecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_ca.paa";
	textureUnchecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_crossed_ca.paa";
	textureFocusedChecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_ca.paa";
	textureFocusedUnchecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_crossed_ca.paa";
	textureHoverChecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_ca.paa";
	textureHoverUnchecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_crossed_ca.paa";
	texturePressedChecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_ca.paa";
	texturePressedUnchecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_crossed_ca.paa";
	textureDisabledChecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_ca.paa";
	textureDisabledUnchecked = "\A3\Ui_f\data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_crossed_ca.paa";
	idc = -1;
	type = 77;
	deletable = 0;
	style = 0;
	checked = 0;
	color[] = {1,1,1,0.7};
	colorFocused[] = {1,1,1,1};
	colorHover[] = {1,1,1,1};
	colorPressed[] = {1,1,1,1};
	colorDisabled[] = {1,1,1,0.2};
	colorBackground[] = {0,0,0,0};
	colorBackgroundFocused[] = {0,0,0,0};
	colorBackgroundHover[] = {0,0,0,0};
	colorBackgroundPressed[] = {0,0,0,0};
	colorBackgroundDisabled[] = {0,0,0,0};
	tooltipColorText[] = {1,1,1,1};
	tooltipColorBox[] = {1,1,1,1};
	tooltipColorShade[] = {0,0,0,0.65};
	soundEnter[] = {"",0.1,1};
	soundPush[] = {"",0.1,1};
	soundClick[] = {"",0.1,1};
	soundEscape[] = {"",0.1,1};
};
```

### P

#### padding

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
padding = 0.004;
```

#### period

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Time it takes to pulsate between the select colors.

```
period = 1.2;
```

### R

#### rowHeight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The height of a single row.

Number example:

```
rowHeight = 0;
```

String example:

```
rowHeight = "((((safezoneW / safezoneH) min 1.2) / 1.2) / 25)";
```

#### rows

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
rows = 25;
```

### S

#### selectWithRMB

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Enable row selection with the right mouse button.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 v2.00.

```
selectWithRMB = 0;
```

#### shadowPictureLeft

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
shadowPictureLeft = 0;
```

#### shadowPictureRight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
shadowPictureRight = 0;
```

#### shadowTextLeft

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
shadowTextLeft = 0;
```

#### shadowTextRight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
shadowTextRight = 0;
```

#### soundSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
soundSelect[] = {"",0.1,1};
```

#### soundSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
soundSelect[] = {"",0.1,1};
```

### T

#### tooltipPerColumn

Type
:   [Boolean](TokenNameValueTypes "TokenNameValueTypes")

Description
:   If set to [true](true "true"), each cell can have a different tooltip. (Optional - default: [false](false "false"))

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 v2.01.147037.

```
tooltipPerColumn = true;
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscListNBox

```
class RscListNBox
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_LISTNBOX;
	rowHeight = 0;
	colorText[] = {1,1,1,1};
	colorScrollbar[] = {0.95,0.95,0.95,1};
	colorSelect[] = {0,0,0,1};
	colorSelect2[] = {0,0,0,1};
	colorSelectBackground[] = {0.95,0.95,0.95,1};
	colorSelectBackground2[] = {1,1,1,0.5};
	colorBackground[] = {0,0,0,1};
	maxHistoryDelay = 1;
	soundSelect[] =
	{
		"",
		0.1,
		1
	};
	autoScrollSpeed = -1;
	autoScrollDelay = 5;
	autoScrollRewind = 0;
	arrowEmpty = "#(argb,8,8,3)color(1,1,1,1)";
	arrowFull = "#(argb,8,8,3)color(1,1,1,1)";
	drawSideArrows = 0;
	columns[] = {0.3,0.6,0.7};
	idcLeft = -1;
	idcRight = -1;
	class ListScrollBar : ScrollBar
	{
	};
	style = ST_MULTI;
	shadow = 0;
	font = "RobotoCondensed";
	sizeEx = GUI_TEXT_SIZE_MEDIUM;
	color[] = {0.95,0.95,0.95,1};
	colorDisabled[] = {1,1,1,0.25};
	colorPicture[] = {1,1,1,1};
	colorPictureSelected[] = {1,1,1,1};
	colorPictureDisabled[] = {1,1,1,1};
	period = 1.2;
	x = 0;
	y = 0;
	w = 0.3;
	h = 0.3;
	class ScrollBar : ScrollBar
	{
	};
};
```

## Other Examples

```
class RscListNBox
{
  access = 0;
  type = CT_LISTNBOX;// 102;
  style =ST_MULTI;
  w = 0.4;   h = 0.4;
  font = "TahomaB";
  sizeEx = 0.04;
  colorText[] = {0.8784, 0.8471, 0.651, 1};
  colorBackground[] = {0, 0, 0, 1};
  autoScrollSpeed = -1;
  autoScrollDelay = 5;
  autoScrollRewind = 0;
  arrowEmpty = "#(argb,8,8,3)color(1,1,1,1)";
  arrowFull = "#(argb,8,8,3)color(1,1,1,1)";
  columns[] = {0.3, 0.6, 0.7};
  color[] = {1, 1, 1, 1};
  colorScrollbar[] = {0.95, 0.95, 0.95, 1};
  colorSelect[] = {0.95, 0.95, 0.95, 1};
  colorSelect2[] = {0.95, 0.95, 0.95, 1};
  colorSelectBackground[] = {0, 0, 0, 1};
  colorSelectBackground2[] = {0.8784, 0.8471, 0.651, 1};
  drawSideArrows = 0;
  idcLeft = -1;
  idcRight = -1;
  maxHistoryDelay = 1;
  rowHeight = 0;
  soundSelect[] = {"", 0.1, 1};
  period = 1;
  shadow = 2;
  class ScrollBar
  {
	arrowEmpty = "#(argb,8,8,3)color(1,1,1,1)";
	arrowFull = "#(argb,8,8,3)color(1,1,1,1)";
	border = "#(argb,8,8,3)color(1,1,1,1)";
	color[] = {1,1,1,0.6};
	colorActive[] = {1,1,1,1};
	colorDisabled[] = {1,1,1,0.3};
	thumb = "#(argb,8,8,3)color(1,1,1,1)";
  };
};
```

## Scripting Example

As for invisible data processing, [lnbAddArray](lnbAddArray "lnbAddArray"), [lnbAddColumn](lnbAddColumn "lnbAddColumn"), [lnbData](lnbData "lnbData"), [lnbGetColumnsPosition](lnbGetColumnsPosition "lnbGetColumnsPosition"), [lnbSetColumnsPos](lnbSetColumnsPos "lnbSetColumnsPos"), [lnbSetData](lnbSetData "lnbSetData"), [lnbSetText](lnbSetText "lnbSetText"), [lnbSetValue](lnbSetValue "lnbSetValue"), [lnbText](lnbText "lnbText") and [lnbValue](lnbValue "lnbValue") store data types into exact position of the CT_LISTNBOX with different spaces. Accessing data with coordinate command at nearly the same syntax:

// Set same value to one position of a Control
_ctrl <lnbSetData> [[0,0],"#1"];
<lnbSetColumnsPos> [102,[0,1],1];
_ctrl <lnbSetText> [[0,1], "#1"];
_ctrl <lnbSetValue> [[0,0],1];
// Accessing the value disregard affecting one another
_ctrl <lnbData> [0,0]; // "#1"
<lnbGetColumnsPosition> _ctrl; // [1];
_ctrl <lnbText> [0,0]; // "#1"
_ctrl <lnbValue> [0,0]; // 1

For a direct visible control over CT_LISTNBOX:

| Code | Pictures |
| --- | --- |
| [_CT_LISTNBOX] <spawn> { <disableSerialization>; <params> ["_CT_LISTNBOX"]; { _CT_LISTNBOX <lnbAddRow> [<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "displayNameShort"), <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "displayName")]; _CT_LISTNBOX <lnbSetPicture> [[_foreachIndex, 0],<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "texture")]; } <forEach> ("true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgRanks")); _CT_LISTNBOX <lnbSetCurSelRow> 0; <private> _current [=](a___b) <lnbCurSelRow> _CT_LISTNBOX; <private> _color [=](a___b) _CT_LISTNBOX <lnbColor> [_current, 0]; _CT_LISTNBOX <lnbSetColor> [[_current, 1], [(_color <select> 0) [/](a___b) 2, 0, 0, 1]]; _CT_LISTNBOX <lnbDeleteColumn> 0; _CT_LISTNBOX <lnbDeleteRow> 1; <sleep> 1; <lnbClear> _CT_LISTNBOX; // Clear all items but control still remains just invisible }; | [WuChaoRen 000.png](offline_stub)   [WuChaoRen 001.png](offline_stub)   [WuChaoRen 002.png](offline_stub)   [WuChaoRen 003.png](offline_stub) |

## BIS_fnc_initListNBoxSorting Example

[BIS_fnc_initListNBoxSorting](BIS_fnc_initListNBoxSorting "BIS fnc initListNBoxSorting") can be used to create a sortable CT_LISTNBOX. To that end, two separate CT_LISTNBOX controls are required: One filter control and one content control. The filter control becomes the header of the sortable CT_LISTNBOX.

[![](/wikidata/images/thumb/9/9d/A3_BIS_fnc_initListNBoxSorting_example.jpg/300px-A3_BIS_fnc_initListNBoxSorting_example.jpg)](offline_stub)

A GUI using [BIS_fnc_initListNBoxSorting](BIS_fnc_initListNBoxSorting "BIS fnc initListNBoxSorting")

This example demonstrates the basic steps and components needed to create a sortable CT_LISTNBOX. See [BIS_fnc_initListNBoxSorting](BIS_fnc_initListNBoxSorting "BIS fnc initListNBoxSorting") to learn more about additional features of that function.

```
import ctrlListNBox; //This base class comes with vanilla Arma 3 and is of type CT_LISTNBOX.

class ExampleDialog {
	idd = 12345;
	onLoad = "_this call TAG_fnc_initListNBoxCtrls;";
	//...
	
	class ControlsBackground {
		//...
	};

	class Controls {
		class Filter : ctrlListNBox {
			idc = 100;
			x = 0;
			y = 0.045;
			w = 1;
			h = 0.04;
		};

		class Content : ctrlListNBox {
			idc = 101;
			disableOverflow = 1;
			tooltipPerColumn = 1;
			x = 0;
			y = 0.085;
			w = 1;
			h = 0.87;
		};

		//...
	};
};
```

The TAG_fnc_initListNBoxCtrls function (called from the [onLoad](User_Interface_Event_Handlers#onLoad "User Interface Event Handlers") UI Event Handler):

<disableSerialization>;
<params> ["_parentDisplay"];
<private> _filterCtrl [=](a___b) _parentDisplay <displayCtrl> 100;
<private> _contentCtrl [=](a___b) _parentDisplay <displayCtrl> 101;
// Add columns:
{
[_x](Magic_Variables#x) <lnbAddColumn> 0.5;
} <forEach> [_filterCtrl, _contentCtrl];
// Add column headers:
_filterCtrl <lnbAddRow> ["Name", "Group"];
// Add content rows:
{
_contentCtrl <lnbAddRow> [<name> [_x](Magic_Variables#x), <groupId> <group> [_x](Magic_Variables#x)];
} <forEach> <allUnits>;
[_filterCtrl, _contentCtrl] <call> <BIS_fnc_initListNBoxSorting>;
<ctrlSetFocus> _contentCtrl; // Without this line, the user has to click _contentCtrl first in order to use the sorting buttons.

Retrieved from "<https://community.bistudio.com/wiki?title=CT_LISTNBOX&oldid=376157>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")