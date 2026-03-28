From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")

Hover & click on the images for description

### Description

Description:
:   Insert an element to the back of the given array. This command modifies the original array. (see also: [pushBackUnique](pushBackUnique "pushBackUnique"))

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   array pushBack element

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   element: [Anything](Anything "Anything")

Return Value:
:   [Number](Number "Number") - index of inserted element

### Examples

Example 1:
:   _arr [=](a___b) [1,2,3];
    _arr pushBack 4;
    <hint> <str> _arr; //[1,2,3,4]

Example 2:
:   _arr [=](a___b) [1,[2,4],3];
    (_arr <select> 1) pushBack [5,6];
    <hint> <str> _arr //[1,[2,4,[5,6]],3]

### Additional Information

See also:
:   [pushBackUnique](pushBackUnique "pushBackUnique") [select](select "select") [set](set "set") [resize](resize "resize") [reverse](reverse "reverse") [count](count "count") [find](find "find") [in](in "in") [forEach](forEach "forEach") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [arrayIntersect](arrayIntersect "arrayIntersect") [apply](apply "apply") [BIS_fnc_arrayPushStack](BIS_fnc_arrayPushStack "BIS fnc arrayPushStack") [BIS_fnc_arrayPush](BIS_fnc_arrayPush "BIS fnc arrayPush")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=pushBack&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Aug 01, 2014 - 21:15 (UTC)
:   (A3 1.26) It is recommended to use pushBack instead of [BIS_fnc_arrayPush](BIS_fnc_arrayPush "BIS fnc arrayPush").

    _array [=](a___b) [1,2,3];
    _array pushBack 4; //same as [_array, 4] call BIS_fnc_arrayPush;

[Skaronator](offline_stub "User:Skaronator") - [c](offline_stub "Special:Contributions/Skaronator")
:   Posted on Aug 23, 2014 - 21:35 (UTC)
:   It's highly recommended to use the new pushBack command, up to 43% faster than [set](set "set") and up to **11843%** faster [a plus b](a_plus_b "a plus b")!

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Nov 26, 2014 - 18:25 (UTC)
:   pushBack does not support [nil](nil "nil") while [set](set "set") and [a plus b](a_plus_b "a plus b") do. For example:

    _array [=](a___b) [];
    <for> "_i" <from> 0 <to> 3 <do>
    {
    _array pushBack <nil>;
    };
    <hint> <str> _array; //hint is []

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on May 21, 2015 - 10:52 (UTC)
:   Array "push" implementation using pushBack, alternative to [BIS_fnc_arrayPush](BIS_fnc_arrayPush "BIS fnc arrayPush")

    KK_fnc_push [=](a___b) {
    [_this](Magic_Variables#this) <select> 0 pushBack ([_this](Magic_Variables#this) <select> 1);
    [_this](Magic_Variables#this) <select> 0
    };
    // Example
    arr [=](a___b) [1,2,3];
    [arr, 4] <call> KK_fnc_push; //both arr and return of function are now [1,2,3,4]

[OOKexOo](offline_stub "User:OOKexOo") - [c](offline_stub "Special:Contributions/OOKexOo")
:   Posted on Oct 05, 2016 - 02:19 (UTC)
:   Note that pushBack does not create a new object.  
    Therefore, if you edit an object that was pushed back to an array, it also affects the object in the array.
    e.g.

    _first_squence [=](a___b) [1,2,3];
    _second_squence [=](a___b) [5,4];
    _first_squence pushBack _second_squence;
    <systemChat> <str> _first_squence // prints [1,2,3,[5,4]]]
    <reverse> _second_squence;
    <systemChat> <str> _first_squence // prints [1,2,3,[4,5]]]

    If you pushBack an array for instance, you can just copy it to generate a new object.
    e.g.  

    _first_squence pushBack [+](_)_second_squence;

Retrieved from "<https://community.bistudio.com/wiki?title=pushBack&oldid=377141>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")