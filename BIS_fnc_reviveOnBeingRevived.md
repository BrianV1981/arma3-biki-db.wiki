From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

Hover & click on the images for description

### Description

Description:
:   Used to execute specific code locally on every client whenever "being revived" flag changes.

Execution:
:   [call](call "call")

Groups:
:   [Revive](offline_stub "Category:Function Group: Revive")

### Syntax

Syntax:
:   [nil, flagState, unit] call BIS_fnc_reviveOnBeingRevived

Parameters:
:   nil: [Nothing](Nothing "Nothing") - *This parameter has not been implemented*
:   flagState: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) flag state - [true](true "true") or [false](false "false")
:   unit: [Object](Object "Object") - unit to set the flag for

Return Value:
:   [Boolean](Boolean "Boolean") - returns [true](true "true") or [Nothing](Nothing "Nothing") if state didn't change

### Examples

Example 1:
:   [<nil>, <true>, squadLeader] <call> BIS_fnc_reviveOnBeingRevived;

### Additional Information

See also:
:   [Arma 3: Revive](Arma_3__Revive "Arma 3: Revive") [BIS_fnc_reenableRevive](BIS_fnc_reenableRevive "BIS fnc reenableRevive") [BIS_fnc_reviveAllowed](BIS_fnc_reviveAllowed "BIS fnc reviveAllowed") [BIS_fnc_reviveBleedOut](BIS_fnc_reviveBleedOut "BIS fnc reviveBleedOut") [BIS_fnc_reviveDamageReset](BIS_fnc_reviveDamageReset "BIS fnc reviveDamageReset") [BIS_fnc_reviveDebug](BIS_fnc_reviveDebug "BIS fnc reviveDebug") [BIS_fnc_reviveEhDammaged](BIS_fnc_reviveEhDammaged "BIS fnc reviveEhDammaged") [BIS_fnc_reviveEhHandleDamage](BIS_fnc_reviveEhHandleDamage "BIS fnc reviveEhHandleDamage") [BIS_fnc_reviveEhHandleHeal](BIS_fnc_reviveEhHandleHeal "BIS fnc reviveEhHandleHeal") [BIS_fnc_reviveEhKilled](BIS_fnc_reviveEhKilled "BIS fnc reviveEhKilled") [BIS_fnc_reviveEhRespawn](BIS_fnc_reviveEhRespawn "BIS fnc reviveEhRespawn") [BIS_fnc_reviveEnabled](BIS_fnc_reviveEnabled "BIS fnc reviveEnabled") [BIS_fnc_reviveGet3dIcons](BIS_fnc_reviveGet3dIcons "BIS fnc reviveGet3dIcons") [BIS_fnc_reviveGetActionIcon](BIS_fnc_reviveGetActionIcon "BIS fnc reviveGetActionIcon") [BIS_fnc_reviveIconControl](BIS_fnc_reviveIconControl "BIS fnc reviveIconControl") [BIS_fnc_reviveInit](BIS_fnc_reviveInit "BIS fnc reviveInit") [BIS_fnc_reviveIsValid](BIS_fnc_reviveIsValid "BIS fnc reviveIsValid") [BIS_fnc_reviveIsValidSecure](BIS_fnc_reviveIsValidSecure "BIS fnc reviveIsValidSecure") [BIS_fnc_reviveOnForcingRespawn](BIS_fnc_reviveOnForcingRespawn "BIS fnc reviveOnForcingRespawn") [BIS_fnc_reviveOnState](BIS_fnc_reviveOnState "BIS fnc reviveOnState") [BIS_fnc_reviveOnStateJIP](BIS_fnc_reviveOnStateJIP "BIS fnc reviveOnStateJIP") [BIS_fnc_reviveSecureUnit](BIS_fnc_reviveSecureUnit "BIS fnc reviveSecureUnit")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_reviveOnBeingRevived&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_reviveOnBeingRevived&oldid=349314>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Revive](offline_stub "Category:Function Group: Revive")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")