From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns an object's rendered position (z value above surface underneath) in render time scope. Same as [getPosVisual](getPosVisual "getPosVisual").

    ⚠

    This command must **not** be used for actual 3D calculations. See [getPos](getPos "getPos") for an explanation.

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")[Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

### Syntax

Syntax:
:   visiblePosition object

Parameters:
:   object: [Object](Object "Object") - name of the object

Return Value:
:   [PositionAGLS](Position#PositionAGLS "Position")

### Examples

Example 1:
:   _playerRenderedPos [=](a___b) visiblePosition <player>;

### Additional Information

See also:
:   [getPosVisual](getPosVisual "getPosVisual") [getPosATLVisual](getPosATLVisual "getPosATLVisual") [getPosASLVisual](getPosASLVisual "getPosASLVisual") [getPosWorldVisual](getPosWorldVisual "getPosWorldVisual") [visiblePositionASL](visiblePositionASL "visiblePositionASL") [position](position "position") [getPos](getPos "getPos") [getPosATL](getPosATL "getPosATL") [getPosASL](getPosASL "getPosASL") [getPosASLW](getPosASLW "getPosASLW")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=visiblePosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Jan 26, 2022 - 15:15 (UTC)
:   Note that this command returns the position in [AGLS](Position#PositionAGLS "Position") format (Z is measured from the nearest surface below). For example the value of Z is 0 even if the object is resting on top of a building.  
    For use with draw commands, such as [drawIcon3D](drawIcon3D "drawIcon3D"), an [AGL](Position#PositionAGL "Position") position is needed. The following alternatives can be used, depending on where the icon is intended to be shown:

    <ASLToAGL> <getPosWorldVisual> _object // object center in model coordinates, i.e [0,0,0]
    <ASLToAGL> <getPosASLVisual> _object // object land contact (e.g. floor of a building)
    <unitAimPositionVisual> _object // object's aiming position, i.e where the AI aim at, such as a soldier's chest
    _object <modelToWorldVisual> _relativePos // custom position in model coordinates. if _relativePos is [0,0,0], it'll be the same as ASLToAGL getPosWorldVisual _object

Retrieved from "<https://community.bistudio.com/wiki?title=visiblePosition&oldid=363616>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")
* [Command Group: Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")