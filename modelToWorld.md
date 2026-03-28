From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Translates relative position from object model space to world space in [PositionAGL](Position#PositionAGL "Position") format.  
    This command will take into account [vectorUp](vectorUp "vectorUp") of the object when calculating relative coordinates.
    For the [PositionASL](Position#PositionASL "Position") version of this command, see [modelToWorldWorld](modelToWorldWorld "modelToWorldWorld").

    ⚠

    For [scaled objects](setObjectScale "setObjectScale"), the relative position will first be [multiplied](vectorMultiply "vectorMultiply") by the object scale.  
    For example, if the object scale is 2, _obj modelToWorld [0,1,0] will be offset **2 meters** from the model center ([0,0,0]).

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   model modelToWorld position

Parameters:
:   model: [Object](Object "Object")
:   position: [PositionRelative](Position#PositionRelative "Position") - [x,y,z] offset relative to the model centre

Return Value:
:   [PositionAGL](Position#PositionAGL "Position") - translated world position

### Examples

Example 1:
:   _aboveAndBehindPlayer [=](a___b) <player> modelToWorld [0,-1,3];

### Additional Information

See also:
:   [vectorModelToWorld](vectorModelToWorld "vectorModelToWorld") [modelToWorldVisual](modelToWorldVisual "modelToWorldVisual") [worldToModel](worldToModel "worldToModel") [modelToWorldWorld](modelToWorldWorld "modelToWorldWorld") [modelToWorldVisualWorld](modelToWorldVisualWorld "modelToWorldVisualWorld") [selectionPosition](selectionPosition "selectionPosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=modelToWorld&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dr_Eyeball](offline_stub "User:Dr Eyeball") - [c](offline_stub "Special:Contributions/Dr Eyeball")
:   Posted on Feb 18, 2007 - 01:55 (UTC)
:   The *worldPos* parameter appears to be a relative offset to the position of *object*, so it can often simply be [0,0,0].  
    **Example:** to position an object *_obj* relative to the position of another object *_relObj* with on offset of *_offset*, try:

    _offset [=](a___b) [[_x](Magic_Variables#x),[_y](Magic_Variables#y),_z];
    _worldPos [=](a___b) _relObj modelToWorld _offset;
    _obj <setPos> _worldPos;

[ManDay](offline_stub "User:ManDay (page does not exist)") - [c](offline_stub "Special:Contributions/ManDay")
:   Posted on Jul 24, 2007 - 17:45 (UTC)
:   The object model space has got its Z-Axis along the object's [vectorUp](vectorUp "vectorUp"),
    its Y-Axis along the object's [vectorDir](vectorDir "vectorDir"),
    while its X-Axis goes along [vectorDir x VectorUp](https://en.wikipedia.org/wiki/Cross_product) (meaning as the X-Axis in a [right-handed cartesian coordiante system](https://en.wikipedia.org/wiki/Cartesian_coordinate_system#In_three_dimensions)).

[Dr_Eyeball](offline_stub "User:Dr Eyeball") - [c](offline_stub "Special:Contributions/Dr Eyeball")
:   Posted on May 08, 2008 - 08:05 (UTC)
:   If your object requires a new direction, ensure you call [setDir](setDir "setDir") *prior* to [setPosATL](setPosATL "setPosATL") when using modelToWorld.
    Calling setDir afterwards will skew its position otherwise.

    _ladder <setDir> _angle;
    _ladder <setPosATL> (_building modelToWorld [[_x](Magic_Variables#x), [_y](Magic_Variables#y), _z]);

[Hduregger](offline_stub "User:Hduregger") - [c](offline_stub "Special:Contributions/Hduregger")
:   Posted on Feb 06, 2011 - 20:41 (UTC)
:   The z height returned changes dynamically with the height of waves beneath the object, if the object is located over sea.
    The z height returned by [getPosATL](getPosATL "getPosATL") and [getPosASL](getPosASL "getPosASL") does not change like this.
    This was tested by continuously retrieving the position of a static object, like the cross in the empty/corpses category, placed over sea or land.
    modelToWorld behaves similar to [getPos](getPos "getPos") but it does not give the same result, therefore

    _obj modelToWorld [0.0, 0.0, 0.0]

    is **not** the same as

    <getPos> _obj;

    .

Retrieved from "<https://community.bistudio.com/wiki?title=modelToWorld&oldid=377424>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")