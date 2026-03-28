From Bohemia Interactive Community

(Redirected from [DialogControls-CheckBoxes](index "DialogControls-CheckBoxes"))  

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | CT_CHECKBOXES (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

The Checkboxes (also known as textual checkboxes) are a set of state change buttons, ordered by columns and rows. Unlike the Toolbox Control more than one button can become active. Maximum number of checkboxes available for a single control is 32. It is possible to create more than 32 checkboxes, however over-the-limit checkboxes will just become duplicates. CT_CHECKBOXES fully inherits from [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX"), the difference is that with CheckBoxes one can make multiple selections or have no item selected. When CheckBoxes style is ST_PICTURE, the strings property is treated as array of textures, and checked_strings property is ignored.

* [![CCheckBoxes.jpg](/wikidata/images/thumb/a/a3/CCheckBoxes.jpg/240px-CCheckBoxes.jpg)](offline_stub)
* [![CCheckBoxes picture.jpg](/wikidata/images/thumb/c/c0/CCheckBoxes_picture.jpg/240px-CCheckBoxes_picture.jpg)](offline_stub)

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Commands: Listbox](offline_stub "Category:Command Group: GUI Control - ListBox")
* [ctrlSetChecked](ctrlSetChecked "ctrlSetChecked")
* [ctrlChecked](ctrlChecked "ctrlChecked")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")
* [Events: Listbox](User_Interface_Event_Handlers#Listbox_events "User Interface Event Handlers")
* [Events: Checkbox](User_Interface_Event_Handlers#Checkbox_events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_CHECKBOXES 7
```

### C

#### checked_strings

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Checkboxes texts to display when checkboxes are checked

```
checked_strings[] = {"CHECKED"};
```

#### color

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
color[] = {0,0,0,0};
```

#### colorBackground

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the background when checkbox is not in focus (doesn't matter if checked or not).

```
colorBackground[] = {0,0,0,0};
```

#### colorDisable

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorDisable[] = {0.4,0.4,0.4,1};
```

#### colorSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorSelect[] = {0,0,0,1};
```

#### colorSelectedBg

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the background when checkbox is in focus (doesn't matter if checked or not).

```
colorSelectedBg[] = {"(profilenamespace getvariable ['GUI_BCG_RGB_R',0.13])","(profilenamespace getvariable ['GUI_BCG_RGB_G',0.54])","(profilenamespace getvariable ['GUI_BCG_RGB_B',0.21])",1};
```

#### colorText

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the unchecked checkbox text

```
colorText[] = {0.4,0.4,0.4,1};
```

#### colorTextDisable

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorTextDisable[] = {0.4,0.4,0.4,1};
```

#### colorTextSelect

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the checked checkbox text

```
colorTextSelect[] = {0,0.8,0,1};
```

#### columns

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Amount of columns to arrange checkboxes into

```
columns = 1;
```

### R

#### rows

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Amount of rows to arrange checkboxes into.

```
rows = 1;
```

### S

#### strings

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Checkboxes texts to display

```
strings[] = {"UNCHECKED"};
```

### T

#### tooltips

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Tooltips for each checkbox.

```
tooltips[] = {"tip0","tip1","tip2","tip3","tip4","tip5","tip6","tip7","tip8","tip9","tip10","tip11","tip12","tip13","tip14","tip15","tip16","tip17","tip18","tip19","tip20","tip21","tip22","tip23","tip24","tip25","tip26","tip27","tip28","tip29","tip30","tip31"};;
```

### V

#### values

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Numerical values associated with items. Can be retrieved or set with [lbValue](lbValue "lbValue") and [lbSetValue](lbSetValue "lbSetValue").

```
values[] = {1,2,3,4};
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

Neither the export nor the configFile contains a base class for this control type.

## Example Classes

```
class MyCheckBoxes
{
	onLoad = "_this select 0 ctrlSetChecked [1, true]; _this select 0 ctrlSetChecked [7, true]; _this select 0 ctrlSetChecked [15, true];";

	idc = -1;
	type = 7; // CT_CHECKBOXES
	style = 2; // ST_CENTER

	x = 0.25;
	y = 0.25;
	w = 0.5;
	h = 0.5;

	colorText[] = {0, 1, 0, 1};
	colorTextSelect[] = {1, 0, 0, 1};

	colorBackground[] = {0, 0, 1, 0.3};
	colorSelectedBg[] = {0, 0, 0, 0.2};
	
	font = "RobotoCondensed";
	sizeEx = 0.04;
	
	onCheckBoxesSelChanged = "hint str _this";
	
	columns = 8;
	rows = 4;

	strings[] = {"0","1","2","3","4","5","6","7","8","9","10","11","12","13","14","15","16","17","18","19","20","21","22","23","24","25","26","27","28","29","30","31"};
	checked_strings[] = {"[0]","[1]","[2]","[3]","[4]","[5]","[6]","[7]","[8]","[9]","[10]","[11]","[12]","[13]","[14]","[15]","[16]","[17]","[18]","[19]","[20]","[21]","[22]","[23]","[24]","[25]","[26]","[27]","[28]","[29]","[30]","[31]"};
	values[] = {0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31};
	tooltips[] = {"tip0","tip1","tip2","tip3","tip4","tip5","tip6","tip7","tip8","tip9","tip10","tip11","tip12","tip13","tip14","tip15","tip16","tip17","tip18","tip19","tip20","tip21","tip22","tip23","tip24","tip25","tip26","tip27","tip28","tip29","tip30","tip31"};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_CHECKBOXES&oldid=295501>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")