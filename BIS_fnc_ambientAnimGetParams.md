From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Feeds params of given animset to [BIS_fnc_ambientAnim](BIS_fnc_ambientAnim "BIS fnc ambientAnim").

Execution:
:   [call](call "call")

Groups:
:   [Ambient](offline_stub "Category:Function Group: Ambient")

### Syntax

Syntax:
:   animType call BIS_fnc_ambientAnimGetParams

Parameters:
:   animType: [String](String "String") - can be:

    * "STAND1"
    * "STAND2"
    * "STAND_U1"
    * "STAND_U2"
    * "STAND_U3"
    * "WATCH"
    * "WATCH2"
    * "GUARD"
    * "LISTEN_BRIEFING"
    * "LEAN_ON_TABLE"
    * "LEAN"
    * "SIT_AT_TABLE"
    * "SIT1"
    * "SIT"
    * "SIT3"
    * "SIT_U1"
    * "SIT_U2"
    * "SIT_U3"
    * "SIT_HIGH1"
    * "SIT_HIGH"
    * "SIT_LOW"
    * "SIT_LOW_U"
    * "SIT_SAD1"
    * "SIT_SAD2"
    * "KNEEL"
    * "REPAIR_VEH_PRONE"
    * "REPAIR_VEH_KNEEL"
    * "REPAIR_VEH_STAND"
    * "PRONE_INJURED_U1"
    * "PRONE_INJURED_U2"
    * "PRONE_INJURED"
    * "KNEEL_TREAT"
    * "KNEEL_TREAT2"
    * "BRIEFING"
    * "BRIEFING_POINT_LEFT"
    * "BRIEFING_POINT_RIGHT"
    * "BRIEFING_POINT_TABLE"

Return Value:
:   [Array](Array "Array") - animation parameters

### Examples

Example 1:
:   <private> _animParams [=](a___b) "KNEEL" <call> BIS_fnc_ambientAnimGetParams;

### Additional Information

See also:
:   [BIS_fnc_ambientAnimCombat](BIS_fnc_ambientAnimCombat "BIS fnc ambientAnimCombat") [BIS_fnc_ambientAnim](BIS_fnc_ambientAnim "BIS fnc ambientAnim")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_ambientAnimGetParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_ambientAnimGetParams&oldid=348306>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Ambient](offline_stub "Category:Function Group: Ambient")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")