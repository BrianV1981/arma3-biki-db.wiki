From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Creates [Post Process Effects](Post_Process_Effects "Post Process Effects") specified by effect name and priority.  
    Supported effects:

    * ["RadialBlur"](Post_Process_Effects#RadialBlur "Post Process Effects")
    * ["ChromAberration"](Post_Process_Effects#ChromAberration "Post Process Effects")
    * ["WetDistortion"](Post_Process_Effects#WetDistortion "Post Process Effects")
    * ["ColorCorrections"](Post_Process_Effects#ColorCorrections "Post Process Effects")
    * ["DynamicBlur"](Post_Process_Effects#DynamicBlur "Post Process Effects")
    * ["FilmGrain"](Post_Process_Effects#FilmGrain "Post Process Effects")
    * ["ColorInversion"](Post_Process_Effects#ColorInversion "Post Process Effects")
    * ["SSAO"](Post_Process_Effects#SSAO "Post Process Effects")
    * ["Resolution"](Post_Process_Effects#Resolution "Post Process Effects")

Groups:
:   [Camera Control](offline_stub "Category:Command Group: Camera Control")

### Syntax

Syntax:
:   ppEffectCreate [name, priority]

Parameters:
:   name: [String](String "String") - name of effect type
:   priority: [Number](Number "Number") - unique priority, defines order of applying effect to the scene. If there is another effect using the same priority, creation will fail

Return Value:
:   [Number](Number "Number") - handle or -1 if failed

### Alternative Syntax

Syntax:
:   ppEffectCreate [[name1, priority1], ...]

Parameters:
:   nameN: [String](String "String") - name of effect type
:   priorityN: [Number](Number "Number") - unique priority, defines order of applying effect to the scene. If there is another effect using the same priority, creation will fail

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number") or [Nothing](Nothing "Nothing") if failed

### Examples

Example 1:
:   _ppGrain [=](a___b) ppEffectCreate ["filmGrain", 2005];

Example 2:
:   If an effect ID is already used, the effect is not created. Use the following:

    <private> _name [=](a___b) "ChromAberration";
    <private> _priority [=](a___b) 200;
    <private> _handle [=](a___b) -1;
    <while>
    {
    _handle [=](a___b) ppEffectCreate [_name, _priority];
    _handle [<](a_less_b) 0;
    } <do> {
    _priority [=](a___b) _priority [+](_) 1;
    };
    // _handle can be used here as usual

    or

    <private> _name [=](a___b) "ChromAberration";
    <private> _priority [=](a___b) 200;
    <private> _handle [=](a___b) -1;
    <waitUntil> { _handle [=](a___b) ppEffectCreate [_name, _priority]; _priority [=](a___b) _priority [+](_) 1; _handle [>](a_greater_b) 0; };
    // _handle can be used here as usual

### Additional Information

See also:
:   [Post Process Effects](Post_Process_Effects "Post Process Effects") [ppEffectForceInNVG](ppEffectForceInNVG "ppEffectForceInNVG") [ppEffectEnable](ppEffectEnable "ppEffectEnable") [ppEffectEnabled](ppEffectEnabled "ppEffectEnabled") [ppEffectDestroy](ppEffectDestroy "ppEffectDestroy") [ppEffectCommit](ppEffectCommit "ppEffectCommit") [ppEffectCommitted](ppEffectCommitted "ppEffectCommitted") [ppEffectAdjust](ppEffectAdjust "ppEffectAdjust")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ppEffectCreate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jun 29, 2009 - 22:33 (UTC)
:   For some examples, check [this forums' topic](http://forums.bistudio.com/showthread.php?t=75528).

[Raymix (DayZ)](offline_stub "User:Raymix (DayZ) (page does not exist)") - [c](offline_stub "Special:Contributions/Raymix (DayZ)")
:   Posted on Jun 24, 2015 - 04:08 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")

    "wetDistortion" only works if handle is used.

Retrieved from "<https://community.bistudio.com/wiki?title=ppEffectCreate&oldid=376949>"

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