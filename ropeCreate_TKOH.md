From Bohemia Interactive Community

(Redirected from [ropeCreate TKOH](index "ropeCreate TKOH"))

![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/24px-tkoh_logo_small.png) Take On Helicopters

![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/24px-Arma_3_logo_black.png) Arma 3

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

Hover & click on the images for description

### Description

Description:
:   Creates a rope.

Groups:
:   [Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")

### Syntax

Syntax:
:   ropeCreate [fromObject, fromPoint, toObject, toPoint, segments, length]

Parameters:
:   fromObject: [Object](Object "Object") - object where rope starts and which fly behavior will be affected
:   fromPoint: [Array](Array "Array") or [String](String "String") - specifies where on the object the rope should start, either a string (name of memory point) or an array of three numbers (vector in model coordinates).
:   toObject: [Object](Object "Object") - object which is automatically attached to other side of rope (can be objNull, rope will stay with free end)
:   toPoint: [Array](Array "Array") or [String](String "String") - specifies where on the object the rope should finish, either a string (name of memory point) or an array of three numbers (vector in model coordinates)
:   segments: [Number](Number "Number") - define number of segments to be created
:   length: [Number](Number "Number") - (Optional) rope length in meters

Return Value:
:   [Object](Object "Object")

### Alternative Syntax

Syntax:
:   ropeCreate [fromObject, fromPoint, length, segments, unroll, ropeType]

Parameters:
:   fromObject: [Object](Object "Object") - object where rope starts and which fly behavior will be affected
:   fromPoint: [Array](Array "Array") or [String](String "String") - specifies where on the object the rope should start, either a string (name of memory point) or an array of three numbers (vector in model coordinates)
:   length: [Number](Number "Number") - (Optional) rope length
:   segments: [Number](Number "Number") - (Optional) define number of rope segments
:   unroll: [Boolean](Boolean "Boolean") - (Optional, default false) true if rope starts at one place and falls down unrolling itself, false to create it already in full length

Return Value:
:   [Object](Object "Object")

### Examples

Example 1:
:   myRope [=](a___b) ropeCreate [<vehicle> <player>, "fastrope0", 10, 10, <true>];

### Additional Information

See also:
:   [ropeDestroy](ropeDestroy "ropeDestroy") [ropeDetach](ropeDetach "ropeDetach") [ropeSetCargoMass](ropeSetCargoMass "ropeSetCargoMass")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ropeCreate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a PhysX rope with given params. Since Arma 3 v2.14 the optional arguments can be skipped by setting them to [nil](nil "nil").

    ⓘ

    * *fromObject* has to be  [transport](ropeCreate_transport "ropeCreate/transport") vehicle, [alive](alive "alive") with  [rope attachment](enableRopeAttach "enableRopeAttach") enabled, *toObject* has to be an entity, alive with  [rope attachment](enableRopeAttach "enableRopeAttach") enabled.
    * ropeEndType is defined in config under "CfgNonAIVehicles" >> "RopeEnd"; see [Arma 3: Ropes](Arma_3__Ropes "Arma 3: Ropes"). Currently this is a hook that will be created on the end of the rope, and ropeEndDownVector is its orientation, [0,0,-1] for example. The "RopeEnd" is only shown when the rope is created object to object, it does not show on the open ended rope for some reason. There is currently no "RopeStart".
    * The rope creation is limited to 63 segments.

Groups:
:   [Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")

### Syntax

Syntax:
:   ropeCreate [fromObject, fromPoint, toObject, toPoint, length, ropeStart, ropeEnd, ropeType, nSegments]

Parameters:
:   fromObject: [Object](Object "Object") -  [transport](ropeCreate_transport "ropeCreate/transport") where the rope originates and which fly behavior will be affected
:   fromPoint: [String](String "String") or [Array](Array "Array") - position for the rope start, either a memory point [String](String "String") or relative offset [Array](Array "Array")
:   toObject: [Object](Object "Object") - entity which is automatically  [attached to](ropeAttachTo "ropeAttachTo") the end of the rope
:   toPoint: [String](String "String") or [Array](Array "Array") - position for the rope end, either a memory point [String](String "String") or relative offset [Array](Array "Array")
:   length: [Number](Number "Number") - (Optional, default -1) rope length in meters
:   ropeStart: [Array](Array "Array") with [ropeStartType, ropeStartDownVector] - (Optional, default ["", [0,0,-1]])

    * ropeStartType: [String](String "String") - type of the rope start (see description)
    * ropeStartDownVector: [String](String "String") or [Array](Array "Array"), either a memory point [String](String "String") or relative vector [Array](Array "Array"). If [String](String "String") is given, then ropeStartDownVector is calculated from fromPoint towards ropeStartDownVector memory point
:   ropeEnd: [Array](Array "Array") with [ropeEndType, ropeEndDownVector] - (Optional, default ["", [0,0,-1]]):

    * ropeEndType: [String](String "String") - type of the rope end (see description)
    * ropeEndDownVector: [String](String "String") or [Array](Array "Array"), either a memory point [String](String "String") or relative vector [Array](Array "Array"). If [String](String "String") is given, then ropeEndDownVector is calculated from toPoint towards ropeEndDownVector memory point

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
:   ropeType: [String](String "String") - (Optional, default "Rope") - rope type, CfgVehicles' classname

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")
:   nSegments: [Number](Number "Number") - (Optional, default -1) - number of rope segments (max 63)

Return Value:
:   [Object](Object "Object") - created rope or [objNull](objNull "objNull") on failure

### Alternative Syntax

Syntax:
:   ropeCreate [fromObject, fromPoint, length, ropeStart, ropeEnd, ropeType, nSegments]

Parameters:
:   fromObject: [Object](Object "Object") -  [transport](ropeCreate_transport "ropeCreate/transport") where the rope originates and which fly behavior will be affected
:   fromPoint: [String](String "String") or [Array](Array "Array") - position for the rope start, either a memory point [String](String "String") or relative offset [Array](Array "Array")
:   length: [Number](Number "Number") - rope length in meters
:   ropeStart: [Array](Array "Array") with [ropeStartType, ropeStartDownVector] - (Optional, default ["", [0,0,-1]])

    * ropeStartType: [String](String "String") - type of the rope start (see description)
    * ropeStartDownVector: [String](String "String") or [Array](Array "Array"), either a memory point [String](String "String") or relative vector [Array](Array "Array"). If [String](String "String") is given, then ropeStartDownVector is calculated from fromPoint towards ropeStartDownVector memory point
:   ropeEnd: [Array](Array "Array") with [ropeEndType, ropeEndDownVector] - (Optional, default ["", [0,0,-1]])

    * ropeEndType: [String](String "String") - type of the rope end (see description)
    * ropeEndDownVector: [Array](Array "Array") - relative vector

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
:   ropeType: [String](String "String") - (Optional, default "Rope") - rope type, CfgVehicles' classname

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")
:   nSegments: [Number](Number "Number") - (Optional, default -1) - number of rope segments (max 63)

Return Value:
:   [Object](Object "Object") - created rope or [objNull](objNull "objNull") on failure

### Examples

Example 1:
:   myRope [=](a___b) ropeCreate [<vehicle> <player>, "slingload0", myCargo, [0, 0, 0], 10];

Example 2:
:   myRope [=](a___b) ropeCreate [veh1, [0, 0, -2], veh2, [0, 0, 0], 10];

Example 3:
:   Free end rope (Alt Syntax):

    myRope [=](a___b) ropeCreate [<vehicle> <player>, [0, 0, 0], 10];

Example 4:
:   A rope with a hook on the end:

    myRope [=](a___b) ropeCreate [heli, "slingload0", <player>, [0, 0, 2], 20, [], ["RopeEnd", [0, 0, -1]]];

Example 5:
:   Since 2.14:

    myRope [=](a___b) ropeCreate [<vehicle> <player>, [0, 0, 0], 10, <nil>, <nil>, <nil>, 50];

### Additional Information

See also:
:   [Arma 3: Ropes](Arma_3__Ropes "Arma 3: Ropes") [ropeDestroy](ropeDestroy "ropeDestroy") [ropeDetach](ropeDetach "ropeDetach") [ropes](ropes "ropes") [ropeSegments](ropeSegments "ropeSegments")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ropeCreate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tajin](offline_stub "User:Tajin") - [c](offline_stub "Special:Contributions/Tajin")
:   Posted on Nov 08, 2014 - 14:57 (UTC)
:   Doesn't work well for towing vehicles on the ground.  
    Their wheels don't turn freely and have a LOT of friction. You'll most likely end up flipping the vehicle over if you try to tow it.  
      
    Also note that ropes can be destroyed/cut by shooting at them.  
    **Edit:** see [setTowParent](setTowParent "setTowParent") since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")!

[Feint](offline_stub "User:Feint") - [c](offline_stub "Special:Contributions/Feint")
:   Posted on Jan 04, 2015 - 03:24 (UTC)
:   Pay special attention to what is your **fromObject** and what is your **toObject** as this will have an impact on the physics of the rope.  
      
    *For example:* If you want to tow an Assault CRRC from a heavier Speedboat Minigun, attach two boats together with a rope. If you drive the Speedboat Minigun and set the CRRC as the fromObject, the rope will have almost no elasticity and the CRRC will yank around as you tow it. However, if you set the CRRC as the toObject, the rope will have more elasticity and will be a little friendlier for the CRRC when you are towing it.

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on May 22, 2024 - 04:20 (UTC)
:   Following simulations are considered transports by that transport config list:

    "motorcycle"
    "car"
    "carx"
    "tankx"
    "airplanex"
    "helicopterrtd"
    "shipx"
    "submarinex"
    "paraglide"
    "parachute"

    There could be more but unlisted there, but these should cover majority of the vehicles in all mods.

Retrieved from "<https://community.bistudio.com/wiki?title=ropeCreate&oldid=377047>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Scripting Commands](offline_stub "Category:Take On Helicopters: New Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Command Group: Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")
* [Introduced with Arma 3 version 1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")