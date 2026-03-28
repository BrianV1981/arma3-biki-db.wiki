From Bohemia Interactive Community

(Redirected from [DialogControls-Tree](index "DialogControls-Tree"))  

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | CT_TREE (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

The CT_TREE, also referred to as tree view (tv), is a control with similar functionality as the [CT_LISTBOX](CT_LISTBOX "CT LISTBOX"). In addition to that it supports multiple levels of entries as well as a search functionality.  
Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.01") [2.01](offline_stub "Category:Introduced with Arma 3 version 2.01 (page does not exist)"): Multiple selections are now also supported via commands.

⚠

The engine driven search is very slow. Searching a tree view with many entries can freeze the game.

* [![A CT_TREE in 1.96.](/wikidata/images/thumb/a/a6/CT_TREE.png/207px-CT_TREE.png)](offline_stub "A CT_TREE in 1.96.")

  A CT_TREE in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96").
* [![A CT_TREE with search in 1.96.](/wikidata/images/thumb/1/16/CT_TREE_SEARCH.jpg/190px-CT_TREE_SEARCH.jpg)](offline_stub "A CT_TREE with search in 1.96.")

  A CT_TREE with search in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96").

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Commands: Tree View](offline_stub "Category:Command Group: GUI Control - Tree View")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")
* [Events: Tree View](User_Interface_Event_Handlers#Tree_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_TREE 12
```

### B

#### borderSize

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Shows a border around the control. Setting the size to 0 will not hide the border. Set the colorBorder to transparent instead.

```
borderSize = 0;
```

### C

#### colorArrow

⚠

This attribute is mandatory for the control to work!

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Has no effect but without it an error is thrown.

```
colorArrow[] = {1,1,1,1};
```

#### colorBorder

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   With borderSize = 1 determines the color of that border.

```
colorBorder[] = {0,0,0,0};
```

#### colorLines

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   These lines connect the different entries for better clarity.

* [![colorLines[] = {1,1,1,1};](/wikidata/images/thumb/b/b6/CT_TREE_Lines.jpg/120px-CT_TREE_Lines.jpg)](offline_stub "colorLines[] = {1,1,1,1};")

  colorLines[] = {1,1,1,1};
* [![colorLines[] = {0,0,0,0};](/wikidata/images/thumb/a/a1/CT_TREE_NoLines.jpg/120px-CT_TREE_NoLines.jpg)](offline_stub "colorLines[] = {0,0,0,0};")

  colorLines[] = {0,0,0,0};

```
colorLines[] = {0,0,0,0};
```

#### colorMarked

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Background color of all subsequently selected entries when multiselectEnabled = 1;.

```
colorMarked[] = {0.2,0.3,0.7,1};
```

#### colorMarkedSelected

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Background color of the first selected entry with multiselectEnabled = 1;.

```
colorMarkedSelected[] = {0,0.5,0.5,1};
```

#### colorMarkedText

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Text color of secondarly selected entries with multiselectEnabled = 1;.

```
colorMarkedText[] = {0,0,0,1};
```

#### colorPicture

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Left picture color of an unselected entry.

```
colorPicture[] = {1,1,1,1};
```

#### colorPictureDisabled

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Left picture color when control is disabled.

```
colorPictureDisabled[] = {1,1,1,0.25};
```

#### colorPictureRight

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Right picture color of an unselected entry.

```
colorPictureRight[] = {1,1,1,1};
```

#### colorPictureRightDisabled

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Right picture color when control is disabled.

```
colorPictureRightDisabled[] = {1,1,1,0.25};
```

#### colorPictureRightSelected

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Right picture color of an selected entry.

```
colorPictureRightSelected[] = {0,0,0,1};
```

#### colorPictureSelected

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Left picture color of an selected entry.

```
colorPictureSelected[] = {1,1,1,1};
```

#### colorSearch

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the entries that fit the search of the idcSearch listbox.

```
colorSearch[] = {"(profilenamespace getvariable ['GUI_BCG_RGB_R',0.77])","(profilenamespace getvariable ['GUI_BCG_RGB_G',0.51])","(profilenamespace getvariable ['GUI_BCG_RGB_B',0.08])",1};
```

#### colorSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Entry's background when multiselectEnabled = 0;.

```
colorSelect[] = {"(profilenamespace getvariable ['GUI_BCG_RGB_R',0.77])","(profilenamespace getvariable ['GUI_BCG_RGB_G',0.51])","(profilenamespace getvariable ['GUI_BCG_RGB_B',0.08])",1};
```

#### colorSelectBackground

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelectBackground[] = {0,0,0,0.5};
```

#### colorSelectText

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Text color of a selected entry with multiselectEnabled = 0;.

```
colorSelectText[] = {0,0,0,1};
```

### D

#### defaultItem

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
defaultItem[] = {"BLU_F","Infantry"};
```

#### disableKeyboardSearch

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
disableKeyboardSearch = 1;
```

#### disableSearchHighlight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
disableSearchHighlight = 1;
```

### E

#### expandedTexture

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   "Arrow" texture on the left side, if non is given ("") a minus with box will be displayed.

```
expandedTexture = "A3\ui_f\data\gui\rsccommon\rsctree\expandedTexture_ca.paa";
```

#### expandOnDoubleclick

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Enable/disable expanding and collapsing with double-click.

```
expandOnDoubleclick = 1;
```

### H

#### hiddenTexture

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   "Arrow" texture on the left side, if non is given ("") a plus with box will be displayed.

```
hiddenTexture = "A3\ui_f\data\gui\rsccommon\rsctree\hiddenTexture_ca.paa";
```

### I

#### iconFolder

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
iconFolder = "\a3\3DEN\Data\Cfg3DEN\Layer\icon_ca.paa";
```

#### iconFolderDefault

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
iconFolderDefault = "\a3\3DEN\Data\Cfg3DEN\Layer\iconDefault_ca.paa";
```

#### idcSearch

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   IDC of a [CT_EDIT](CT_EDIT "CT EDIT") control which functions as the search input.

```
idcSearch = 283;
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

#### multiselectEnabled

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Enable/disable multi selection with CTRL or SHIFT to select all entries up to the first selected entry.

ⓘ

Commands to retrieve all selected entries in a multi selection tv are only available after [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.01") [2.01](offline_stub "Category:Introduced with Arma 3 version 2.01 (page does not exist)").

```
multiselectEnabled = 1;
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscExample

```
class RscTree
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_TREE;
	colorBackground[] = {0,0,0,0};
	colorSelect[] = {1,1,1,0.7};
	colorDisabled[] = {1,1,1,0.25};
	colorText[] = {1,1,1,1};
	colorSelectText[] = {0,0,0,1};
	colorBorder[] = {0,0,0,0};
	colorSearch[] =
	{
		"(profilenamespace getvariable ['GUI_BCG_RGB_R',0.13])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_G',0.54])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_B',0.21])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_A',0.8])"
	};
	colorMarked[] = {0.2,0.3,0.7,1};
	colorMarkedText[] = {0,0,0,1};
	colorMarkedSelected[] = {0,0.5,0.5,1};
	multiselectEnabled = 0;
	colorPicture[] = {1,1,1,1};
	colorPictureSelected[] = {0,0,0,1};
	colorPictureDisabled[] = {1,1,1,0.25};
	colorPictureRight[] = {1,1,1,1};
	colorPictureRightSelected[] = {0,0,0,1};
	colorPictureRightDisabled[] = {1,1,1,0.25};
	colorArrow[] = {1,1,1,1};
	maxHistoryDelay = 1;
	shadow = 0;
	style = ST_LEFT;
	font = "RobotoCondensed";
	sizeEx = GUI_TEXT_SIZE_MEDIUM;
	expandedTexture = "A3\ui_f\data\gui\rsccommon\rsctree\expandedTexture_ca.paa";
	hiddenTexture = "A3\ui_f\data\gui\rsccommon\rsctree\hiddenTexture_ca.paa";
	x = 0;
	y = 0;
	w = 0.1;
	h = 0.2;
	rowHeight = 0.0439091;
	colorSelectBackground[] = {0,0,0,0.5};
	colorLines[] = {0,0,0,0};
	borderSize = 0;
	expandOnDoubleclick = 1;
	class ScrollBar : ScrollBar
	{
	};
};
```

## Other examples

### RscTree with search functionality

```
class Dialog
{
	idd = -1;
	class Controls
	{
		class _CT_EDIT
		{
			idc = 100;
			type = 2;
			style = "512";
			x = GUI_GRID_CENTER_X + 10 * GUI_GRID_CENTER_W;
			y = GUI_GRID_CENTER_Y + 0 * GUI_GRID_CENTER_H;
			w = 20 * GUI_GRID_CENTER_W;
			h = 2 * GUI_GRID_CENTER_H;
			font = "PuristaMedium";
			sizeEx = 0.04;
			autocomplete = "";
			canModify = true;
			maxChars = 100;
			forceDrawCaret = false;
			colorSelection[] = {0,1,0,1};
			colorText[] = {1,1,1,1};
			colorDisabled[] = {1,0,0,1};
			colorBackground[] = {0,0,0,0.8};
			text = "";
			tooltip = "Type to search";
		};
		class _CT_TREE
		{
			/* Common properties */
			idc = 200;
			/* Add some entries */
			onLoad = "params ['_tv'];\
					_classes = 'true' configClasses (configFile >> 'CfgVehicles');\
					for '_i' from 0 to 10 do\
					{\
						_tv tvAdd [[], configName selectRandom _classes];\
						for '_j' from 0 to 10 do\
						{\
							_tv tvAdd [[_i], configName selectRandom _classes];\
							for '_k' from 0 to 10 do\
							{\
								_tv tvAdd [[_i, _j], configName selectRandom _classes];\
							};\
						};\
					};";
			moving = 0;
			type = CT_TREE;
			style = ST_LEFT;
			x = GUI_GRID_CENTER_X + 10 * GUI_GRID_CENTER_W;
			y = GUI_GRID_CENTER_Y + 3 * GUI_GRID_CENTER_H;
			w = 20 * GUI_GRID_CENTER_W;
			h = 23 * GUI_GRID_CENTER_H;
			sizeEx = GUI_TEXT_SIZE_MEDIUM;
			font = "RobotoCondensed";
			colorText[] = {1,1,1,1};
			colorBackground[] = {0,0,0,0.8};
			colorDisabled[] = {1,1,1,0.25};
			shadow = 0;
			access = 0;

			/* CT_TREE specific properties */
			idcSearch = 100;
			colorSelect[] = {1,1,1,0.7};
			colorSelectText[] = {0,0,0,1};
			colorBorder[] = {0,0,0,0};
			colorSearch[] =
			{
				"(profilenamespace getvariable ['GUI_BCG_RGB_R',0.13])",
				"(profilenamespace getvariable ['GUI_BCG_RGB_G',0.54])",
				"(profilenamespace getvariable ['GUI_BCG_RGB_B',0.21])",
				"(profilenamespace getvariable ['GUI_BCG_RGB_A',0.8])"
			};
			colorMarked[] = {0.2,0.3,0.7,1};
			colorMarkedText[] = {0,0,0,1};
			colorMarkedSelected[] = {0,0.5,0.5,1};
			multiselectEnabled = 0;
			colorPicture[] = {1,1,1,1};
			colorPictureSelected[] = {0,0,0,1};
			colorPictureDisabled[] = {1,1,1,0.25};
			colorPictureRight[] = {1,1,1,1};
			colorPictureRightSelected[] = {0,0,0,1};
			colorPictureRightDisabled[] = {1,1,1,0.25};
			colorArrow[] = {1,1,1,1};
			maxHistoryDelay = 1;
			colorSelectBackground[] = {0,0,0,0.5};
			colorLines[] = {0,0,0,0};
			class ScrollBar : ScrollBar
			{
			};
			expandedTexture = "A3\ui_f\data\gui\rsccommon\rsctree\expandedTexture_ca.paa";
			hiddenTexture = "A3\ui_f\data\gui\rsccommon\rsctree\hiddenTexture_ca.paa";
			rowHeight = 0.0439091;
			borderSize = 0;
			expandOnDoubleclick = 1;

			/* CT_TREE user interface eventhandlers */
			onTreeSelChanged = "systemChat str ['onTreeSelChanged',_this]; false";
			onTreeLButtonDown = "systemChat str ['onTreeLButtonDown',_this]; false";
			onTreeDblClick = "systemChat str ['onTreeDblClick',_this]; false";
			onTreeExpanded = "systemChat str ['onTreeExpanded',_this]; false";
			onTreeCollapsed = "systemChat str ['onTreeCollapsed',_this]; false";
			onTreeMouseMove = "systemChat str ['onTreeMouseMove',_this]; false";
			onTreeMouseHold = "systemChat str ['onTreeMouseHold',_this]; false";
			onTreeMouseExit = "systemChat str ['onTreeMouseExit',_this]; false";
		};
	};
};
```

## Scripting Example

|  |  |
| --- | --- |
| <private> ["_count", "_current", "_data", "_text", "_value", "_pic"]; _CT_TREE <tvAdd> [[], "Parent_A"]; _CT_TREE <tvAdd> [[0], "Child_A"]; _CT_TREE <tvAdd> [[0,0], "Grandchild_A"]; _CT_TREE <tvAdd> [[], "Parent_B"]; _CT_TREE <tvAdd> [[1], "Child_B"]; | [WuChaoRen CTTree001.png](offline_stub) |
| _count [=](a___b) _CT_TREE <tvCount> []; // return 2 _CT_TREE <tvSetCurSel> [0,0,0]; // select grandchild_A | [WuChaoRen CTTree003.png](offline_stub) |
| _current [=](a___b) <tvCurSel> _CT_TREE; // return [0,0,0] _CT_TREE <tvSetData> [_current, "I'm grandchild_A"]; _data [=](a___b) _CT_TREE <tvData> _current; // "I'm grandchild_A" _text [=](a___b) _CT_TREE <tvText> _current; // "Grandchild_A" _CT_TREE <tvSetValue> [_current,14]; _value [=](a___b) _CT_TREE <tvValue> _current; // 14 _CT_TREE <tvSetPicture> [_current, <getText> (<configFile> [>>](config_greater_greater_name) "CfgWeapons" [>>](config_greater_greater_name) "optic_NVS" [>>](config_greater_greater_name) "picture")]; _pic [=](a___b) _CT_TREE <tvPicture> _current; | [WuChaoRen CTTree004.png](offline_stub) |
| _CT_TREE <tvExpand> [1]; | [WuChaoRen CTTree005.png](offline_stub) |
| _CT_TREE <tvSort> [[], <false>]; _CT_TREE <tvSortByValue> [[], <false>]; | [WuChaoRen CTTree006.png](offline_stub) |
| _CT_TREE <tvDelete> [0,0]; // remove child_b <tvClear> 12; _CT_TREE <tvCollapse> []; | [WuChaoRen CTTree002.png](offline_stub) |

Retrieved from "<https://community.bistudio.com/wiki?title=CT_TREE&oldid=352088>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")