From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Throws an exception. The exception is processed by first [catch](catch "catch") block. This command will terminate further execution of the code.

    ⚠

    Avoid using alternative shorthand syntax if you are planning on preparing your exception information dynamically, as it will have to be generated first regardless of the condition of the [if](if "if") statement before it, as shown in [Example 3](#Example_3).

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   throw exception

Parameters:
:   exception: [Anything](Anything "Anything") - value that is put into the [_exception](Magic_Variables#exception) variable inside [catch](catch "catch") block

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

### Alternative Syntax

Syntax:
:   ifType throw exception

Parameters:
:   ifType: [If Type](If_Type "If Type") - if the condition returns [true](true "true"), *exception* is thrown
:   exception: [Anything](Anything "Anything") - value that is put into the [_exception](Magic_Variables#exception) variable inside [catch](catch "catch") block

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <try> { throw "invalid argument" } <catch> { <hint> <str> [_exception](Magic_Variables#exception) };

Example 2:
:   123 <try> { <if> ([_this](Magic_Variables#this) [!=](a____b) 123) throw "invalid argument" } <catch> { <hint> <str> [_exception](Magic_Variables#exception) };

Example 3:
:   The correct usage of shorthand alt syntax:

    <try>
    {
    <if> (a [>](a_greater_b) b)
    throw "Error: some error"; // OK - the command argument is static
    }
    <catch>
    {
    <hint> <str> [_exception](Magic_Variables#exception);
    };

    <try>
    {
    <if> (a [>](a_greater_b) b)
    throw (<call> _someFunc); // NOT OK - the command argument is dynamic
    // _someFunc is called first to get the value regardless of (a > b) outcome
    }
    <catch>
    {
    <hint> <str> [_exception](Magic_Variables#exception);
    };

    <try>
    {
    <if> (a [>](a_greater_b) b) <then> { throw (<call> _someFunc) }; // OK - the command argument is dynamic
    // _someFunc is only called when (a > b) is true
    }
    <catch>
    {
    <hint> <str> [_exception](Magic_Variables#exception);
    };

### Additional Information

See also:
:   [Exception handling](Exception_handling "Exception handling") [try](try "try") [catch](catch "catch")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=throw&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=throw&oldid=377911>"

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