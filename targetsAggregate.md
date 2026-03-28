From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Aggregate candidates.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   [speaker, side, classname, position, timeMax] targetsAggregate candidates

Parameters:
:   speaker: [Object](Object "Object")
:   side: [Side](Side "Side") - if provided, a target with a side matching *side* will see it replaced by "$"
:   classname: [String](String "String") - CfgVehicles classname - if provided, a target with a type matching *classname* will see it replaced by "$"
:   position: [Position](Position "Position") (Z-value is ignored) - centre of a hardcoded 200m radius
:   timeMax: [Number](Number "Number") - max age of the target
:   candidates: [Array](Array "Array") of [Arrays](Array "Array") with [accuracy, target, targetSide, targetType, targetPosition, targetAge]

    * accuracy: [Number](Number "Number") - a coefficient, which reflects how close the returned result to the query filter. Range: 0..1, 1 being the best match
    * target: [Object](Object "Object") - the actual target object
    * targetSide: [Side](Side "Side") - side of the target
    * targetType: [String](String "String") - target [typeOf](typeOf "typeOf")
    * targetPosition: [Position2D](Position#Introduction "Position") - [x,y] of the target
    * targetAge: [Number](Number "Number") - the actual target age in seconds (can be negative)

    ⓘ

    See [targetsQuery](targetsQuery "targetsQuery") format.

Return Value:
:   [Array](Array "Array") with [countInfo, sideInfo, unitInfo, placeInfo, timeInfo, uCountInfo, uTypeInfo]

    * countInfo: [Array](Array "Array") - [[format](format "format") ["COUNT%1", index], count on index]
    * sideInfo: [Array](Array "Array") - [[format](format "format") ["SIDE%1", index], side or string] if string then $ == "equal to queried"
    * unitInfo: [Array](Array "Array") - [[format](format "format") ["UNIT%1", index], string] $ == "equal to queried", otherwise the "type" of the unit? Should be CfgVehicles config type I think
    * placeInfo: [Array](Array "Array") - [[format](format "format") ["PLACE%1", index], [[centerX, centerY], radius]]
    * timeInfo: [Array](Array "Array") - [[format](format "format") ["TIME%1", index], string or array] if string then $ == "equal to queried", otherwise [timeMin, timeMax]
    * uCountInfo: [Array](Array "Array") - [[format](format "format") ["UCOUNT%1", index], scalar count]
    * uTypeInfo: [Array](Array "Array") - [[format](format "format") ["UTYPE%1", index], string name] a classname? Will be format ["*%1", classname] if count > 1

### Examples

Example 1:
:   _aggregation [=](a___b) [<player>, <sideEnemy>, "", [], 0] targetsAggregate (<player> <targetsQuery> [<objNull>, <sideUnknown>, "", [], 0]);
    /*
    returns e.g
    [
    [
    ["COUNT0", 1],
    ["SIDE0", WEST],
    ["UNIT0", "B_Soldier_F"],
    ["PLACE0", [[<null>,<null>], 0, <null>]],
    ["TIME0", [-0.9, -0.9]],
    ["UCOUNT0", 1],
    ["UTYPE0", ...
    ]
    ]
    */

    with e.g

    * one Orca Helicopter
    * one T-100 Varsuk tank
    * one T-140K Angara tank
    * one MBT-52 Kuma tank (independent, set as enemy to blufor)

    /*
    [
    [["COUNT0",1],["SIDE0",EAST],["UNIT0","O_Heli_Light_02_dynamicLoadout_F"],["PLACE0",[[<null>,<null>],0,<null>]],["TIME0",[-0.982,-0.982]],["UCOUNT0",1],["UTYPE0","O_Heli_Light_02_dynamicLoadout_F"]],
    [["COUNT1",1],["SIDE1",GUER],["UNIT1","I_MBT_03_cannon_F"],["PLACE1",[[<null>,<null>],0,<null>]],["TIME1",[-0.982,-0.982]],["UCOUNT1",1],["UTYPE1","I_MBT_03_cannon_F"]],
    [["COUNT2",2],["SIDE2",EAST],["UNIT2","*Tank_F"],["PLACE2",[[<null>,<null>],4.34554,<null>]],["TIME2",[-0.982,-0.982]],["UCOUNT2",2],["UTYPE2","*O_MBT_02_cannon_F"]]]
    [
    [["COUNT0",1],["SIDE0",EAST],["UNIT0","O_Heli_Light_02_dynamicLoadout_F"],["PLACE0",[[<null>,<null>],0,<null>]],["TIME0",[-1,-1]],["UCOUNT0",1],["UTYPE0","O_Heli_Light_02_dynamicLoadout_F"]],
    [["COUNT1",1],["SIDE1",GUER],["UNIT1","I_MBT_03_cannon_F"],["PLACE1",[[<null>,<null>],0,<null>]],["TIME1",[-1,-1]],["UCOUNT1",1],["UTYPE1","I_MBT_03_cannon_F"]],
    [["COUNT2",2],["SIDE2",EAST],["UNIT2","*Tank_F"],["PLACE2",[[<null>,<null>],4.34565,<null>]],["TIME2",[-1,-1]],["UCOUNT2",2],["UTYPE2","*O_MBT_02_cannon_F"]]
    ]
    */

### Additional Information

See also:
:   [targets](targets "targets") [targetsQuery](targetsQuery "targetsQuery") [nearTargets](nearTargets "nearTargets") [targetKnowledge](targetKnowledge "targetKnowledge") [knowsAbout](knowsAbout "knowsAbout") [reveal](reveal "reveal") [forgetTarget](forgetTarget "forgetTarget") [setTargetAge](setTargetAge "setTargetAge") [getHideFrom](getHideFrom "getHideFrom")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=targetsAggregate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=targetsAggregate&oldid=377663>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")