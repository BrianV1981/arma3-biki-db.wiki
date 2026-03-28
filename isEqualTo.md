From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Performs strict comparison between var1 and var2 and returns [true](true "true") if equal, otherwise [false](false "false"). Strict means that it would check that both arguments are of the same data type and then compare the values.  
      
    Some differences between isEqualTo and [==](__ "=="):

    * It performs case sensitive comparison on [Strings](String "String")
    * It doesn't throw error when comparing different types, i.e. ("eleven" isEqualTo 11)
    * It can compare [Arrays](Array "Array"), [Script Handles](Script_Handle "Script Handle") and [Booleans](Boolean "Boolean") ([alive](alive "alive") [player](player "player") isEqualTo [true](true "true"))
    * It can compare non-existent game objects ([grpNull](grpNull "grpNull") isEqualTo [grpNull](grpNull "grpNull"))
    * It is slightly faster than [==](__ "=="), especially when comparing [Strings](String "String")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48") It can compare [Namespaces](Namespace "Namespace")

    ⓘ

    A compiled code is not equal to the same compiled code made final:

    _a [=](a___b) <compile> "123"; _b [=](a___b) <compileFinal> "123"; _a isEqualTo _b; // false

    ⚠

    When comparing [Arrays](Array "Array"), if an array contains [nil](nil "nil") element, the comparison will return [false](false "false"). For example:  

    <private> _array1 [=](a___b) [1, <nil>, 2];
    <private> _array2 [=](a___b) [1, <nil>, 2];
    _array1 isEqualTo _array2; // false

    UNLESS the compared arrays are the same array:

    <private> _array1 [=](a___b) [1, <nil>, 2];
    <private> _array2 [=](a___b) _array1;
    _array1 isEqualTo _array2; // true

    See: [isEqualRef](isEqualRef "isEqualRef") and [BIS_fnc_areEqual](BIS_fnc_areEqual "BIS fnc areEqual") vs [BIS_fnc_areEqualNotNil](BIS_fnc_areEqualNotNil "BIS fnc areEqualNotNil")

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   val1 isEqualTo val2

Parameters:
:   val1: [Anything](Anything "Anything")
:   val2: [Anything](Anything "Anything")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _arr1 [=](a___b) [1, [2, [3]]];
    _arr2 [=](a___b) [1, [2, [3]]];
    <if> (_arr1 isEqualTo _arr2) <then> { <hint> "Arrays match!" };

Example 2:
:   <if> (a isEqualTo b) <then> { <hint> "a is equal to b" };
    <if> [!](__a)(a isEqualTo b) <then> { <hint> "a is not equal to b" };

### Additional Information

See also:
:   [isNotEqualTo](isNotEqualTo "isNotEqualTo") [isEqualRef](isEqualRef "isEqualRef") [isEqualTypeAll](isEqualTypeAll "isEqualTypeAll") [isEqualTypeAny](isEqualTypeAny "isEqualTypeAny") [isEqualType](isEqualType "isEqualType") [isEqualTypeParams](isEqualTypeParams "isEqualTypeParams") [isEqualTypeArray](isEqualTypeArray "isEqualTypeArray") [a == b](a____b "a == b") [Operators](Operators "Operators")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isEqualTo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tajin](offline_stub "User:Tajin") - [c](offline_stub "Special:Contributions/Tajin")
:   Date unknown
:   Simply put, "isEqualTo" is a binary comparison. Therefor it is very fast but only accepts **100%** identical matches. In some other languages this is known as "===" instead of "==".

[Dedmen](offline_stub "User:Dedmen") - [c](offline_stub "Special:Contributions/Dedmen")
:   Date unknown
:   When comparing with nil result is [Nothing](Nothing "Nothing").

    <nil> isEqualTo <player>;

    Returns [Nothing](Nothing "Nothing") instead of expected [false](false "false")

    <diag_log> [<nil> isEqualTo <player>];

    Will print [bool]

Retrieved from "<https://community.bistudio.com/wiki?title=isEqualTo&oldid=336361>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")