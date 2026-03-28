From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Skips all loop iterations ([for](for "for"), [forEach](forEach "forEach"), [while](while "while"), [findIf](findIf "findIf") etc).

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   break

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // prints 0, 1 and then exits
    <for> "_i" <from> 0 <to> 3 <do>
    {
    <if> (_i [==](a____b) 2) <then> { break };
    <systemChat> <str> _i;
    };

Example 2:
:   <private> _moneyHolder [=](a___b) <objNull>;
    {
    <if> ("Money_roll" <in> <items> [_x](Magic_Variables#x)) <then>
    {
    _moneyHolder [=](a___b) [_x](Magic_Variables#x);
    break;
    };
    } <forEach> <units> <group> <player>;
    <if> (<isNull> _moneyHolder) <then>
    {
    <hint> "We have to find this money.";
    }
    <else>
    {
    <hint> <format> ["%1 has the money!", <name> _moneyHolder];
    };

Example 3:
:   0 <spawn>
    {
    <private> _value [=](a___b) 0;
    <while> { _value [<](a_less_b) 10 } <do>
    {
    <if> (_value [==](a____b) 8) <then>
    {
    break; // 8 and 9 will never be printed
    };
    <systemChat> <str> _value ;
    _value [=](a___b) _value [+](_) 1;
    };
    };

### Additional Information

See also:
:   [continueWith](continueWith "continueWith") [continue](continue "continue") [breakWith](breakWith "breakWith") [breakOut](breakOut "breakOut")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=break&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=break&oldid=370194>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")