From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.82") [1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")

Hover & click on the images for description

### Description

Description:
:   Searches for an element within array for which the code evaluates to true. Returns the zero-based index on success or -1 if not found.  
    Code on the right side of the command is evaluated for each element of the array, processed element can be referenced in code as [_x](Magic_Variables#x "Magic Variables").

    ⓘ

    findIf terminates as soon as it finds an element that fulfills the condition, thus it is more efficient than [count](count "count") in scenarios where a check for presence / absence of at least one element should be done (See [Example 2](#Example_2)).

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   array findIf code

Parameters:
:   array: [Array](Array "Array") - array to search in
:   code: [Code](Code "Code") - code defining an element to find, processed element can be referenced within the code as [_x](Magic_Variables#x "Magic Variables")

Return Value:
:   [Number](Number "Number") - zero-based position of the first array element for which the code evaluate to true, -1 if not found

### Examples

Example 1:
:   <private> _firstDead [=](a___b) [unit1, unit2, unit3] findIf { <not> <alive> [_x](Magic_Variables#x) }; // return index of the first dead unit

Example 2:
:   // two ways how to 'wait for all units to be dead':
    <waitUntil> { [unit1, unit2, unit3] findIf { <alive> [_x](Magic_Variables#x) } [==](a____b) -1 }; // fast, terminates as soon as it finds a living unit
    <waitUntil> { { <alive> [_x](Magic_Variables#x) } <count> [unit1, unit2, unit3] [==](a____b) 0 }; // slow, always goes through all array elements

### Additional Information

See also:
:   [find](find "find") [count](count "count")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=findIf&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=findIf&oldid=376518>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")