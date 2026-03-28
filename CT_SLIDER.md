From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | CT_SLIDER (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

⚠

This slider is deprecated. You might want to use [CT_XSLIDER](CT_XSLIDER "CT XSLIDER").

A slider can be used to make the user select a value in a predefined range.  
[![Arma RscSlider.jpg](/wikidata/images/c/c8/Arma_RscSlider.jpg)](offline_stub)

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [sliderPosition](sliderPosition "sliderPosition")
* [sliderRange](sliderRange "sliderRange")
* [sliderSetPosition](sliderSetPosition "sliderSetPosition")
* [sliderSetRange](sliderSetRange "sliderSetRange")
* [sliderSetSpeed](sliderSetSpeed "sliderSetSpeed")
* [sliderSpeed](sliderSpeed "sliderSpeed")
* [BIS_fnc_initSliderValue](BIS_fnc_initSliderValue "BIS fnc initSliderValue")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")
* [onSliderPosChanged](User_Interface_Event_Handlers#onSliderPosChanged "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_SLIDER 3
```

### C

#### color

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the slider.

```
color[] = {1,1,1,0.8};
```

#### colorActive

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color when the slider is focused.

```
colorActive[] = {1,1,1,1};
```

### S

#### sliderPosition

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Inital value the slider is set to when loaded.

```
sliderPosition = 42;
```

#### sliderRange

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Slider range in format {min,max}.

```
sliderRange[] = {0,100};
```

#### sliderStep

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Size of the steps when slider is dragged, eg if sliderStep is 1 only integers are possible for the slider value.

```
sliderStep = 1;
```

### T

#### Title

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
class Title
{
	idc = -1;
	colorBase[] = {1,1,1,1};
	colorActive[] = {1,0.5,0,1};
};
```

### V

#### Value

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
class Value
{
	idc = 1200;
	format = "%.f";
	type = "SPTPlain";
	colorBase[] = {1,1,1,1};
	colorActive[] = {1,0.5,0,1};
};
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscExample

```
class RscSlider
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_SLIDER;
	style = SL_HORZ;
	color[] = {1,1,1,0.8};
	colorActive[] = {1,1,1,1};
	shadow = 0;
	x = 0;
	y = 0;
	w = 0.3;
	h = 0.025;
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_SLIDER&oldid=349721>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")