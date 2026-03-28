From Bohemia Interactive Community

Category: [Data Types](offline_stub "Category:Data Types")

An **Array** is a list of items of varying [variable types](offline_stub "Category:Data Types") (including other arrays). Different types can coexist within the same array.

See also: [Arrays](offline_stub "Category:Arrays")

⚠

Since Arma 3 v1.56, arrays are limited to maximum of **9,999,999** (sometimes 10,000,000) elements.

## Working With Arrays

### Array Properties

An array variable is a **reference** to the array (see [Wikipedia reference page](https://en.wikipedia.org/wiki/Reference_(computer_science)));
this means that if the array is edited, all the scripts/functions using a reference to this array will see the edition.

<private> _myArray [=](a___b) ["a", "b", "c"];
<private> _myNewArray [=](a___b) _myArray;
_myArray <set> [1, "z"];
_myNewArray <select> 1; // will be "z"

An array set through [setVariable](setVariable "setVariable") does not need to be assigned again if you modify it by reference:

<player> <setVariable> ["myArray", ["a", "b", "c"]];
<private> _myArray [=](a___b) <player> <getVariable> "myArray";
_myArray <set> [1, "z"];
<player> <getVariable> "myArray"; // is ["a", "z", "c"]

### Array Creation

// Example of an empty array
<private> _myArray [=](a___b) [];
<count> _myArray; // returns 0
// Example of a filled array
<private> _myFilledArray [=](a___b) ["abc", "def"];
<count> _myFilledArray; // returns 2

An array can hold another array within it, that can hold another array itself, etc:

<private> _myArray [=](a___b) [["my", "subArray", 1], ["mySubArray2"], [["my", "sub", "sub", "array"]]];
<count> _myArray; // returns 3
<count> (_myArray <select> 0); // returns 3
<count> (_myArray <select> 1); // returns 1
<count> (_myArray <select> 2); // returns 1
<count> ((_myArray <select> 2) <select> 0); // returns 4

### Getting an element

An array uses a zero-based index for its elements:

<private> _myArray [=](a___b) ["first item", "second item", "third item"];
_myArray <select> 0; // returns "first item"
_myArray [#](a_hash_b) 2; // returns "third item" - Arma 3 only

### Setting an Element

<private> _myArray [=](a___b) ["first item", "second item", "third item"];
_myArray <select> 1; // returns "second item"
_myArray <set> [1, "hello there"]; // _myArray is ["first item", "hello there", "third item"]

⚠

If the index given to the [set](set "set") command is out of bounds, the array will [resize](resize "resize") to incorporate the index *as its last value*.
All the "empty spaces" between the last valid element and the new [set](set "set") element will be filled with [nil](nil "nil")

### Counting elements

<private> _myArray [=](a___b) ["first item", ["second item's subitem 1", "second item's subitem 2"], "third item"];
<count> _myArray; // returns 3 - arrays are not counted recursively

### Changing array size

The [resize](resize "resize") command is made to reduce or expand an array:

<private> _myArray [=](a___b) ["a", "b", "c", "d", "e"];
_myArray <resize> 3; // _myArray is ["a", "b", "c"]

<private> _myArray [=](a___b) ["a", "b", "c"];
_myArray <resize> 5; // _myArray is ["a", "b", "c", nil, nil]

⚠

You do **not** need to extend an array before adding any elements.

### Array Copy

<private> _myArray [=](a___b) ["a", "b", "c"];
<private> _myNewArray [=](a___b) _myArray;
_myArray <set> [1, "z"];
_myNewArray <select> 1; // will be "z"

<private> _myArray [=](a___b) [["a", "b", "c"], ["d", "e", "f"]];
<private> _subArray1 [=](a___b) _myArray <select> 0;
_subArray1 <set> [1, "z"];
// _subArray1 is now ["a", "z", "c"]
// _myArray is now [["a", "z", "c"], ["d", "e", "f"]]

In order to avoid this behaviour, **copy** the array with [+ (plus)](_ "+"):

// making copy
<private> _myArray [=](a___b) ["a", "b", "c"];
<private> _myNewArray [=](a___b) [+](_)_myArray;
_myArray <set> [1, "z"];
_myNewArray <select> 1; // still "b"

Sub-arrays are also deep-copied; _myNewArray will not point at the same sub-array instances.

### Adding (Appending) Elements

In Arma 3 use [append](append "append") and [pushBack](pushBack "pushBack") commands:

<private> _myArray [=](a___b) ["a", "b", "c"];
_myArray <pushBack> "d"; // _myArray is ["a", "b", "c", "d"] - pushback = add the element at the end
_myArray <append> ["e", "f"]; // _myArray is ["a", "b", "c", "d", "e", "f"] - append = pushback for each provided items

You could also use the [plus (+)](_ "+") operator to add arrays.
The difference is that addition returns a copy of array and thus [a little slower](Code_Optimisation#Adding_elements "Code Optimisation") than [append](append "append") and [pushBack](pushBack "pushBack"), which modify the target array.

<private> _myArray [=](a___b) ["a", "b", "c"];
_myArray [=](a___b) _myArray [+](_) ["d"]; // _myArray is ["a", "b", "c", "d"]
_myArray [=](a___b) _myArray [+](_) ["e", "f"]; // _myArray is ["a", "b", "c", "d", "e", "f"]

### Removing (Deleting) Elements

In Arma 3 the [deleteAt](deleteAt "deleteAt") and [deleteRange](deleteRange "deleteRange") commands are available:

<private> _myArray [=](a___b) ["a", "b", "c", "d", "e"];
_myArray <deleteAt> 0; // _myArray is ["b", "c", "d", "e"]

<private> _myArray [=](a___b) ["a", "b", "c", "d", "e"];
_myArray <deleteRange> [1, 2]; // _myArray is ["a", "d", "e"]

You can also use the [minus (-)](- "-") operator to subtract arrays.
The subtraction returns array copy, just like addition, and is [not as fast](Code_Optimisation#Removing_elements "Code Optimisation") as [deleteAt](deleteAt "deleteAt") and [deleteRange](deleteRange "deleteRange") which modify target arrays.

<private> _myArray [=](a___b) ["a", "b", "c", "d", "e"];
_myArray [=](a___b) _myArray <-> ["a"]; // _myArray is ["b", "c", "d", "e"]

In Arma 3 it became possible to also subtract nested arrays:

<private> _myArray [=](a___b) [["a", "b", "c"], ["d", "e", "f"], ["g", "h", "i"]];
_myArray [=](a___b) _myArray <-> [["d", "e", "f"]]; // _myArray is [["a", "b", "c"], ["g", "h", "i"]]

The subtraction will remove *all* elements of the second array from the first one:

_myArray [=](a___b) ["a", "b", "c", "a", "b", "c"] <-> ["a", "b"]; // _myArray is ["c", "c"]

The solution to this issue is the combined use of [set](set "set") and an item that you know is **not** present in the array:

<private> _myArray [=](a___b) ["a", "b", "c", "a", "b", "c"];
_myArray <set> [2, <objNull>]; // _myArray is ["a", "b", objNull, "a", "b", "c"]
_myArray [=](a___b) _myArray <-> [<objNull>]; // _myArray is ["a", "b", "a", "b", "c"]

Using this technique, it is possible to mimic [deleteRange](deleteRange "deleteRange") behaviour this way:

<private> _myArray [=](a___b) ["a", "b", "c", "d", "e"];
{ _myArray <set> [[_x](Magic_Variables#x), <objNull>] } <forEach> [1, 2]; // _myArray is ["a", objNull, objNull, "d", "e"]
_array [=](a___b) _array <-> [<objNull>]; // _myArray is ["a", "d", "e"]

### Going Through the Array

The simplest way to iterate through an array is the [forEach](forEach "forEach") command:

<private> _myArray [=](a___b) ["a", "b", "c", "d", "e"];
{ <systemChat> [_x](Magic_Variables#x) } <forEach> _myArray;

A combination of [for](for "for"), [count](count "count") and [select](select "select") can also be used:

<private> _myArray [=](a___b) ["a", "b", "c", "d", "e"];
<for> "_i" <from> 0 <to> (<count> _myArray) -1 <do> { // count returns 5, but it is a zero-based index
<systemChat> (_myArray <select> _i);
};

## Advanced Usage

### apply

Similar to the ["map" function in Javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map),
[apply](apply "apply") allows to apply code to every elements in an array and return a copy:

<private> _myArray [=](a___b) [1, 2, 3, 4, 5];
_myArray [=](a___b) _myArray <apply> { [_x](Magic_Variables#x) [*](a___b) 2 }; // _myArray is [2, 4, 6, 8, 10]
// same as (but faster than)
_myArray [=](a___b) [+](_) _myArray;
<for> "_i" <from> 0 <to> <count> _myArray -1 <do>
{
<private> _element [=](a___b) _myArray <select> _i;
_myArray <set> [_i, _element [*](a___b) 2];
};

### select

A simple way to filter an array (and obtain a new one) is using [select](select "select")'s alternative syntax:

<private> _myArray [=](a___b) [1, 2, 3, 4, 5];
<private> _filteredArray [=](a___b) _myArray <select> { [_x](Magic_Variables#x) [>](a_greater_b) 3 }; // _filteredArray is [4, 5]
// same as
<private> _filteredArray [=](a___b) [];
{ <if> ([_x](Magic_Variables#x) [>](a_greater_b) 3) <then> { _filteredArray <pushBack> [_x](Magic_Variables#x) } } <forEach> _myArray;

### findIf

The [findIf](findIf "findIf") command was introduced in Arma 3 and allows you to go through the whole list and stop **as soon as the condition is met**, returning the condition-meeting element's array index:

<private> _myArray [=](a___b) [1, 2, 3, 4, 5];
_myArray <findIf> { [_x](Magic_Variables#x) [==](a____b) 3 } [>](a_greater_b) -1; // returns true, meaning there is an element that equals 3
_myArray <findIf> { [_x](Magic_Variables#x) [==](a____b) 6 } [>](a_greater_b) -1; // returns false, meaning there is no element that is equal to 6

You could use [count](count "count") to achieve the same result, however [count](count "count") won't stop until it iterated through the whole array, so it might take [longer](Code_Optimisation#findIf "Code Optimisation").

<private> _myArray [=](a___b) [1, 2, 3, 4, 5];
{ [_x](Magic_Variables#x) [==](a____b) 3 } <count> _myArray [>](a_greater_b) 0; // returns true, meaning there is an element that equals 3
{ [_x](Magic_Variables#x) [==](a____b) 6 } <count> _myArray [>](a_greater_b) 0; // returns false, meaning there is no element that is equal to 6

### arrayIntersect

The [arrayIntersect](arrayIntersect "arrayIntersect") command returns a new array filled with the items found in both provided lists:

<private> _array1 [=](a___b) [1, 2, 3, 4];
<private> _array2 [=](a___b) [3, 4, 5, 6];
<private> _result [=](a___b) _array1 <arrayIntersect> _array2; // _result is [3, 4]

**You can remove duplicates (get unique items) with this command:**

<private> _myArray [=](a___b) [1, 2, 2, 3, 4];
<private> _result [=](a___b) _myArray <arrayIntersect> _myArray; // _result is [1, 2, 3, 4]

Be wary that [nil](nil "nil") elements get removed by this method:

<private> _myArray [=](a___b) [1, 2, <nil>, 3, 4];
<private> _result [=](a___b) _myArray <arrayIntersect> _myArray; // _result is [1, 2, 3, 4]

### Selective Removal

Selectively filter out single elements from _arrayA based on _arrayB.  
This is useful in the case where *some* duplicates must be removed.

<private> _arrayA [=](a___b) [1, 2, 3, 2, 4, 5, 4];
<private> _arrayB [=](a___b) [2, 2, 4];
{
<private> _index [=](a___b) _arrayA <find> [_x](Magic_Variables#x);
<if> (_index [!=](a____b) -1) <then>
{
_arrayA <deleteAt> _index;
};
} <forEach> _arrayB;
_arrayA; // is now [1, 3, 5, 4]

### Sorting

#### sort

The [sort](sort "sort") command allows for sorting an array of [String](String "String"), [Number](Number "Number") or sub-Arrays of string/number. It modifies the original array and **does not return anything**:

<private> _myArray [=](a___b) ["zzz", "aaa", "ccc"];
_myArray <sort> <true>; // _myArray is ["aaa", "ccc", "zzz"]

<private> _myArray [=](a___b) [666, 57, 1024, 42];
_myArray <sort> <false>; // _myArray is [1024, 666, 57, 42]

<private> _myArray [=](a___b) [["zzz", 0], ["aaa", 42], ["ccc", 33]];
_myArray <sort> <true>; // _myArray is [["aaa", 42], ["ccc", 33], ["zzz", 0]]

#### reverse

The [reverse](reverse "reverse") command simply reverses the array order:

<private> _myArray [=](a___b) [99, 33, 17, 24, "a", [3,2,1], 7777];
<reverse> _myArray; // _myArray is [7777, [3,2,1], "a", 24, 17, 33, 99]

#### BIS_fnc_sortBy

The function [BIS_fnc_sortBy](BIS_fnc_sortBy "BIS fnc sortBy") has been created for more complex sorting. Its algorithm input must return a number:

<private> _closestHelicopters [=](a___b) [[_heli1, _heli2, _heli3], [], { <player> <distance> [_x](Magic_Variables#x) }, "ASCEND"] <call> <BIS_fnc_sortBy>;

## Common Errors

### Index Rounding

In [Real Virtuality](Real_Virtuality "Real Virtuality") scripts, indices are rounded to the nearest whole number.
A boundary case (X.5, where X is any whole number) rounds to the nearest **even** whole number.

Boundary cases

* -0.5 <= index <= 0.5 rounds to 0
* 0.5 <  index <  1.5 rounds to 1
* 1.5 <= index <= 2.5 rounds to 2
* 2.5 <  index <  3.5 rounds to 3

In short

* -0.5 rounds **up** to 0
* 0.5 rounds **down** to 0
* 1.5 rounds **up** to 2
* 2.5 rounds **down** to 2
* 3.5 rounds **up** to 4

etc.

ⓘ

This behaviour is different from [random](random "random")'s behaviour.

### Index out of Range

The following code lists Arma 3 behaviour on wrong indices:

<private> _myArray [=](a___b) ["element0"];
_myArray <select> -1; // throws a Error Zero Divisor error message
_myArray <select> 0; // returns "element0"
_myArray <select> 1; // returns nil
_myArray <select> 2; // throws a Error Zero Divisor error message

#### param

Use the [param](param "param") command in order to avoid out of range error:

<private> _myArray [=](a___b) [0, 1, 2];
_myArray <select> 5; // error: out of range
_myArray <param> [5]; // returns nil
_myArray <param> [5, "abc"]; // returns default value "abc" on invalid index

ⓘ

See also [params](params "params") to define multiple items at once.

#### set

If the index given to the [set](set "set") command is out of bounds:

* if the index rounded to a negative number, then an [Error Zero Divisor](Error_Zero_Divisor "Error Zero Divisor") message will be displayed in game.
* if the index rounded to a positive number, then the array will [resize](resize "resize") to incorporate the index *as its last value*. Each element between the last valid element, and the new [set](set "set") element, will be the [null type](Nothing "Nothing")

### Zero Divisor

See above - a used array index may be negative.

### Unexpected ","

This error originates from a bad syntax:

<private> _myErroneousArray [=](a___b) ["Weapon1", "Weapon2", "Weapon3",]; // The last element in an array must not end by ","
// this mostly happens in vertical arrays
<private> _myErroneousArray [=](a___b) [
"element1",
"element2",
"element3", // this one comma is wrong
];

### Reserved variable in expression

This issue arises when trying to modify a read-only array (such as [select](select "select") arrays that are returned from an addon, or eventually a trigger's [thisList](Magic_Variables#thisList "Magic Variables")).

To combat this, *copy* said array with the [plus (+)](_ "+") command before modifying:

<private> _readOnlyArray [=](a___b) [thisList](Magic_Variables#thisList); // assuming the code is called from within a trigger
_readOnlyArray <set> [1, "test"]; // Error: Reserved variable in expression - thisList return value is read-only
// No Error
<private> _normalArray [=](a___b) [+](_)_readOnlyArray; // shallow-copy the array instead of using a reference
_normalArray <set> [1, "test"]; // perfectly fine

## See Also

* [Arrays](offline_stub "Category:Arrays")

Retrieved from "<https://community.bistudio.com/wiki?title=Array&oldid=364707>"

[Category](offline_stub "Special:Categories"):

* [Data Types](offline_stub "Category:Data Types")