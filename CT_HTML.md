From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | CT_HTML (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

The HTML control is well known as the "notebook" in the Map-View of the game. It can display a text over more pages and can inherit links to other, own defined sections. It has some simple formatting possibilities. It also can display images.

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Commands: HTML](offline_stub "Category:Command Group: GUI Control - HTML")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_HTML 9
```

### C

#### colorBold

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of **bold** text (between <b> and tags).

```
colorBold[] = {1,1,1,1};
```

#### colorLink

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Text color of links (between <a href="#Sectionname> and </a>).

```
colorLink[] = {1,1,1,1};
```

#### colorLinkActive

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Text color of the active link (normaly the fist on in page).

```
colorLinkActive[] = {1,1,1,1};
```

#### colorPicture

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of transparent part of image.

```
colorPicture[] = {1,1,1,1};
```

#### colorPictureBorder

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the borader arround image.

```
colorPictureBorder[] = {0,0,0,0};
```

#### colorPictureLink

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of transparent part of image within links

```
colorPictureLink[] = {1,1,1,1};
```

#### colorPictureSelected

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of transparent part of image within active links.

```
colorPictureSelected[] = {1,1,1,1};
```

#### cycleAllLinks

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
cycleAllLinks = 0;
```

#### cycleLinks

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
cycleLinks = 0;
```

### F

#### filename

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The html file to load into the control at startup

```
filename = "a3\ui_f\data\html\RscFeedback.html";
```

### H

#### H1

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Header settings. Classes H1 to H6 as well as P are available.

| Properties of subclass (H1-H6,P) | | |
| --- | --- | --- |
| Name | Type | Remark |
| **font** | string | font to use for default text |
| **fontBold** | string | font to use within bold tags |
| **sizeEx** | [Float](Float "Float") | font size |

```
class H1
{
	font = "RobotoCondensed";
	fontBold = "RobotoCondensedBold";
	sizeEx = "(			(			(			((safezoneW / safezoneH) min 1.2) / 1.2) / 25) * 1.2)";
};
```

### N

#### nextPage

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Filename of image which is used as right arrow.

```
nextPage = "\A3\ui_f\data\gui\rsccommon\rschtml\arrow_right_ca.paa";
```

### P

#### P

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   See <#H1>.

```
class P
{
	font = "RobotoCondensed";
	fontBold = "RobotoCondensedBold";
	sizeEx = "(			(			(			((safezoneW / safezoneH) min 1.2) / 1.2) / 25) * 1)";
	align = "left";
};
```

#### prevPage

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Filename of image which is used as left arrow.

```
prevPage = "\A3\ui_f\data\gui\rsccommon\rschtml\arrow_left_ca.paa";
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscExample

```
class RscHTML
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_HTML;
	idc = -1;
	style = ST_LEFT;
	filename = "";
	colorBackground[] = {0,0,0,0};
	colorText[] = {1,1,1,1};
	colorBold[] = {1,1,1,1};
	colorLink[] = {1,1,1,0.75};
	colorLinkActive[] = {1,1,1,1};
	colorPicture[] = {1,1,1,1};
	colorPictureLink[] = {1,1,1,1};
	colorPictureSelected[] = {1,1,1,1};
	colorPictureBorder[] = {0,0,0,0};
	tooltipColorText[] = {1,1,1,1};
	tooltipColorBox[] = {1,1,1,1};
	tooltipColorShade[] = {0,0,0,0.65};
	class H1
	{
		font = "RobotoCondensed";
		fontBold = "RobotoCondensedBold";
		sizeEx = GUI_TEXT_SIZE_LARGE;
		align = "left";
	};
	class H2
	{
		font = "RobotoCondensed";
		fontBold = "RobotoCondensedBold";
		sizeEx = GUI_TEXT_SIZE_MEDIUM;
		align = "right";
	};
	class H3
	{
		font = "RobotoCondensed";
		fontBold = "RobotoCondensedBold";
		sizeEx = GUI_TEXT_SIZE_MEDIUM;
		align = "left";
	};
	class H4
	{
		font = "RobotoCondensed";
		fontBold = "RobotoCondensedBold";
		sizeEx = GUI_TEXT_SIZE_MEDIUM;
		align = "left";
	};
	class H5
	{
		font = "RobotoCondensed";
		fontBold = "RobotoCondensedBold";
		sizeEx = GUI_TEXT_SIZE_MEDIUM;
		align = "left";
	};
	class H6
	{
		font = "RobotoCondensed";
		fontBold = "RobotoCondensedBold";
		sizeEx = GUI_TEXT_SIZE_MEDIUM;
		align = "left";
	};
	class P
	{
		font = "RobotoCondensed";
		fontBold = "RobotoCondensedBold";
		sizeEx = GUI_TEXT_SIZE_MEDIUM;
		align = "left";
	};
	x = 0;
	y = 0;
	w = 0.1;
	h = 0.1;
	sizeEx = GUI_TEXT_SIZE_MEDIUM;
	prevPage = "\A3\ui_f\data\gui\rsccommon\rschtml\arrow_left_ca.paa";
	nextPage = "\A3\ui_f\data\gui\rsccommon\rschtml\arrow_right_ca.paa";
	shadow = 2;
};
```

## Other Examples

### Scripted Example

[![](/wikidata/images/thumb/6/60/A3_CT_HTML_EXAMPLE.jpg/300px-A3_CT_HTML_EXAMPLE.jpg)](offline_stub)

Scripted Example

1. Open [Eden Editor](offline_stub "Category:Eden Editor")
2. Save the mission
3. Create the file test.html in the mission folder and copy the html code from this page in it (see below)
4. Open the [Arma 3: Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console") and execute the sqf code

#### SQF Code

<disableSerialization>;
<private> _display [=](a___b) <findDisplay> 313 <createDisplay> "RscDisplayEmpty";
<private> _ctrlGroup [=](a___b) _display <ctrlCreate> ["RscControlsGroup", -1];
<private> _ctrlHTML [=](a___b) _display <ctrlCreate> ["RscHTML", -1, _ctrlGroup];
_ctrlGroup <ctrlSetPosition> [0,<safeZoneY> [+](_) 0.01,1,<safeZoneH> <-> 0.02];
_ctrlGroup <ctrlCommit> 0;
_ctrlHTML <ctrlSetPosition> [0,0,0.98,2];
_ctrlHTML <ctrlSetBackgroundColor> [0,0,0,1];
_ctrlHTML <ctrlCommit> 0;
_ctrlHTML <htmlLoad> "test.html"

#### test.html

```
<html>
	<head>
		<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
		<title>PageTitle</title>
	</head>
	<body>
		<h1><a name="FirstSection">First Section</a></h1>
		<p>This is the text to display in this section. You can write a lot of text here.</p>
		<br>
		<h1><a name="Alignment">Alignment</a></h1>
		<p>Text can be aligned left, center or right</p>
		<br>
		<p align="left"><a name="left">Left</a></p>
		<p align="center"><a name="center">Center</a></p>
		<p align="right">Right</p>
		<h1><a name="Font Sizes">Font Sizes</a></h1>
		<p>Out of the box the CT_HTML offers seven font sizes. These can be changed in the controls config.</p>
		<p>P (default)</p>
		<h1>H1</h1>
		<h2>H2</h2>
		<h3>H3</h3>
		<h4>H4</h4>
		<h5>H5</h5>
		<h6>H6</h6>
		<br>
		<h1><a name="Links">Links</a></h1>
		<p>It is possible to link to sections or websites.</p>
		<p><a href="#FirstSection">A link to the first section.</a></p>
		<p><a href="https://community.bistudio.com/wiki/HTML_File_Format">A link to the BIKI.</a></p>
		<br>
		<h1><a name="Images">Images</a></h1>
		<p>Images can also be displayed</p>
		<p align="center"><img src="\a3\ui_f_curator\data\logos\arma3_curator_logo_ca.paa" height="100" width="100"></p>
		<h1><a name="TextFormatting">Text Formatting</a></h1>
		<p>Text can also be <b>bold</b>. The color and font used for this can be defined in config.</p>
	</body>
</html>
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_HTML&oldid=342149>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")