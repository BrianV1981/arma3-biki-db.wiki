From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Defines a try-catch structure. This sets up an [exception handling](Exception_handling "Exception handling") block. Any thrown exception in a try block is caught in a [catch](catch "catch") block. The structured exception block has the following form:

    try
    { /* block that can throw exception */ }
    <catch>
    { /* block that processes the exception. Exception is described in the _exception variable */ };

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   try code

Parameters:
:   code: [Code](Code "Code")

Return Value:
:   [Exception Type](Exception_handling "Exception handling")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

### Alternative Syntax

Syntax:
:   args try code

Parameters:
:   args: [Anything](Anything "Anything") - passed arguments, will be put in *_this* variable inside the "code"
:   code: [Code](Code "Code")

Return Value:
:   [Exception Type](Exception_handling "Exception handling")

### Examples

Example 1:
:   try { <throw> "invalid argument" } <catch> { <hint> <str> [_exception](Magic_Variables#exception) };

Example 2:
:   123 try { <if> ([_this](Magic_Variables#this) [!=](a____b) 123) <throw> "invalid argument" } <catch> { <hint> <str> [_exception](Magic_Variables#exception) };

Example 3:
:   try {
    <if> (a [>](a_greater_b) b) <throw> "Error: some error"; // OK
    // the command argument is static
    } <catch> {
    <hint> <str> [_exception](Magic_Variables#exception);
    };
    try {
    _someFunc [=](a___b) {
    // ...
    };
    <if> (a [>](a_greater_b) b) <throw> (<call> _someFunc); // NOT OK
    // the command argument is dynamic
    // _someFunc is called first to get the value regardless of (a > b) outcome
    } <catch> {
    <hint> <str> [_exception](Magic_Variables#exception);
    };
    try {
    _someFunc [=](a___b) {
    // ...
    };
    <if> (a [>](a_greater_b) b) <then> {<throw> (<call> _someFunc)}; // OK
    // the command argument is dynamic
    // _someFunc is only called when (a > b) is true
    } <catch> {
    <hint> <str> [_exception](Magic_Variables#exception);
    };

### Additional Information

See also:
:   [Exception handling](Exception_handling "Exception handling") [throw](throw "throw") [catch](catch "catch")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=try&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jun 09, 2015 - 20:52 (UTC)
:   Do not expect this behave like Javascript try catch and ignore all errors. But it does have one useful behaviour. Normally when a runtime error occurs in SQF (unlike when there is compile error) it continues to execute till the end. But if the script is placed in try {} scope and [throw](throw "throw") is used upon error, the script immediately terminates, exits the try {} scope and enters [catch](catch "catch") {} scope. This way it is possible to process possible exceptions in civilised manner.

Retrieved from "<https://community.bistudio.com/wiki?title=try&oldid=369368>"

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