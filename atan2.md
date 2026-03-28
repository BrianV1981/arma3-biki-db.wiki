From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   [![atan.jpg](/wikidata/images/thumb/7/7d/atan.jpg/300px-atan.jpg)](offline_stub)

    ArcTangent of *y/x*. Used to determine the angle of a vector *[y,x]*. Result in [Degrees](Number#Degrees "Number") between -180 and 180.

    ⓘ

    This command can handle *x* being 0, unlike when using [atan](atan "atan"), and will return 90

    ⚠

    This command has [higher precedence](SQF_Syntax#Rules_of_Precedence "SQF Syntax") than the [select](select "select") command, therefore beware of the case below:

    _pos <select> 0 atan2 (_pos <select> 1) // error
    (_pos <select> 0) atan2 (_pos <select> 1) // OK

    Alternatively, consider using the [#](a_hash_b "a hash b") operator: _pos [#](a_hash_b) 0 atan2 _pos [#](a_hash_b) 1

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax

Syntax:
:   y atan2 x

Parameters:
:   y: [Number](Number "Number")
:   x: [Number](Number "Number")

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   _yx [=](a___b) [5,3];
    _degrees [=](a___b) (_yx <select> 0) atan2 (_yx <select> 1); // 59.0362

Example 2:
:   Get direction from _obj1 to _obj2:

    _vd [=](a___b) <getPosASL> _obj2 <vectorDiff> <getPosASL> _obj1;
    _dir [=](a___b) (_vd <select> 0) atan2 (_vd <select> 1); // _dir range from -180 to +180
    _dir [=](a___b) (_dir [+](_) 360) [%](a___b) 360; // _dir range from 0 to 360

Example 3:
:   Get relative direction from _obj1 to _obj2:

    _yx [=](a___b) _obj1 <worldToModel> <getPosASL> _obj2;
    _dir [=](a___b) (_yx <select> 0) atan2 (_yx <select> 1); // _dir range from -180 to +180
    _dir [=](a___b) (_dir [+](_) 360) [%](a___b) 360; // _dir range from 0 to 360

### Additional Information

See also:
:   [atan](atan "atan") [tan](tan "tan") [sin](sin "sin") [cos](cos "cos") [asin](asin "asin") [acos](acos "acos") [rad](rad "rad") [pi](pi "pi") [vectorCos](vectorCos "vectorCos") [BIS_fnc_dirTo](BIS_fnc_dirTo "BIS fnc dirTo") [getRelPos](getRelPos "getRelPos") [getRelDir](getRelDir "getRelDir")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=atan2&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=atan2&oldid=363173>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")