From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

Hover & click on the images for description

### Description

Description:
:   Executes the given command(s) on every item of an [Array](Array "Array") in reversed order, compared to [forEach](forEach "forEach").

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")[Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   code forEachReversed array

Parameters:
:   code: [Code](Code "Code") to execute on each array item - available variables:

    * [_x](Magic_Variables#x "Magic Variables"): iterated item
    * [_forEachIndex](Magic_Variables#forEachIndex "Magic Variables"): item's index
:   array: [Array](Array "Array") - the array to iterate over

Return Value:
:   [Anything](Anything "Anything") - will return the value of last executed statement

### Examples

Example 1:
:   This command lets you easily iterate through an array from last to first element without modifying the array itself with [reverse](reverse "reverse") or using [for](for "for") loop with negative [step](step "step").

    // Will show numbers from 5 to 1 in the chat
    { <systemChat> <str> [_x](Magic_Variables#x) } forEachReversed [1, 2, 3, 4, 5];

Example 2:
:   Can be useful to walk through array while also deleting items from it, which you couldn't do with [forEach](forEach "forEach") as easily:

    <private> _array [=](a___b) [1, 1, 2, 2, 1, 1, 2, 2];
    {
    <if> ([_x](Magic_Variables#x) [==](a____b) 2) <then> { _array <deleteAt> [_forEachIndex](Magic_Variables#forEachIndex) };
    } forEachReversed _array;
    // _array will be [1,1,1,1] here

    Will not work with [forEach](forEach "forEach") as you might expect it:

    <private> _array [=](a___b) [1, 1, 2, 2, 1, 1, 2, 2];
    {
    <if> ([_x](Magic_Variables#x) [==](a____b) 2) <then> { _array <deleteAt> [_forEachIndex](Magic_Variables#forEachIndex) };
    } <forEach> _array;
    // _array will be [1, 1, 2, 1, 1, 2] here

Example 3:
:   Deleting items from array with more complex condition than just comparison.

    {
    <if> ([!](__a)<alive> [_x](Magic_Variables#x)) <then> { _vehicles <deleteAt> [_forEachIndex](Magic_Variables#forEachIndex) };
    } forEachReversed _vehicles;

### Additional Information

See also:
:   [Control Structures](Control_Structures "Control Structures") [forEach](forEach "forEach") [for](for "for") [apply](apply "apply") [while](while "while") [select](select "select") [findIf](findIf "findIf") [count](count "count") [deleteAt](deleteAt "deleteAt") [reverse](reverse "reverse")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=forEachReversed&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=forEachReversed&oldid=353029>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")