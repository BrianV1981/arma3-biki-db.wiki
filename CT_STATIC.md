From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | CT_STATIC (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

Static controls represent exactly that: static data. Static means there is NO possible user interaction. CT_STATIC is primarily used for texts, dialog backgrounds, pictures (and videos). The constant *type* property for these controls usually is CT_STATIC.

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_STATIC 0
```

### A

#### align

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Alignment of text. Values can be "left", "center" or "right". Seems to have no effect. Use ST_LEFT/ST_CENTER/ST_RIGHT instead.

```
align = "center";
```

#### angle

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Rotation of the image. See [ctrlSetAngle](ctrlSetAngle "ctrlSetAngle").

```
angle = 180;
```

#### autoplay

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Used on video controls. 1 means that the video starts playing as soon as the UI is opened.

```
autoplay = 0;
```

### B

#### background

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
background = 1;
```

### C

#### centerU

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Sets the horizontal center for the rotation of images with ST_PICTURE controls. 0 is left border of the control, 1 is right border. See also: [ctrlSetAngle](ctrlSetAngle "ctrlSetAngle").

```
centerU = 0.5;
```

#### centerV

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Sets the vertical center for the rotation of images with ST_PICTURE controls. 0 is top border of the control, 1 is bottom border. See also: [ctrlSetAngle](ctrlSetAngle "ctrlSetAngle").

```
centerV = 0.5;
```

#### color

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Most likely without function.

```
color[] = { 1, 1, 1, 1 };
```

#### colorActive

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Not applicable for this type as it can not be active.

```
colorActive[] = { 0.23, 0.35, 0.42, 0.9 };
```

#### colorShadow

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the shadow of the text.

```
colorShadow[] = { 0, 0, 0, 1 };
```

### F

#### fixedWidth

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Makes normal text like "LALALA" appear like "L A L A L A".

```
fixedWidth = 0;
```

### L

#### lines

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
lines = 3;
```

#### lineSpacing

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Space between lines, required if the style was set to ST_MULTI.

```
lineSpacing = 0;
```

#### loops

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Defines how many times video will be restarted.

```
loops = 0;
```

### S

#### sortDown

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
sortDown = "\a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\arrow_down_ca.paa";
```

#### sortUp

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
sortUp = "\a3\ui_f\data\gui\rsc\rscdisplaymultiplayer\arrow_up_ca.paa";
```

### T

#### tileH

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Height of one tile. Used with ST_TILE_PICTURE to create a repeating wall of pictures, such as the fullscreen backgrounds in the [Eden Editor](offline_stub "Category:Eden Editor"). Uses [GUI Coordinates](GUI_Coordinates "GUI Coordinates").

Number example:

```
tileH = 1;
```

String example:

```
tileH = "4 / (32 * pixelH)";
```

#### tileW

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Width of one tile. Used with ST_TILE_PICTURE to create a repeating wall of pictures, such as the fullscreen backgrounds in the [Eden Editor](offline_stub "Category:Eden Editor"). Uses [GUI Coordinates](GUI_Coordinates "GUI Coordinates").

Number example:

```
tileW = 1;
```

String example:

```
tileW = "8 / (32 * pixelW)";
```

### W

#### widgetLineWidth

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
widgetLineWidth = 10;
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscText

[![](/wikidata/images/0/03/Dialog_controls_text.jpg)](offline_stub)

*Hello world* text with semi-transparent background

Most often this type of control will be used to add text to dialogs. If you want the text to change dynamically while playing the mission, you should set the *idc* property to a positive number, which allows usage of the [ctrlSetText](ctrlSetText "ctrlSetText") function. Text alignment can be controlled using the *style* property and the ST_* constants.

By default, this will only display a **single line** (and cut the overflow); use ST_MULTI if you intend to use multiple lines. This also requires setting the property *lineSpacing*, which indicates the relative space between lines; usually, you can set this to 1 for normal line spacing.

```
class RscText
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_STATIC;
	idc = -1;
	colorBackground[] = { 0, 0, 0, 0 };
	colorText[] = { 1, 1, 1, 1 };
	text = "";
	fixedWidth = 0;
	x = 0;
	y = 0;
	h = 0.037;
	w = 0.3;
	style = ST_LEFT;
	shadow = 1;
	colorShadow[] = { 0, 0, 0, 0.5 };
	font = "RobotoCondensed";
	SizeEx = GUI_TEXT_SIZE_MEDIUM;
	linespacing = 1;
	tooltipColorText[] = { 1, 1, 1, 1 };
	tooltipColorBox[] = { 1, 1, 1, 1 };
	tooltipColorShade[] = { 0, 0, 0, 0.65 };
};
```

#### Trivia

When an RscText control with IDC 101 is added to the map, it displays the current time.

<private> _ctrl [=](a___b) <findDisplay> 12 <ctrlCreate> ["RscText", 101];
_ctrl <ctrlSetPosition> [0, 0, 1, 1];
_ctrl <ctrlCommit> 0;
_ctrl <ctrlSetFontHeight> 0.5;

### RscLine

[![](/wikidata/images/thumb/6/6b/Arma_RscLine.png/300px-Arma_RscLine.png)](offline_stub)

RscLine control with black background.

Draws a single line from top left to bottom right corner of the control.

```
class RscLine : RscText
{
	idc = -1;
	style = ST_MULTI + ST_TITLE_BAR + ST_HUD_BACKGROUND;
	x = 0.17;
	y = 0.48;
	w = 0.66;
	h = 0;
	text = "";
	colorBackground[] = { 0, 0, 0, 0 };
	colorText[] = { 1, 1, 1, 1 };
};
```

### RscFrame

[![](/wikidata/images/thumb/9/9c/Arma_RscFrame.png/300px-Arma_RscFrame.png)](offline_stub)

Example of a RscFrame in the Arma 3 server browser.

Frame that outlines the control's borders. When text is set it appears on the top line to the left.

```
class RscFrame
{
	type = CT_STATIC;
	idc = -1;
	deletable = 0;
	style = ST_FRAME;
	shadow = 2;
	colorBackground[] = { 0, 0, 0, 0 };
	colorText[] = { 1, 1, 1, 1 };
	font = "RobotoCondensed";
	sizeEx = 0.02;
	text = "";
	x = 0;
	y = 0;
	w = 0.3;
	h = 0.3;
};
```

### RscPicture

Using specific style constants you can enhance your dialogs with pictures too.
These pictures should reside in your mission folder as [paa](PAA_File_Format "PAA File Format")-files.
Then set your *style* property to ST_PICTURE (to display it once) or ST_TILE_PICTURE (to tile it) and use the *text* property to locate the paa image you want to use, relative to your addon or mission folder (*absolute paths should not be used*).

[![](/wikidata/images/thumb/9/9a/Dialog_controls_picture.jpg/100px-Dialog_controls_picture.jpg)](offline_stub)

Dialog control showing a picture

```
class RscPicture
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_STATIC;
	idc = -1;
	style = ST_MULTI + ST_TITLE_BAR;
	colorBackground[] = { 0, 0, 0, 0 };
	colorText[] = { 1, 1, 1, 1 };
	font = "TahomaB";
	sizeEx = 0;
	lineSpacing = 0;
	text = "";
	fixedWidth = 0;
	shadow = 0;
	x = 0;
	y = 0;
	w = 0.2;
	h = 0.15;
	tooltipColorText[] = { 1, 1, 1, 1 };
	tooltipColorBox[] = { 1, 1, 1, 1 };
	tooltipColorShade[] = { 0, 0, 0, 0.65 };
};
```

### RscPictureKeepAspect

Same as RscPicture, but keeps the image the same ratio as in the source file.

```
class RscPictureKeepAspect : RscPicture
{
	style = ST_MULTI + ST_TITLE_BAR + ST_KEEP_ASPECT_RATIO;
};
```

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56") [1.56](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56")

### RscVideo

All settings are same as for pictures, only source file must be of *.OGV* format.
Two additional properties are available - *autoplay* (when 1, video starts automatically) and *loops* (defines how many times video will be played in loop).

For video encoding, you can use:

* [ffmpeg2theora](http://www.v2v.cc/~j/ffmpeg2theora/download)
* [Theora Converter .NET (GUI for ffmpeg2theora)](http://sourceforge.net/projects/theoraconverter/)

```
class RscVideo : RscPicture
{
	autoplay = 1;
	loops = 1;
};
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version ?")[?](offline_stub "Category:Introduced with Arma 3 version ? (page does not exist)")

### RscVideoKeepAspect

Same as [RscVideo](#RscVideo) but keeps the source video's aspect ratio.

```
class RscVideoKeepAspect : RscVideo
{
	autoplay = 1;
	loops = 1;
	style = ST_MULTI + ST_TITLE_BAR + ST_KEEP_ASPECT_RATIO;
};
```

## Other Classes

### Static background

[![](/wikidata/images/0/05/Dialog_controls_background.jpg)](offline_stub)

Semi-transparent background

One can also use this control type to add solid background to dialogs by simply leaving the *text* property empty. This way, it will look like a regular rectangle.

```
class MyRedBackgroundExample
{
	/* ... same as the text example, except for */
	colorBackground[] = { 1, 0.1, 0.1, 0.8 };
	text = "";
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_STATIC&oldid=376897>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")