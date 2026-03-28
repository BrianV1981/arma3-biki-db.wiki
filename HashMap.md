From Bohemia Interactive Community

Categories: [Data Types](offline_stub "Category:Data Types")[Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

A **HashMap** is a specialized data structure that contains key-value pairs.  
HashMaps provide (near) constant-time lookup for keys, making them highly efficient at finding the value associated with a specific key - even if there is a very large amount of keys.  
See [Wikipedia](https://en.wikipedia.org/wiki/Hash_table) to learn more about the underlying technology.

While HashMaps and [Arrays](Array "Array") share many traits (and [SQF](SQF_Syntax "SQF Syntax") command names), there are important differences and HashMaps must not be considered as some sort of new or improved replacement for the Array.

## HashMap Basics

This section introduces the HashMap and its features and is intended to help create a basic understanding of what HashMaps are and what they can be used for.

### Comparison with Arrays

The HashMap and the [Array](Array "Array") are both data structures that are used to store multiple elements. Arrays are simple and only store single elements, one after the other, while HashMaps store key-value pairs, where each key uniquely identifies a single value.

Unlike Arrays, HashMaps have no order, i.e. there is no such thing as a first, second, third or last element in a HashMap. As such, the [#](a_hash_b "a hash b") and [select](select "select") commands can not be used with HashMaps. This also means that the order in which the [forEach](forEach "forEach")-loop processes a HashMap's key-value pairs is not deterministic.

Iterating over all elements in a HashMap is less efficient than doing the same in an Array.

### Constant-time Key Lookup

HashMaps are specifically designed for (near) constant-time lookup of keys.

Consider the following example to understand what that means: Let's say we have an Array that looks like this:

<private> _playerDataArray [=](a___b) [["Player_A_UID", "Data A-1", "Data A-2" /*, ... */], ["Player_B_UID", "Data B-1", "Data B-2" /*, ... */], ["Player_C_UID", "Data C-1", "Data C-2" /*, ... */] /*, ... */];

We want to find a specific [UID](getPlayerUID "getPlayerUID") so that we can retrieve the corresponding data. We can easily achieve that using the [findIf](findIf "findIf") command:

_index [=](a___b) _playerDataArray <findIf> {[_x](Magic_Variables#x) [#](a_hash_b) 0 <isEqualTo> "Wanted_UID"};
_data [=](a___b) _playerDataArray [#](a_hash_b) _index;

But what [findIf](findIf "findIf") actually does for us is something like this:

{
<if> ([_x](Magic_Variables#x) [#](a_hash_b) 0 <isEqualTo> "Wanted_UID") <then>
{
<breakWith> [_forEachIndex](Magic_Variables#forEachIndex);
};
} <forEach> _playerDataArray;

Now consider how many [isEqualTo](isEqualTo "isEqualTo") comparisons this [forEach](forEach "forEach")-loop has to perform: If the element identified by "Wanted_UID" is stored at or near the end of _playerDataArray, then our code has to go through (almost) the entire Array to find it - and the same is the case if the element we are looking for does not exist in our Array.

Every single one of these comparisons takes some time - not much, but it will add up eventually. This is no problem as long as our Array is relatively small, but it becomes a serious issue when the Array starts growing: If there are 10,000 elements in the Array that means up to 10,000 comparisons might be necessary just to find a single element, if there are 100,000 elements that means up to 100,000 comparisons and so on - the amount of steps and time needed to find an element grows linearly with the Array size.

And this is where HashMaps come in. Simply put: When a key-value pair is inserted into a HashMap, a hash function is applied to the key to determine the position at which the key-value pair is going to be stored. Then, when we want to retrieve the value associated with a specific key, the same hash function (Arma 3 uses [FNV-1a 64-bit](https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function)) is applied to that key and the resulting position tells the HashMap exactly where to find the key-value pair that we are looking for.

<private> _data [=](a___b) _playerDataHashMap <get> "Wanted_UID";

Since the process to find a given key-value pair is always the same (apply hash function, look at the resulting position, return the value that is stored there), it also always takes (more or less) the same amount of time - regardless of the size of the HashMap.

That is what constant-time lookup for keys means. And it comes with very useful benefits: The procedures to search for, retrieve, modify or remove a specific element can all be completed in constant time; whether the HashMap contains 10, 10,000 or 1,000,000 elements does not matter.

## Working with HashMaps

### Supported Key Types

Because of the requirement for the keys to be hashable (and constant), not all  [Data Types](offline_stub "Category:Data Types") can be used as keys.

Supported types are limited to:

* [Array](Array "Array")
* [Boolean](Boolean "Boolean")
* [Code](Code "Code")
* [Config](Config "Config")
* [Namespace](Namespace "Namespace")
* [NaN](NaN "NaN")
* [Number](Number "Number")
* [Side](Side "Side")
* [String](String "String")

⚠

* For some unsupported key types, such as [Objects](Object "Object"), a workaround can be used. See [Unsupported Key Types](#Unsupported_Key_Types).
* [Array](Array "Array") keys can only contain supported types.
* [Array](Array "Array") keys are deep-copied on insertion and cannot be modified when retrieved via [keys](keys "keys") or inside [forEach](forEach "forEach").
* The virtual type [HashMapKey](HashMapKey "HashMapKey") is a combination of all the supported types.

### Creating a HashMap

// example of an empty HashMap:
<private> _myMap [=](a___b) <createHashMap>;
<count> _myMap; // returns 0
// example of a prefilled HashMap:
<private> _myFilledMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2], ["c", 3]];
<count> _myFilledMap; // returns 3

### Setting an element

<private> _myMap [=](a___b) <createHashMap>;
_myMap <set> [1, "hello there"]; // _myMap is [1, "hello there"](offline_stub "1, \"hello there\" (page does not exist)")

Inserting an element with a key that already exists inside the HashMap will overwrite the existing key.

<private> _myMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2]];
<private> _overwritten [=](a___b) _myMap <set> ["a", 1337]; // _myMap is now [["a",1337], ["b",2]] and _overwritten is true

### Getting an element

Values are retrieved by their key:

<private> _myMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2]];
_myMap <get> "a"; // returns 1
_myMap <get> "z"; // returns Nothing
_myMap <getOrDefault> ["z", "NotFound"]; // returns "NotFound"
// alternatively
_myMap <getOrDefaultCall> ["z", { <systemChat> "key 'z' does not exist, creating it"; "26"; }, <true>];

### Removing an element

Elements can be removed (deleted) from the HashMap using [deleteAt](deleteAt "deleteAt") with the element's key:

<private> _myMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2]];
_myMap <deleteAt> "b"; // _myMap is "a",1

### Checking if an element exists

It is possible to check if a key is present in the HashMap using the [in](in "in") command:

<private> _myMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2]];
"a" <in> _myMap; // returns true
"z" <in> _myMap; // returns false

### Counting elements

The [count](count "count") command can be used to return the number of key-value pairs stored in the HashMap:

<private> _myMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2]];
<count> _myMap ; // returns 2

### Retrieving keys

Retrieving an [Array](Array "Array") of all keys in the HashMap using the [keys](keys "keys") command:

<private> _myMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2]];
<keys> _myMap; // returns ["a", "b"]

### HashMap variables

A HashMap variable is a reference to the HashMap (see [Wikipedia](https://en.wikipedia.org/wiki/Reference_(computer_science))); this means that if the HashMap is edited, all scripts and functions using this HashMap will see the changes.

<private> _myMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2], ["c",3]];
<private> _myNewMap [=](a___b) _myMap;
_myMap <set> ["z", 4];
_myNewMap <get> "z"; // returns 4

A HashMap set through [setVariable](setVariable "setVariable") does not need to be assigned again:

<player> <setVariable> ["myMap", <createHashMapFromArray> [["a",1], ["b",2], ["c",3]]];
<private> _myMap [=](a___b) <player> <getVariable> "myMap";
_myMap <set> ["z", 4];
<player> <getVariable> "myMap"; // returns [["a",1], ["b",2], ["c",3], ["z",4]]

### Copying a HashMap

<private> _myMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2]];
<private> _myNewMap [=](a___b) _myMap;
_myMap <set> ["a", 1337];
_myNewMap <get> "a"; // returns 1337

In order to avoid this behaviour, **copy** the HashMap with [+ (plus)](_ "+"):

<private> _myMap [=](a___b) <createHashMapFromArray> [["a",1], ["b",2]];
<private> _myNewMap [=](a___b) [+](_)_myMap;
_myMap <set> ["a", 1337];
_myNewMap <get> "a"; // still 1

[Arrays](Array "Array") stored as key or value in the HashMap will also be deep-copied.

## Advanced Usage

### Iterating through a HashMap

In general, HashMaps have to be considered unordered. While iterating through them is possible with [forEach](forEach "forEach"), it is less efficient than looping through [Arrays](Array "Array").

<private> _myMap [=](a___b) <createHashMapFromArray> [["a", 1], ["b", 2]];
{ <systemChat> <str> [[_x](Magic_Variables#x), [_y](Magic_Variables#y)] } <forEach> _myMap;

When iterating through a HashMap with [forEach](forEach "forEach"), [_x](Magic_Variables#x "Magic Variables") contains the key of the current element and [_y](y "y") contains the corresponding value.

### Merging two HashMaps

Two HashMaps can be merged together using [merge](merge "merge").

_hashMap1 <merge> _hashMap2;

### Unsupported Key Types

For some unsupported data types, such as [Objects](Object "Object"), the following workaround can be used, as long as they're supported by the [hashValue](hashValue "hashValue") command:

TAG_fnc_set [=](a___b) {
<params> ["_hashmap", "_key", "_value"];
<isNil> {
<private> _hash [=](a___b) <hashValue> _key;
<private> _keyVals [=](a___b) _hashmap <getOrDefault> [_hash, [[],[]], <true>]; // uses an array to resolve any potential hash collision
<private> _keyIndex [=](a___b) _keyVals[#](a_hash_b)0 <find> _key;
<if> (_keyIndex [<](a_less_b) 0) <then> {
_keyVals[#](a_hash_b)0 <pushBack> _key;
_keyVals[#](a_hash_b)1 <pushBack> _value;
} <else> {
_keyVals[#](a_hash_b)1 <set> [_keyIndex, _value];
};
};
};
TAG_fnc_get [=](a___b) {
<params> ["_hashmap", "_key", "_defaultValue"];
<private> "_return";
<isNil> { // force unscheduled check
<private> _hash [=](a___b) <hashValue> _key;
<private> _keyVals [=](a___b) _hashmap <getOrDefault> [_hash, [[],[]]];
_return [=](a___b) _keyVals[#](a_hash_b)1 <param> [_keyVals[#](a_hash_b)0 <find> _key, _defaultValue];
};
_return;
};
TAG_fnc_remove [=](a___b) {
<params> ["_hashmap", "_key"];
<isNil> { // force unscheduled check
<private> _hash [=](a___b) <hashValue> _key;
<private> _keyVals [=](a___b) _hashmap <getOrDefault> [_hash, [[],[]]];
<private> _keyIndex [=](a___b) _keyVals[#](a_hash_b)0 <find> _key;
<if> (_keyIndex [>=](a_greater__b) 0) <then> {
_keyVals[#](a_hash_b)0 <deleteAt> _keyIndex;
_keyVals[#](a_hash_b)1 <deleteAt> _keyIndex;
};
};
};
// Example: Add the player object to hashmap (assuming player is not null)
<private> _tempHashmap [=](a___b) <createHashMap>;
[_tempHashmap, <player>, 1] <call> TAG_fnc_set; // add the player object as key, and 1 as its value
<private> _value1 [=](a___b) [_tempHashmap, <player>, 2] <call> TAG_fnc_get; // will return 1
<private> _value2 [=](a___b) [_tempHashmap, <objNull>, 2] <call> TAG_fnc_get; // will return 2, the default value

The above example can be extended to add support for iterations, etc. as well.

### Automagic assignation

Keys can be prefixed by an underscore so that the HashMap can be converted to private variables on-the-fly using [params](params "params"). This can be useful if a HashMap is kept alive for a long time and its values need to be accessed often, or to further simplify passing data between computers. Here's an example with a simple vehicle respawn system:

<private> _vehicleHashMaps [=](a___b) <nearestObjects> [<player>, ["LandVehicle"], 50] <apply>
{
<createHashMapFromArray>
[
["_vehicle", [_x](Magic_Variables#x)],
["_class", <typeOf> [_x](Magic_Variables#x)],
["_startPos", <getPosATL> [_x](Magic_Variables#x)],
["_respawnTimeout", 10[*](a___b)60],
["_lastSeenAlive", <diag_tickTime>]
]
};
_vehicleHashMaps <spawn>
{
<while> {<true>} <do>
{
{
_settings [=](a___b) [_x](Magic_Variables#x);
(<values> _settings) <params> (<keys> _settings); // automagic assignation of each value to a private variable of its key name
<if> (<alive> _vehicle) <then>
{
_settings <set> ["_lastSeenAlive", <diag_tickTime>];
}
<else>
{
<if> (<diag_tickTime> <-> _lastSeenAlive [>=](a_greater__b) _respawnTimeout) <then>
{
<deleteVehicle> _vehicle;
_vehicle [=](a___b) <createVehicle> [_class, _startPos, [], 0, "NONE"];
_settings <set> ["_vehicle", _vehicle];
_settings <set> ["_lastSeenAlive", <diag_tickTime>];
};
};
<sleep> 1;
} <forEach> [_this](Magic_Variables#this);
<sleep> 60;
};
};

## Common Errors

### Scalar Key Precision

[Numbers](Number "Number") in Arma 3 are floating point numbers, and because there are gaps between floating point numbers, rounding is necessary - see also [Wikipedia](https://en.wikipedia.org/wiki/Single-precision_floating-point_format). For example, 87654316, 87654317, 87654318, 87654319, 87654320, 87654321, 87654322, 87654323 and 87654324 will all be rounded to and treated as the same value by the game engine (because the actual value of each of these numbers can not be represented as an Arma 3 floating point number). Similar problems occur with fractional numbers:

// this will return false:
(0.3 [+](_) 0.4 [==](a____b) 0.7)

This means that using very large numbers or fractional numbers as HashMap keys has to be done cautiously to avoid accidentally overwriting existing keys.

## See Also

* [All HashMap commands](offline_stub "Category:Command Group: HashMap")

Retrieved from "<https://community.bistudio.com/wiki?title=HashMap&oldid=339000>"

[Categories](offline_stub "Special:Categories"):

* [Data Types](offline_stub "Category:Data Types")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")