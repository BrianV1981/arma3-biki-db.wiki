From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Draws a dashed line around the outer edges of a trigger.

Execution:
:   [call](call "call")

Groups:
:   [Map and Markers](offline_stub "Category:Function Group: Map and Markers")

### Syntax

Syntax:
:   [triggers, distance] call BIS_fnc_drawAO

Parameters:
:   triggers: [Object](Object "Object") or [Array](Array "Array") - trigger or list of triggers that indicate AO
:   distance: [Number](Number "Number") - (Optional, default 50) number that decides distance between each new line drawn

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [Trigger1] <call> BIS_fnc_drawAO; // draws a dashed line around trigger1's outer edge, with 50m between each line

Example 2:
:   [Trigger1, 10] <call> BIS_fnc_drawAO; // draws a dashed line around trigger1's outer edge, with 10m between each line

Example 3:
:   [[Trigger1, Trigger2]] <call> BIS_fnc_drawAO; // draws dashed lines around multiple triggers, useful for multiple AOs in one mission

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_drawAO&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tryteyker-](offline_stub "User:Tryteyker-") - [c](offline_stub "Special:Contributions/Tryteyker-")
:   Posted on Sep 28, 2014 - 17:16 (UTC)
:   It is worth noting that the size, color and other attributes that the line may have are dependant on the trigger itself.
    The crucial attributes for the function to work properly seem to be the following:

    :   Activation: Anybody OR side player
    :   Size: Has to be bigger than 50x50 to be visible (below 50x50 it will not work properly as the function increments in 50 for each new line)

    The following attributes are saved by the function once it is called, all attributes originating from trigger:

    <private> _triggerPos [=](a___b) <position> [_x](Magic_Variables#x);
    _triggerPosX [=](a___b) _triggerPos <select> 0;
    _triggerPosY [=](a___b) _triggerPos <select> 1;
    _triggerArea [=](a___b) <triggerArea> [_x](Magic_Variables#x);
    _triggerSizeX [=](a___b) _triggerArea <select> 0;
    _triggerSizeY [=](a___b) _triggerArea <select> 1;
    _triggerSize [=](a___b) _triggerSizeX <max> _triggerSizeY;
    _triggerDir [=](a___b) _triggerArea <select> 2;
    _triggerType [=](a___b) _triggerArea <select> 3;
    _triggerText [=](a___b) <triggerText> [_x](Magic_Variables#x);
    _triggerActivation [=](a___b) <triggerActivation> [_x](Magic_Variables#x) <select> 0;
    _triggerPresent [=](a___b) <triggerActivation> [_x](Magic_Variables#x) <select> 1;

    This is taken directly from the function.
    Text will generally show up on the left hand side (*inside* the circle/rectangle) AND on the right hand side (*outside* the circle/rectangle).
    Size increments can be changed using *_this select 1*, another example provided above.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_drawAO&oldid=330782>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Map and Markers](offline_stub "Category:Function Group: Map and Markers")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")