From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Play set of ambient animations on given unit. If the unit should react to combat, use [BIS_fnc_ambientAnimCombat](BIS_fnc_ambientAnimCombat "BIS fnc ambientAnimCombat") instead.

    ⓘ

    Animations can be cancelled using _unit <call> BIS_fnc_ambientAnim__terminate.

Execution:
:   [call](call "call")

Groups:
:   [Ambient](offline_stub "Category:Function Group: Ambient")

### Syntax

Syntax:
:   [unit, animationSet, equipmentLevel, snapTo, interpolate, attachToLogic] call BIS_fnc_ambientAnim

Parameters:
:   unit: [Object](Object "Object") - unit that will play the animations
:   animationSet: [String](String "String") - the animation set to play. Possible values:

    *some values are missing due to duplicate results, e.g "STAND" does the same as "STAND1"*

    |  |  |  |
    | --- | --- | --- |
    | * STAND1 * STAND2 * STAND_U1 * STAND_U2 * STAND_U3 * WATCH * WATCH2 * GUARD * LISTEN_BRIEFING * LEAN_ON_TABLE * LEAN | * SIT_AT_TABLE * SIT1 * SIT * SIT3 * SIT_U1 * SIT_U2 * SIT_U3 * SIT_HIGH1 * SIT_HIGH * SIT_LOW * SIT_LOW_U * SIT_SAD1 * SIT_SAD2 | * KNEEL * REPAIR_VEH_PRONE * REPAIR_VEH_KNEEL * REPAIR_VEH_STAND * PRONE_INJURED_U1 * PRONE_INJURED_U2 * PRONE_INJURED * KNEEL_TREAT * KNEEL_TREAT2 * BRIEFING * BRIEFING_POINT_LEFT * BRIEFING_POINT_RIGHT * BRIEFING_POINT_TABLE |
:   equipmentLevel: [String](String "String") - the equipment level of the unit. Possible values:

    * NONE
    * LIGHT
    * MEDIUM
    * FULL
    * ASIS
    * RANDOM
:   snapTo: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) the object where the unit will be snapped to
:   interpolate: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) should try to interpolate into the ambient animation. Works only for some default stances
:   attachToLogic: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to [attach](attachTo "attachTo") the unit to the created logic object, forcing it in one position

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [<player>, "STAND1", "ASIS"] <call> BIS_fnc_ambientAnim;

Example 2:
:   // will search for a chair within 2 meters around the unit and will place the unit on it
    [_unit, "SIT", "NONE"] <call> BIS_fnc_ambientAnim;

### Additional Information

See also:
:   [BIS_fnc_ambientAnimCombat](BIS_fnc_ambientAnimCombat "BIS fnc ambientAnimCombat") [BIS_fnc_ambientAnimGetParams](BIS_fnc_ambientAnimGetParams "BIS fnc ambientAnimGetParams")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_ambientAnim&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[PierreMGI](offline_stub "User:PierreMGI") - [c](offline_stub "Special:Contributions/PierreMGI")
:   Posted on Feb 19, 2016 - 04:24 (UTC)
:   In 3den editor, place a blufor unit (B_soldier_A_F) near a camping chair (land_campingChair_V2_F).  
    In init field of the unit:  

    [[this](Magic_Variables#this_2), "SIT2"] <call> BIS_fnc_ambientAnim;
    0 [=](a___b) [this](Magic_Variables#this_2) <spawn> {
    <waitUntil> { <behaviour> [_this](Magic_Variables#this) [==](a____b) "combat"};
    [_this](Magic_Variables#this) <call> BIS_fnc_ambientAnim__terminate;
    };

    When this unit is aware of a threat, he will quit the "ambient animation" and will able to return fire.  
    Note: [BIS_fnc_ambientAnimCombat](BIS_fnc_ambientAnimCombat "BIS fnc ambientAnimCombat") doesn't need this script but the list of animations is limited.

[PierreMGI](offline_stub "User:PierreMGI") - [c](offline_stub "Special:Contributions/PierreMGI")
:   Posted on Aug 08, 2016 - 01:37 (UTC)
:   To make this command working in MP (hosted server tested)

    [[this](Magic_Variables#this_2), "SIT2"] <call> BIS_fnc_ambientAnim; // wrong! the first JIP will throw the unit to position [0,0,0]
    <if> (<isServer>) <then> { [[this](Magic_Variables#this_2), "SIT2"] <call> BIS_fnc_ambientAnim; }; // wrong! only player located on server will see the animation
    <if> (<local> [this](Magic_Variables#this_2)) <then> { [[this](Magic_Variables#this_2), "SIT2"] <call> BIS_fnc_ambientAnim; }; // OK, best way
    <if> (<isServer>) <then> { [[this](Magic_Variables#this_2), "SIT2"] <remoteExecCall> ["BIS_fnc_ambientAnim"]; }; // OK

[Icaruk](offline_stub "User:Icaruk") - [c](offline_stub "Special:Contributions/Icaruk")
:   Posted on Aug 11, 2016 - 16:33 (UTC)
:   Be careful using this function multiple times on MP, it creates a Logic using [createUnit](createUnit "createUnit") (which is global).  
    If you use it on 20 units, 20 additional logics will be created.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_ambientAnim&oldid=329376>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Ambient](offline_stub "Category:Function Group: Ambient")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")