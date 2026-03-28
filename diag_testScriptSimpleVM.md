From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.16") [2.16](offline_stub "Category:Introduced with Arma 3 version 2.16")

Hover & click on the images for description

⚠

Only available in [Diagnostic](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe")/[Profiling](Performance_Profiling "Performance Profiling") branch(es).

### Description

Description:
:   Outputs the provided SQF code's end code.

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")[Performance Profiling](offline_stub "Category:Command Group: Performance Profiling")

### Syntax

Syntax:
:   diag_testScriptSimpleVM code

Parameters:
:   code: [Code](Code "Code") - the code to process

Return Value:
:   [Array](Array "Array")

### Examples

Example 1:
:   <private> _result [=](a___b) diag_testScriptSimpleVM { <leader> [_x](Magic_Variables#x) [==](a____b) [_x](Magic_Variables#x) [&&](a____b) { <alive> [_x](Magic_Variables#x) [&&](a____b) { <not> <captive> [_x](Magic_Variables#x) } } };
    <hint> <str> _result;
    /*
    ["Success", 360, "
    0000:const any
    0010:unary leader (variants 3)
    0060:const any
    0070:binary == (variants 2)
    00C8:jmpIfFalse 0160
    00D8:const any
    00E8:unary alive (variants 1)
    0108:jmpIfFalse 0160
    0118:const any
    0128:unary captive (variants 1)
    0148:unary not (variants 1)
    0160:ret(implicit)
    "]
    */

### Additional Information

See also:
:   [Arma 3: Diagnostics Exe](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe") [Performance Profiling](Performance_Profiling "Performance Profiling")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_testScriptSimpleVM&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_testScriptSimpleVM&oldid=373686>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.16](offline_stub "Category:Introduced with Arma 3 version 2.16")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Diagnostic Branch](offline_stub "Category:Arma 3: Scripting Commands: Diagnostic Branch")
* [Arma 3: Scripting Commands: Profiling Branch](offline_stub "Category:Arma 3: Scripting Commands: Profiling Branch")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")
* [Command Group: Performance Profiling](offline_stub "Category:Command Group: Performance Profiling")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")