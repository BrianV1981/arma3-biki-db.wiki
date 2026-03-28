From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   When used on a person,the given move is started immediately (without transition).

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") it is possible to play [gesture states](gestureState "gestureState") (define in config under "CfgGesturesMale" [>>](config_greater_greater_name) "states" for male soldiers).
    In addition, it is also possible to play [move states](animationState "animationState") (define in config under "CfgMovesMaleSdr" [>>](config_greater_greater_name) "states" for male soldiers) as gestures if they have a valid mask defined in their configs (for example, weapon switching animations have a "WeaponSwitching" mask that only affects the upper body, so they work correctly with this command).

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")

### Syntax

Syntax:
:   soldier switchGesture moveName

Parameters:
:   soldier: [Object](Object "Object")
:   moveName: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Alternative Syntax

Syntax:
:   soldier switchGesture [moveName, time, blendFactor, resetAim]

Parameters:
:   soldier: [Object](Object "Object")
:   moveName: [String](String "String") - entry from "CfgMovesMaleSdr" [>>](config_greater_greater_name) "states" or "CfgGesturesMale" [>>](config_greater_greater_name) "states"
:   time: [Number](Number "Number") - (Optional, default 0) normalised time, in range 0..1, where 0 = beginning of the animation, and 1 = end of the animation
:   blendFactor: [Number](Number "Number") - (Optional, default 1) how much to blend the current animation with the new animation, in range 0..1, where 0 = current animation, and 1 = new animation. When 1 is used, the switching is instant (not smooth).
:   resetAim: [Boolean](Boolean "Boolean") - (Optional, default true) whether the aim/head direction should be reset after switching

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   soldierOne switchGesture "Wave";

Example 2:
:   // Create a dummy agent that copies your moves
    ai1 [=](a___b) <createAgent> [<typeOf> <player>, <getPosATL> <player>, [], 0, "NONE"];
    ai1 <disableAI> "ALL";
    <onEachFrame>
    {
    ai1 <setAnimSpeedCoef> <getAnimSpeedCoef> <player>;
    ai1 <setVectorDir> <vectorDir> <player>;
    <private> _m [=](a___b) <animationState> <player>;
    <private> _g [=](a___b) <gestureState> <player>;
    <private> _i [=](a___b) <getUnitMovesInfo> <player>;
    <private> _a [=](a___b) <getUnitMovesInfo> ai1;
    <if> (<animationState> ai1 [!=](a____b) _m [||](a_or_b) <abs>(_i [#](a_hash_b) 1 <-> _a [#](a_hash_b) 1) [>](a_greater_b) 0.1) <then>
    {
    ai1 <switchMove> [_m, _i [#](a_hash_b) 0, _i [#](a_hash_b) 3, <false>];
    };
    <if> ((<gestureState> ai1 [!=](a____b) _g [||](a_or_b) <abs>(_i [#](a_hash_b) 6 <-> _a [#](a_hash_b) 6) [>](a_greater_b) 0.1) [&&](a____b) (_g [!=](a____b) "<none>" [&&](a____b) _g <find> "_player" [<](a_less_b) 0)) <then>
    {
    ai1 switchGesture [_g, _i [#](a_hash_b) 5, _i [#](a_hash_b) 8, <false>];
    };
    }

### Additional Information

See also:
:   [playGesture](playGesture "playGesture") [getUnitMovesInfo](getUnitMovesInfo "getUnitMovesInfo") [switchMove](switchMove "switchMove")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=switchGesture&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Aug 31, 2010 - 18:42 (UTC)
:   Rpt says "Not implemented" as of OA 1.54.

Retrieved from "<https://community.bistudio.com/wiki?title=switchGesture&oldid=376921>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")