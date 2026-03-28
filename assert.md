From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Tests a condition and if the condition is false, displays error on screen (if -showscripterrors enabled) and logs error into .rpt file. It does not interrupt the script execution.
    If script was pre-processed with [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers"), it will also show/log the error line number and the file name.

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   assert condition

Parameters:
:   condition: [Boolean](Boolean "Boolean")

Return Value:
:   [Boolean](Boolean "Boolean") - mirrors condition

### Examples

Example 1:
:   assert (1 [>](a_greater_b) 2);

    [![PreprocessFile.jpg](/wikidata/images/0/0a/PreprocessFile.jpg)](offline_stub)

Example 2:
:   Check function params (Faster alternative to [BIS_fnc_param](BIS_fnc_param "BIS fnc param"))

    some_func [=](a___b) {
    _0 [=](a___b) [_this](Magic_Variables#this) <select> 0;
    _1 [=](a___b) [_this](Magic_Variables#this) <select> 1;
    _2 [=](a___b) [_this](Magic_Variables#this) <select> 2;
    <if> ([!](__a)assert (
    <typeName> _0 [==](a____b) "ARRAY" [&&](a____b)
    <typeName> _1 [==](a____b) "STRING" [&&](a____b)
    <typeName> _2 [==](a____b) "SCALAR"
    )) <exitWith> { /* optional error logging */ };
    <hint> "Alright!";
    };
    [1,2,3] <call> some_func; // assert error
    [[1],"2",3] <call> some_func; // Alright!

### Additional Information

See also:
:   [try](try "try") [catch](catch "catch") [throw](throw "throw") [halt](halt "halt") [diag_captureFrame](diag_captureFrame "diag captureFrame") [diag_captureSlowFrame](diag_captureSlowFrame "diag captureSlowFrame") [diag_logSlowFrame](diag_logSlowFrame "diag logSlowFrame")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=assert&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[RoehrenRadio](offline_stub "User:RoehrenRadio") - [c](offline_stub "Special:Contributions/RoehrenRadio")
:   Posted on May 15, 2010 - 00:01 (UTC)
:   Returns false, if condition is false, and returns true, if condition is true.

Retrieved from "<https://community.bistudio.com/wiki?title=assert&oldid=363603>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")