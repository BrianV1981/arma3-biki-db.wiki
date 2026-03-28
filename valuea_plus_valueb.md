From Bohemia Interactive Community

(Redirected from [valuea plus valueb](index "valuea plus valueb"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Add two [Numbers](Number "Number"), concatenate two [Arrays](Array "Array") or two [Strings](String "String"), or create a copy of an Array or [HashMap](HashMap "HashMap").

    ⚠

    [Array](Array "Array") copy methods ARRAY + [] and + ARRAY have different behaviours:

    * ARRAY + [] creates copy of the 1st dimension, but preserves references in other dimensions ([shallow copy](https://en.wikipedia.org/wiki/Object_copying#Shallow_copy)).
    * + ARRAY clones every element, so if the array is multi-dimensional, the created copy contains no references ([deep copy](https://en.wikipedia.org/wiki/Object_copying#Deep_copy)).

    See [Example 6](#Example_6).

Groups:
:   [Math](offline_stub "Category:Command Group: Math")[Arrays](offline_stub "Category:Command Group: Arrays")[HashMap](offline_stub "Category:Command Group: HashMap")[Strings](offline_stub "Category:Command Group: Strings")

### Syntax 1

Syntax:
:   numberA + numberB

Parameters:
:   numberA: [Number](Number "Number")
:   numberB: [Number](Number "Number")

Return Value:
:   [Number](Number "Number") - the sum of *numberA* and *numberB*

### Syntax 2

Syntax:
:   + number

Parameters:
:   number: [Number](Number "Number")

Return Value:
:   [Number](Number "Number") - the value of the parameter *number*

### Syntax 3

Syntax:
:   arrayA + arrayB

Parameters:
:   arrayA: [Array](Array "Array") of [Anything](Anything "Anything")
:   arrayB: [Array](Array "Array") of [Anything](Anything "Anything")

Return Value:
:   [Array](Array "Array") of [Anything](Anything "Anything") - a new array filled with *arrayA* and *arrayB* elements, in that order

### Syntax 4

Syntax:
:   stringA + stringB

Parameters:
:   stringA: [String](String "String")
:   stringB: [String](String "String")

Return Value:
:   [String](String "String") - a string concatenating *stringA* and *stringB*

### Syntax 5

Syntax:
:   + array

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")

Return Value:
:   [Array](Array "Array") of [Anything](Anything "Anything") - a new instance of the provided array filled with same elements ([deep copy](https://en.wikipedia.org/wiki/Object_copying#Deep_copy))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

### Syntax 6

Syntax:
:   + hashMap

Parameters:
:   hashMap: [HashMap](HashMap "HashMap")

Return Value:
:   [HashMap](HashMap "HashMap") - a new instance of the provided [HashMap](HashMap "HashMap") filled with the same key-value pairs ([deep copy](https://en.wikipedia.org/wiki/Object_copying#Deep_copy))

### Examples

Example 1:
:   5 + 3 // returns 8
    -5 + -3 // returns -8

Example 2:
:   + 2 // returns 2
    + -7 // returns -7

Example 3:
:   _arrayA [=](a___b) [1,2,3];
    _arrayB [=](a___b) [3,4,5];
    _arrayAB [=](a___b) _arrayA + _arrayB; // _arrayAB = [1,2,3,3,4,5]
    // _arrayA and _arrayB remain unchanged

Example 4:
:   _result [=](a___b) "Hello" + " " + "there"; // "Hello there"

Example 5:
:   _arrayA [=](a___b) [1,2,3];
    _arrayB [=](a___b) + _arrayA;
    _arrayB <set> [0, 99]; // _arrayA = [1,2,3], _arrayB = [99,2,3]

Example 6:
:   Shallow copy with ARRAY + []:

    <private> _subArray [=](a___b) [1, 2, 3];
    <private> _array1 [=](a___b) [_subArray, 1, 2, 3];
    <private> _array2 [=](a___b) _array1 + [];
    _array2 <select> 0 <set> [0, "oops"];
    <hint> <str> _subArray; // ["oops", 2, 3]

    Deep copy with + ARRAY:

    <private> _subArray [=](a___b) [1, 2, 3];
    <private> _array1 [=](a___b) [_subArray, 1, 2, 3];
    <private> _array2 [=](a___b) + _array1;
    _array2 <select> 0 <set> [0, "oops"];
    <hint> <str> _subArray; // [1, 2, 3]

### Additional Information

See also:
:   [Operators](Operators "Operators") [pushBack](pushBack "pushBack") [append](append "append") [merge](merge "merge")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=%2B&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=%2B&oldid=377977>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math](offline_stub "Category:Command Group: Math")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")