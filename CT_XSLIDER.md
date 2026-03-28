From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | CT_XSLIDER (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

* *Sliders* and *Scrollbars* are synonymous.
* While there are horizontal and vertical versions of [CT_SLIDER](CT_SLIDER "CT SLIDER") (see [Arma: GUI Configuration - CT_SLIDER Specific Styles](Arma__GUI_Configuration#CT_SLIDER_Specific_Styles "Arma: GUI Configuration")), CT_XSLIDER can only be horizontal.
* Embedded child scrollbars are created by the engine as and when required for various control types (e.g. [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") or [CT_LISTBOX](CT_LISTBOX "CT LISTBOX")). The engine generates its own IDC for them. In most cases it is possible to configure (auto-generated) scrollbars via Scrollbar classes.

⚠

It makes no sense to create an independent scrollbar without an IDC.

* [![Left: CT_Slider Right: CT_XSLIDER](/wikidata/images/thumb/8/84/A3_Sliders.jpg/240px-A3_Sliders.jpg)](offline_stub "Left: CT_Slider Right: CT_XSLIDER")

  Left: CT_Slider Right: CT_XSLIDER

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [sliderPosition](sliderPosition "sliderPosition")
* [sliderRange](sliderRange "sliderRange")
* [sliderSetPosition](sliderSetPosition "sliderSetPosition")
* [sliderSetRange](sliderSetRange "sliderSetRange")
* [sliderSetSpeed](sliderSetSpeed "sliderSetSpeed")
* [sliderSpeed](sliderSpeed "sliderSpeed")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")
* [onSliderPosChanged](User_Interface_Event_Handlers#onSliderPosChanged "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_XSLIDER 43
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
colorActive[] = {1,1,1,0.6};
```

#### colorDisable

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorDisable[] = {1,1,1,0.4};
```

### L

#### lineSize

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
lineSize = 0.1;
```

### S

#### sliderPosition

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
sliderPosition = 42;
```

#### sliderRange

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Defines the from-to range of the slider.

```
sliderRange[] = {0, 1};
```

#### sliderStep

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Defines the increment size in which the value is changed when the slider is dragged.

```
sliderStep = 1;
```

### T

#### thumb

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
thumb = "\a3\3DEN\Data\Controls\CtrlXSlider\thumb_ca.paa";
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscXSliderH

```
class RscXSliderH
{
	deletable = 0;
	fade = 0;
	type = CT_XSLIDER ;
	color[] = {1,1,1,0.6};
	colorActive[] = {1,1,1,1};
	colorDisable[] = {1,1,1,0.4};
	style = SL_HORZ + SL_TEXTURES;
	shadow = 0;
	x = 0;
	y = 0;
	h = 0.03;
	w = 0.4;
	colorDisabled[] = {1,1,1,0.2};
	arrowEmpty = "\A3\ui_f\data\gui\cfg\slider\arrowEmpty_ca.paa";
	arrowFull = "\A3\ui_f\data\gui\cfg\slider\arrowFull_ca.paa";
	border = "\A3\ui_f\data\gui\cfg\slider\border_ca.paa";
	thumb = "\A3\ui_f\data\gui\cfg\slider\thumb_ca.paa";
	tooltipColorText[] = {1,1,1,1};
	tooltipColorBox[] = {1,1,1,1};
	tooltipColorShade[] = {0,0,0,0.65};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_XSLIDER&oldid=365145>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")