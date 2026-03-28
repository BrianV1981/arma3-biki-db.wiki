From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Reads and processes the content of the specified file. Preprocessor is C-like, supports comments using // or /* and */ and [PreProcessor Commands](PreProcessor_Commands "PreProcessor Commands").
    Due to the hard-drive access this command executes and the lack of caching this command should not be used in time-critical script loops.

    ⚠

    If the file you are loading is not prepared using UTF-8 encoding and contains some characters  [with codes](toArray "toArray") > 127, they might convert incorrectly.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   preprocessFile fileName

Parameters:
:   fileName: [String](String "String") - path to the file and name of the file

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   _content [=](a___b) preprocessFile "myFunction.sqf";

### Additional Information

See also:
:   [fileExists](fileExists "fileExists") [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers") [loadFile](loadFile "loadFile") [Function](Function "Function") [SQF Syntax](SQF_Syntax "SQF Syntax") [call](call "call") [spawn](spawn "spawn") [execVM](execVM "execVM") [PreProcessor Commands](PreProcessor_Commands "PreProcessor Commands")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=preprocessFile&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Alef](offline_stub "User:Alef") - [c](offline_stub "Special:Contributions/Alef")
:   Posted on Mar 04, 2008 - 22:35 (UTC)
:   File path is always relative to mission directory. If script dir\a.sqf includes dir\b.sqf, use "dir\b.sqf" and not "b.sqf".

[Kju](offline_stub "User:Kju") - [c](offline_stub "Special:Contributions/Kju")
:   Posted on Jul 08, 2011 - 10:59 (UTC)
:   Use [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers") instead as it provides more context information on error.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Dec 17, 2013 - 13:44 (UTC)
:   [![PreprocessFile.jpg](/wikidata/images/0/0a/PreprocessFile.jpg)](offline_stub)

    The main difference between preprocessFile and [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers") is that the latter adds #line directive to the target file, which allows to log the __LINE__ error happened at and the __FILE__ error happened in.

[BrotherhoodOfHam](offline_stub "User:BrotherhoodOfHam") - [c](offline_stub "Special:Contributions/BrotherhoodOfHam")
:   Posted on Jul 25, 2014 - 18:43 (UTC)
:   Essentially what the preprocessFile command does is it refers to the contents of a file as a string:  
    Example 1:  
    boop.html:

    ```
    <t align = 'center' valign = 'middle' shadow = '0' size = '2'>structured text</t>
    ```

    init.sqf:

    _text [=](a___b) <parseText> preprocessFile "boop.html";
    <hint> _text;

    This is especially useful for long strings, and it works on files with any file extension as long as they can be edited with a text editor.  
    Example 2:  
    init.sqf:

    <hint> preprocessFile "description.ext";
    <copyToClipboard> preprocessFile "mission.sqm";

    The above is all valid. However, using *.jpg or any other files saved in an image format is not possible.

Retrieved from "<https://community.bistudio.com/wiki?title=preprocessFile&oldid=349792>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")