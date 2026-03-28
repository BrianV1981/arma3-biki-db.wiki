From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Enable / disable [Post Process Effects](Post_Process_Effects "Post Process Effects")

    ⚠

    If effect fails to get enabled (can check it with [ppEffectEnabled](ppEffectEnabled "ppEffectEnabled")) try adding a little [sleep](sleep "sleep") in front of it.

Groups:
:   [Camera Control](offline_stub "Category:Command Group: Camera Control")

### Syntax 1

Syntax:
:   effect ppEffectEnable enable

Parameters:
:   effect: [String](String "String") - name of the effect
:   enable: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Syntax 2

Syntax:
:   effect ppEffectEnable enable

Parameters:
:   effect: [Number](Number "Number") - handle of the effect
:   enable: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Syntax 3

Syntax:
:   effectArray ppEffectEnable enable

Parameters:
:   effectArray: [Array](Array "Array") of [Numbers](Number "Number") - array of effect handles
:   enable: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   "colorCorrections" ppEffectEnable <true>;

Example 2:
:   _hndl ppEffectEnable <true>;

Example 3:
:   [_hndl1, _hndl2] ppEffectEnable <true>;

### Additional Information

See also:
:   [Post Process Effects](Post_Process_Effects "Post Process Effects") [ppEffectForceInNVG](ppEffectForceInNVG "ppEffectForceInNVG") [ppEffectDestroy](ppEffectDestroy "ppEffectDestroy") [ppEffectCreate](ppEffectCreate "ppEffectCreate") [ppEffectEnabled](ppEffectEnabled "ppEffectEnabled") [ppEffectCommit](ppEffectCommit "ppEffectCommit") [ppEffectCommitted](ppEffectCommitted "ppEffectCommitted") [ppEffectAdjust](ppEffectAdjust "ppEffectAdjust")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ppEffectEnable&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Pi123263](offline_stub "User:Pi123263") - [c](offline_stub "Special:Contributions/Pi123263")
:   Posted on Apr 06, 2024 - 13:32 (UTC)
:   Using ppEffectEnable immediatelly enables/disables the effect. If you want the effect to fade in/out it might be better to use ppEffectAdjust.
    If you want to fade out an effect using ppEffectAdjust you can set the values for the command back to the default and then use ppEffectCommit to set the time for the fadeout.
      
    Example:
    Activate effect:

    "colorCorrections" <ppEffectAdjust> [1,1,0,[0,0,0,0],[0,0,0,0.24],[1,1,1,0],[0.6,0.5,0,0,-0.1,0.4,0.8]];
    "colorCorrections" ppEffectEnable <true>;
    "colorCorrections" <ppEffectCommit> 0;

    And then fade the effect out over 10 seconds:

    "colorCorrections" <ppEffectAdjust> [1,1,0,[0,0,0,0],[1,1,1,1],[0.299, 0.587, 0.114, 0],[-1,-1,0,0,0,0,0]];
    "colorCorrections" <ppEffectCommit> 10;

Retrieved from "<https://community.bistudio.com/wiki?title=ppEffectEnable&oldid=363568>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Camera Control](offline_stub "Category:Command Group: Camera Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")