From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

Hover & click on the images for description

### Description

Description:
:   Initialises a slider attribute control within the [Eden Editor](offline_stub "Category:Eden Editor"). Can also be used outside of [Eden Editor](offline_stub "Category:Eden Editor").

    ⓘ

    The slider and the edit control have to share the same controls group!

Execution:
:   [call](call "call")

Groups:
:   [Eden Editor](offline_stub "Category:Function Group: Eden Editor")

### Syntax

Syntax:
:   [ctrlSlider, ctrlEdit, unit, default] call BIS_fnc_initSliderValue

Parameters:
:   ctrlSlider: [Control](Control "Control") - slider control, usually the first control within the controls group
:   ctrlEdit: [Control](Control "Control") - edit Box, usually the second control within the controls group
:   unit: [String](String "String") - measurement unit added behind the number within the edit box ("%" by default)
:   default: [Number](Number "Number") - when present, only the value is set, functionality is not initialized

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [[_this](Magic_Variables#this) <controlsGroupCtrl> 100, [_this](Magic_Variables#this) <controlsGroupCtrl> 101, "m", 50] <call> BIS_fnc_initSliderValue;

Example 2:
:   // Execute in Eden Editor to preview the functionality
    <if> [!](__a)(<is3DEN>) <exitWith> {};
    <private> _display [=](a___b) <findDisplay> 313;
    <private> _GRID_H [=](a___b) <pixelGrid> [*](a___b) <pixelH> [*](a___b) 0.5;
    <private> _GRID_W [=](a___b) <pixelGrid> [*](a___b) <pixelW> [*](a___b) 0.5;
    // Function only works if slider and edit control share the same group
    <private> _ctrlGroup [=](a___b) _display <ctrlCreate> ["ctrlControlsGroupNoScrollbars", -100];
    _ctrlGroup <ctrlSetPosition> [0, 0, 101 [*](a___b) _GRID_W, 5 [*](a___b) _GRID_H];
    // Setup the slider
    <private> _ctrlSlider [=](a___b) _display <ctrlCreate> ["ctrlXSliderH", -101, _ctrlGroup];
    _ctrlSlider <ctrlSetPosition> [0, 0, 50 [*](a___b) _GRID_W, 5 [*](a___b) _GRID_H];
    _ctrlSlider <sliderSetRange> [100, 2000];
    // Setup the edit control
    <private> _ctrlEdit [=](a___b) _display <ctrlCreate> ["ctrlEdit", -102, _ctrlGroup];
    _ctrlEdit <ctrlSetPosition> [51 [*](a___b) _GRID_W, 0, 25 [*](a___b) _GRID_W, 5 [*](a___b) _GRID_H];
    _ctrlSlider <ctrlCommit> 0;
    _ctrlEdit <ctrlCommit> 0;
    _ctrlGroup <ctrlCommit> 0;
    // Set default value
    [_ctrlSlider, _ctrlEdit, "m", 200] <call> BIS_fnc_initSliderValue;
    // Added eventhandlers to controls
    [_ctrlSlider, _ctrlEdit, "m"] <call> BIS_fnc_initSliderValue;

### Additional Information

See also:
:   [Eden Editor: Configuring Attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_initSliderValue&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_initSliderValue&oldid=352075>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Eden Editor](offline_stub "Category:Function Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")