From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the provided object's, model centre position in render version in format [PositionASL](Position#PositionASL "Position"), rather than transformed [boundingCenter](boundingCenter "boundingCenter") or [LandContact](Oxygen_2_-_Manual#LandContact "Oxygen 2 - Manual") vertices.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

### Syntax

Syntax:
:   getPosWorldVisual object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [PositionASL](Position#PositionASL "Position") - **the model centre**'s position (see [getPosWorld](getPosWorld "getPosWorld")) in render scope

### Examples

Example 1:
:   _obj <setPosWorld> getPosWorldVisual _obj;

Example 2:
:   _groundObj <modelToWorldVisualWorld> [0,0,0] <isEqualTo> getPosWorldVisual _groundObj; // true

Example 3:
:   <private> _waveHeight [=](a___b) ((boat <modelToWorldVisual> [0,0,0]) <vectorDiff> getPosWorldVisual boat) <select> 2;

### Additional Information

See also:
:   [getPosWorld](getPosWorld "getPosWorld") [setPosWorld](setPosWorld "setPosWorld") [visiblePosition](visiblePosition "visiblePosition") [getPosATLVisual](getPosATLVisual "getPosATLVisual") [getPosASLVisual](getPosASLVisual "getPosASLVisual") [visiblePositionASL](visiblePositionASL "visiblePositionASL") [modelToWorldVisual](modelToWorldVisual "modelToWorldVisual") [modelToWorldVisualWorld](modelToWorldVisualWorld "modelToWorldVisualWorld")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getPosWorldVisual&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getPosWorldVisual&oldid=377439>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")