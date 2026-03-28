From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | CT_LISTBOX (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

The listbox displays a list of items. With ST_MULTI it is possible to select multiple entries. For listBoxes, the usage of 'ST_' style constants (ST_MULTI & ST_TITLE_BAR) behave differently than expected for other controls, so use the corresponding 'LB_' (LB_TEXTURES & LB_MULTI) list box style variants instead.  
[![WuChaoRen ctListBox.png](/wikidata/images/f/f7/WuChaoRen_ctListBox.png)](offline_stub)

```
style = LB_TEXTURES; // solid scrollbar
style = LB_MULTI; // multiple item selection
```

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
#define CT_LISTBOX 5
```

### A

#### active

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
active = "a3\ui_f\data\gui\rsc\rscdisplaysinglemission\done_ca.paa";
```

#### addons

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
addons = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\sessions_addons_ca.paa";
```

#### allowedFilePatching

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
allowedFilePatching = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\sessions_version_ca.paa";
```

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
:   Allow dragging and dropping listbox items similar to how the inventory works.

```
canDrag = 0;
```

#### collisionColor

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the collision key binding; default {1,0,0,1} - Only relevant to config keys dialog (type = 5; idc = 102)

```
collisionColor[] = {"(profilenamespace getvariable ['IGUI_ERROR_RGB_R',0.8])","(profilenamespace getvariable ['IGUI_ERROR_RGB_G',0.0])","(profilenamespace getvariable ['IGUI_ERROR_RGB_B',0.0])",1};
```

#### collisionColorFirstKey

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
collisionColorFirstKey[] = {"(profilenamespace getvariable ['IGUI_WARNING_RGB_R',0.8])","(profilenamespace getvariable ['IGUI_WARNING_RGB_G',0.5])","(profilenamespace getvariable ['IGUI_WARNING_RGB_B',0.0])",1};
```

#### color

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
color[] = {0.95,0.95,0.95,1};
```

#### colorAI

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorAI[] = {1,0,0,1};
```

#### colorNobody

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorNobody[] = {1,1,1,0.25};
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

#### colorPingBad

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPingBad[] = {1,0,0,1};
```

#### colorPingGood

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPingGood[] = {0,1,0,1};
```

#### colorPingPoor

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPingPoor[] = {1,0.6,0,1};
```

#### colorPingUnknown

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPingUnknown[] = {0.4,0.4,0.4,1};
```

#### colorPlayer

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorPlayer[] = {1,1,0,1};
```

#### colorScrollbar

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorScrollbar[] = {1,0,0,0};
```

#### colorSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Text color of a selected item.

```
colorSelect[] = {1,1,1,1};
```

#### colorSelect2

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Text color to pulsate to from colorSelect.

```
colorSelect2[] = {0,0,0,1};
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
:   Background color of a selected entry.

```
colorSelectBackground[] = {0.95,0.95,0.95,1};
```

#### colorSelectBackground2

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Background color to pulsate to from colorSelectBackground of a selected entry.

```
colorSelectBackground2[] = {1,1,1,0.5};
```

#### colorSelectRight

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelectRight[] = {0,0,0,1};
```

#### colorShadow

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorShadow[] = {0,0,0,0.5};
```

#### colorTextRight

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorTextRight[] = {1,1,1,1};
```

#### columns

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

Number example:

```
columns = 1;
```

Class example:

```
class Columns
{
	class ColumnFavorite
	{
		x = "1.2 * (((safezoneW / safezoneH) min 1.2) / 40) + (SafezoneX)";
		w = "(2 * (((safezoneW / safezoneH) min 1.2) / 40))";
	};
	class ColumnServer
	{
		x = "2.7 * (((safezoneW / safezoneH) min 1.2) / 40) + (SafezoneX)";
		w = "(11 * (((safezoneW / safezoneH) min 1.2) / 40)) + 0.45*(safezoneW - ((safezoneW / safezoneH) min 1.2))";
	};
	class ColumnType
	{
		x = "safezoneX + (15 * (((safezoneW / safezoneH) min 1.2) / 40)) + 0.45*(safezoneW - ((safezoneW / safezoneH) min 1.2))";
		w = "3 * (((safezoneW / safezoneH) min 1.2) / 40)";
	};
	class ColumnMission
	{
		x = "safezoneX + (18.3 * (((safezoneW / safezoneH) min 1.2) / 40)) + 0.45*(safezoneW - ((safezoneW / safezoneH) min 1.2))";
		w = "(10.5 * (((safezoneW / safezoneH) min 1.2) / 40)) + 0.45*(safezoneW - ((safezoneW / safezoneH) min 1.2))";
	};
	class ColumnState
	{
		x = "safezoneX + (29.1 * (((safezoneW / safezoneH) min 1.2) / 40)) + 0.9*(safezoneW - ((safezoneW / safezoneH) min 1.2))";
		w = "3 * (((safezoneW / safezoneH) min 1.2) / 40)";
	};
	class ColumnPlayers
	{
		x = "safezoneX + (32.4 * (((safezoneW / safezoneH) min 1.2) / 40)) + 0.9*(safezoneW - ((safezoneW / safezoneH) min 1.2))";
		w = "3 * (((safezoneW / safezoneH) min 1.2) / 40)";
	};
	class ColumnPing
	{
		x = "safezoneX + (35.7 * (((safezoneW / safezoneH) min 1.2) / 40)) + 0.9*(safezoneW - ((safezoneW / safezoneH) min 1.2))";
		w = "3 * (((safezoneW / safezoneH) min 1.2) / 40)";
	};
};
```

### D

#### disabled

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
disabled = "a3\ui_f\data\gui\rsc\rscdisplaysinglemission\none_ca.paa";
```

#### disabledAI

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
disabledAI = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayersetup\disabledai_ca.paa";
```

#### disabledCtrlColor

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
disabledCtrlColor[] = {1,1,1,0.5};
```

#### disabledKeyColor

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the disabled key binding; default {0.3,0.3,0.3,1} - Only relevant to config keys dialog (type = 5; idc = 102)

```
disabledKeyColor[] = {0.4,0.4,0.4,1};
```

#### DLCTemplate

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
class DLCTemplate
{
	class controls
	{
		class DlcBg
		{
			idc = 101;
			text = "\A3\Ui_f\data\GUI\Rsc\RscDisplayInventory\InventoryStripe_ca.paa";
			color[] = {1,1,1,1};
			x = 0;
			y = 0;
			w = "1.8 * (((safezoneW / safezoneH) min 1.2) / 40)";
			h = "1.8 * ((((safezoneW / safezoneH) min 1.2) / 1.2) / 25)";
		};
		class DlcIcon
		{
			idc = 100;
			text = "";
			color[] = {1,1,1,1};
			x = "0 * (((safezoneW / safezoneH) min 1.2) / 40)";
			y = "0 * (((safezoneW / safezoneH) min 1.2) / 40)";
			w = "1 * (((safezoneW / safezoneH) min 1.2) / 40)";
			h = "1 * ((((safezoneW / safezoneH) min 1.2) / 1.2) / 25)";
		};
	};
};
```

### E

#### enabled

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
enabled = "a3\ui_f\data\gui\rsc\rscdisplaysinglemission\done_ca.paa";
```

#### enabledAI

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
enabledAI = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayersetup\enabledai_ca.paa";
```

### I

#### idcx

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Used in the Arsenal display for unknown reason.

```
idcx = 974;
```

#### itemBackground

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
itemBackground[] = {1,1,1,0.1};
```

#### Items

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Default entries for the listbox columns.

```
// Yes, this is a vanilla config :D
class Items
{
	class Item0
	{
		text = "LOL";
		textRight = "ROFL";
		tooltip = "OMG";
		picture = "\a3\Ui_f\data\Map\Markers\Military\warning_CA.paa";
		pictureRight = "\a3\Ui_f\data\Map\Markers\Military\unknown_CA.paa";
		color[] = {1,0,1,1};
		colorRight[] = {1,1,0,1};
		colorPicture[] = {0,1,1,1};
		colorPictureSelected[] = {1,0,0,1};
		colorPictureDisabled[] = {0,0,0,1};
		colorPictureRight[] = {0,1,0,1};
		colorPictureRightSelected[] = {0,0,1,1};
		colorPictureRightDisabled[] = {0,0,0,1};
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

#### itemSpacing

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
itemSpacing = 0;
```

### L

#### ListScrollBar

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Prior to Arma 3 use ScrollBar. Scrollbars might not show if h and w properties of the ListBox are not 0. see also [DialogControls-Sliders](DialogControls-Sliders "DialogControls-Sliders")

```
class ListScrollBar
{
	color[] = {1,1,1,1};
	autoScrollEnabled = 1;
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
	autoScrollSpeed = -1;
	autoScrollDelay = 5;
	autoScrollRewind = 0;
};
```

#### locked

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
locked = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\sessions_locked_ca.paa";
```

### M

#### mainCollumW

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Width of the left column 0..1; default 0.4 - Only relevant to config keys dialog (type = 5; idc = 102)

```
mainCollumW = 0.4;
```

#### maxHistoryDelay

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
maxHistoryDelay = 1;
```

#### mods

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
mods = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\sessions_mods_ca.paa";
```

### N

#### none

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
none = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\sessions_none_ca.paa";
```

### P

#### password

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
password = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\sessions_password_ca.paa";
```

#### period

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Controls how fast the color changes from colorXXX to colorXXX2.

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
rowHeight = "1.75 * (((((safezoneW / safezoneH) min 1.2) / 1.2) / 25) * 1)";
```

#### rows

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
rows = 8;
```

### S

#### secndCollumW

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Width of the right column 0..1; default 0.6 - Only relevant to config keys dialog (type = 5; idc = 102)

```
secndCollumW = 0.6;
```

#### serverDislike

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
serverDislike = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\mp_serverdislike_ca.paa";
```

#### serverEmpty

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
serverEmpty = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\mp_serverempty_ca.paa";
```

#### serverLike

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
serverLike = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\mp_serverlike_ca.paa";
```

#### sizeEx2

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
sizeEx2 = "0.8 * ((((safezoneW / safezoneH) min 1.2) / 1.2) / 25)";
```

#### soundSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Sound played when an entry is selected.

```
soundSelect[] = {"\A3\ui_f\data\sound\RscListbox\soundSelect",0.09,1};
```

#### star

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
star = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\sessions_star_ca.paa";
```

### V

#### version

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
version = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\sessions_version_ca.paa";
```

### W

#### wholeHeight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
wholeHeight = 0.21;
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscListBox

```
class RscListBox
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_LISTBOX;
	rowHeight = 0;
	colorText[] = {1,1,1,1};
	colorDisabled[] = {1,1,1,0.25};
	colorScrollbar[] = {1,0,0,0};
	colorSelect[] = {0,0,0,1};
	colorSelect2[] = {0,0,0,1};
	colorSelectBackground[] = {0.95,0.95,0.95,1};
	colorSelectBackground2[] = {1,1,1,0.5};
	colorBackground[] = {0,0,0,0.3};
	soundSelect[] =
	{
		"\A3\ui_f\data\sound\RscListbox\soundSelect",
		0.09,
		1
	};
	autoScrollSpeed = -1;
	autoScrollDelay = 5;
	autoScrollRewind = 0;
	arrowEmpty = "#(argb,8,8,3)color(1,1,1,1)";
	arrowFull = "#(argb,8,8,3)color(1,1,1,1)";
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
	class ListScrollBar : ScrollBar
	{
		color[] = {1,1,1,1};
		autoScrollEnabled = 1;
	};
	x = 0;
	y = 0;
	w = 0.3;
	h = 0.3;
	style = LB_TEXTURES;
	font = "RobotoCondensed";
	sizeEx = GUI_TEXT_SIZE_MEDIUM;
	shadow = 0;
	colorShadow[] = {0,0,0,0.5};
	period = 1.2;
	maxHistoryDelay = 1;
};
```

### Scripting Example

| Code | Picture |
| --- | --- |
| { <private> _ctrl [=](a___b) [_x](Magic_Variables#x); { _ctrl <lbAdd> <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "displayName"); _ctrl <lbSetPicture> [_foreachindex,<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "texture")]; _ctrl <lbSetTooltip> [_foreachindex,<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "displayName")]; } <forEach> ("true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgRanks")); _ctrl <lbSetCurSel> 0; | [WuChaoRen lbCommand001.png](offline_stub) |
| <private> _current [=](a___b) <lbCurSel> _ctrl; _ctrl <lbSetData> [_current,"hi"]; <private> _data [=](a___b) _ctrl <lbData> _current; <private> _pic [=](a___b) _ctrl <lbPicture> _current; _ctrl <lbSetValue> [_current, 1]; <private> _value [=](a___b) _ctrl <lbValue> _current; <private> _size [=](a___b) <lbSize> _ctrl; <private> _color [=](a___b) _ctrl <lbColor> _current; _ctrl <lbSetColor> [_current, [(_color <select> 0) [/](a___b) 2, (_color <select> 1) [/](a___b) 4, 0, 1]]; | [WuChaoRen lbColor.png](offline_stub) |
| <lbSort> [_ctrl, "DESC"]; <lbSortByValue> _ctrl; | [WuChaoRen lbSortByValue.png](offline_stub) |
| <if> (_ctrl <lbIsSelected> _current) <then> { _ctrl <lbDelete> _current; <lbClear> _ctrl; }; } <forEach> [_CT_COMBO, _CT_LISTBOX, _CT_XLISTBOX, _CT_XCOMBO]; | [WuChaoRen lbDelete.png](offline_stub) [WuChaoRen lbClear.png](offline_stub) |

CT_LISTBOX command family can be used with [CT_COMBO](CT_COMBO "CT COMBO"), CT_LISTBOX, [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") and [CT_XCOMBO](CT_XCOMBO "CT XCOMBO").

Retrieved from "<https://community.bistudio.com/wiki?title=CT_LISTBOX&oldid=352975>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")