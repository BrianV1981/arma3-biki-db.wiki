From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   See [BIS_fnc_param](BIS_fnc_param "BIS fnc param").
    Overloading default values is disabled in this variant.
    It's intended to be used where [_this](Magic_Variables#this "Magic Variables") is not used as an input param.

Execution:
:   [call](call "call")

Groups:
:   [Arrays](offline_stub "Category:Function Group: Arrays")

### Syntax

Syntax:
:   See [BIS_fnc_param](BIS_fnc_param "BIS fnc param")

Return Value:
:   *[Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")*

### Examples

Example 1:
:   <private> _array [=](a___b) [[_this](Magic_Variables#this), 0, [], [[]]] <call> <BIS_fnc_param>;
    _item [=](a___b) [_array,0,<true>,[<true>]] <call> BIS_fnc_paramIn;

### Additional Information

See also:
:   [BIS_fnc_param](BIS_fnc_param "BIS fnc param")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_paramIn&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Sep 06, 2014 - 23:00 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.28") [1.28](offline_stub "Category:Introduced with Arma 3 version 1.28") Use BIS_fnc_paramIn to load private path from parent parameters (loaded by [BIS_fnc_param](BIS_fnc_param "BIS fnc param"))

    <private> ["_parent","_child0","_child1"];
    _parent [=](a___b) [[_this](Magic_Variables#this), 0, [], [[]]] <call> <BIS_fnc_param>;
    _child0 [=](a___b) [_parent, 0, <missionNamespace>, [<missionNamespace>, <grpNull>, <objNull>]] <call> BIS_fnc_paramIn;
    _child1 [=](a___b) [_parent, 1, "", [""]] <call> BIS_fnc_paramIn;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_paramIn&oldid=327870>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Arrays](offline_stub "Category:Function Group: Arrays")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")