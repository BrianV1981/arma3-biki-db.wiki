From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   This command is an alias for [compile](compile "compile")(Final) (prefixHeader + [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers") path). See description of [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers") for more details.  
    In addition, this command can also compile [SQF Bytecode](SQF_Bytecode "SQF Bytecode") files, which can reduce compilation time. If both a .sqf file and .sqfc file are pressing in the the path, this command will automatically compile the .sqfc file.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   compileScript [path, final, prefixHeader]

Parameters:
:   path: [String](String "String") - path to script file
:   final: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) compile final, see [compileFinal](compileFinal "compileFinal")
:   prefixHeader: [String](String "String") - (Optional, default "") value added at the beginning of the file

Return Value:
:   [Code](Code "Code")

### Examples

Example 1:
:   compileScript ["a3\props_f_enoch\military\equipment\scripts\meteo.sqf"];
    // has the same functionality as
    <compile> <preprocessFileLineNumbers> "a3\props_f_enoch\military\equipment\scripts\meteo.sqf";

### Additional Information

See also:
:   [compile](compile "compile") [compileFinal](compileFinal "compileFinal") [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers") [preprocessFile](preprocessFile "preprocessFile") [call](call "call") [spawn](spawn "spawn")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=compileScript&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=compileScript&oldid=365141>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")