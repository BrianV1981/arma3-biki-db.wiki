From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the preprocessed content of the given file. The preprocessor is C-like, it supports comments using /* */ and [PreProcessor Commands](PreProcessor_Commands "PreProcessor Commands"). The preprocessor also adds a default debug entrypoint for compiler at the begining of script: #line 1 "aFilename"  
      
    The **#line** keyword can be used in any script that are not preprocess, or with preprocess script with extra macro to protect reserverd sharp character. The format is:  
    **#line** <number> "<name>"  
    followed by new line. <number> could be only positive integer and <name> could be any name. This will be used only if an error occurs in the script. The error will contain the line:
    File <filename>, line <linenumber>  
    where <filename> will be the <name> you set and <linenumber> will be <number> + how many lines it is from the **#line** line. If the error happened on the line right under **#line** it will add 0 to <number>, if on second line, it will add 1 etc.  
      
    It is possible to use more than one **#line** keywords, but it seems having just one at the top for little script is enough to pinpoint position of the error easily.

    ⚠

    If the file you are loading is not prepared using UTF-8 encoding and contains some characters  [with codes](toArray "toArray") > 127, they might convert incorrectly

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   preprocessFileLineNumbers fileName

Parameters:
:   fileName: [String](String "String") - path to the file

Return Value:
:   [String](String "String") - file content containing #line 1 "aFilename"

### Examples

Example 1:
:   _string [=](a___b) preprocessFileLineNumbers "A3\ui_f\scripts\IGUI\RscUnitInfo.sqf"

    Result is:   
    #line 1 "A3\ui_f\scripts\IGUI\RscUnitInfo.sqf"  
    disableserialization;  
    ........

### Additional Information

See also:
:   [fileExists](fileExists "fileExists") [preprocessFile](preprocessFile "preprocessFile") [loadFile](loadFile "loadFile") [Function](Function "Function") [SQF Syntax](SQF_Syntax "SQF Syntax") [call](call "call") [spawn](spawn "spawn") [execVM](execVM "execVM") [PreProcessor Commands](PreProcessor_Commands "PreProcessor Commands")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=preprocessFileLineNumbers&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Dec 17, 2013 - 13:44 (UTC)
:   The main difference between [preprocessFile](preprocessFile "preprocessFile") and preprocessFileLineNumbers is that the latter adds #line keyword to the target file, which allows to log the __LINE__ error happened at and the __FILE__ error happened in.  
    [![PreprocessFile.jpg](/wikidata/images/0/0a/PreprocessFile.jpg)](offline_stub)

[code34](offline_stub "User:Code34") - [c](offline_stub "Special:Contributions/code34")
:   Posted on Nov 04, 2017 - 10:16 (UTC)
:   The #line directive get's removed from the output.  
    So to add a custom #line directive before while using preprocessFileLineNumbers, you have to use a preprocessor macro like this:  
    *#define* DEBUG(sharp,name) sharp##line 0 name  
    and add this at the right place in your code  
    DEBUG(#,"your filename");
    This way you can have custom filenames in error messages.

Retrieved from "<https://community.bistudio.com/wiki?title=preprocessFileLineNumbers&oldid=364516>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")