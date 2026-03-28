From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](Category_Introduced_with_Operation_Flashpoint_version_1.00 "Category:Introduced with Operation Flashpoint version 1.00") [1.00](Category_Introduced_with_Operation_Flashpoint_version_1.00 "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](Category_Introduced_with_Operation_Flashpoint__Elite_version_1.00 "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](Category_Introduced_with_Operation_Flashpoint__Elite_version_1.00 "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](Category_Introduced_with_Armed_Assault_version_1.00 "Category:Introduced with Armed Assault version 1.00") [1.00](Category_Introduced_with_Armed_Assault_version_1.00 "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](Category_Introduced_with_Arma_2_version_1.00 "Category:Introduced with Arma 2 version 1.00") [1.00](Category_Introduced_with_Arma_2_version_1.00 "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00") [1.00](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](Category_Introduced_with_Arma_3_version_0.50 "Category:Introduced with Arma 3 version 0.50") [0.50](Category_Introduced_with_Arma_3_version_0.50 "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the negation of a Boolean expression. This means [true](true "true") becomes [false](false "false") and vice versa.

Alias:
:   [not](not "not")

Groups:
:   [Variables](Category_Command_Group__Variables "Category:Command Group: Variables")[Math](Category_Command_Group__Math "Category:Command Group: Math")

### Syntax

Syntax:
:   ! a

Parameters:
:   a: [Boolean](Boolean "Boolean")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   The code

    <private> _isAlive [=](a___b) <alive> <player>;
    <if> (!_isAlive) <then>
    {
    <hint> "The player is dead!";
    };

    is the same as

    <private> _isAlive [=](a___b) <alive> <player>;
    <if> (<not> _isAlive) <then>
    {
    <hint> "The player is dead!";
    };

### Additional Information

See also:
:   [not](not "not") [Operators](Operators "Operators")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=!_a&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=!_a&oldid=369088>"

[Categories](Special_Categories "Special:Categories"):

* [Scripting Commands](Category_Scripting_Commands "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](Category_Introduced_with_Operation_Flashpoint_version_1.00 "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](Category_Operation_Flashpoint__New_Scripting_Commands "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](Category_Operation_Flashpoint__Scripting_Commands "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](Category_Operation_Flashpoint__Elite__Scripting_Commands "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](Category_ArmA__Armed_Assault__Scripting_Commands "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](Category_Arma_2__Scripting_Commands "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](Category_Arma_2__Operation_Arrowhead__Scripting_Commands "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](Category_Take_On_Helicopters__Scripting_Commands "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](Category_Arma_3__Scripting_Commands "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](Category_Command_Group__Variables "Category:Command Group: Variables")
* [Command Group: Math](Category_Command_Group__Math "Category:Command Group: Math")

Hidden category:

* [Maintenance/RV](Category_Maintenance_RV "Category:Maintenance/RV")