From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

Hover & click on the images for description

### Description

Description:
:   Converts position from object model space to world space in render time scope. For ASL version see [modelToWorldVisualWorld](modelToWorldVisualWorld "modelToWorldVisualWorld").

    ⚠

    For [scaled objects](setObjectScale "setObjectScale"), the relative position will first be [multiplied](vectorMultiply "vectorMultiply") by the object scale.  
    For example, if the object scale is 2, _obj modelToWorldVisual [0,1,0] will be offset **2 meters** from the model center ([0,0,0]).

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

### Syntax

Syntax:
:   object modelToWorldVisual modelPos

Parameters:
:   object: [Object](Object "Object")
:   modelPos: [Array](Array "Array") - in format [PositionRelative](Position#PositionRelative "Position") ([x,y,z] offset relative to the model centre)

Return Value:
:   [PositionAGL](Position#PositionAGL "Position") - world position

### Examples

Example 1:
:   _aboveAndBehindPlayer [=](a___b) <player> modelToWorldVisual [0,-1,3];

### Additional Information

See also:
:   [modelToWorld](modelToWorld "modelToWorld") [vectorModelToWorldVisual](vectorModelToWorldVisual "vectorModelToWorldVisual") [getPosWorldVisual](getPosWorldVisual "getPosWorldVisual") [worldToModelVisual](worldToModelVisual "worldToModelVisual") [worldToModel](worldToModel "worldToModel") [selectionPosition](selectionPosition "selectionPosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=modelToWorldVisual&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=modelToWorldVisual&oldid=377834>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")