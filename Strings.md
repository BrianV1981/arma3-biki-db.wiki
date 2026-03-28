From Bohemia Interactive Community

(Redirected from [Strings](index "Strings"))  

Category: [Data Types](offline_stub "Category:Data Types")

A **string** is a [variable type](offline_stub "Category:Data Types") that contains text. Possible length and characters depend on the game and its version.

ⓘ

The encoding should be mostly transparent. The input files can be encoded both in UTF-16 or UTF-8, the [toString](toString "toString") and [toArray](toArray "toArray") functions always convert from/to UTF-16 representation.

## Properties

|  | OFP | ArmA | Arma 2 | Arma 2:OA | TKOH | Arma 3 (before v1.56) | Arma 3 (since v1.56) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Max length | 2056 | No set limit | | | | | 9,999,999 to 10,000,000 (same as [Array](Array "Array") length) |
| Encoding | [ASCII](https://en.wikipedia.org/wiki/ASCII) | [Unicode](https://en.wikipedia.org/wiki/Unicode) | | | | | |
| [Code page](https://en.wikipedia.org/wiki/Code_page) | product language defined | [UTF-8](https://en.wikipedia.org/wiki/UTF-8) | | | | | |
| "text" | Checked | | | | | | |
| 'text' | Unchecked | Checked | | | | | |
| {text} | Checked | Unchecked | | | | | |

## Commands and Functions

* [String Scripting Commands](offline_stub "Category:Command Group: Strings")
* [String Functions](offline_stub "Category:Function Group: Strings")

## Single quote limitation

Strings can be written with both double quotes ("text") and single quotes ('text'). While they are identical, there are slightly differences in how they are treated:

* Single quote strings are [parsed by the preprocessor](PreProcessor_Commands#Strings "PreProcessor Commands") and may cause undesired results.
* Single quote strings do not seem to support tabs:

_string [=](a___b) "
";
<copyToClipboard> _string;
<diag_log> <format> ["%1 %2 %3 x%4x", <toArray> _string, <toArray> <copyFromClipboard>, <toArray> (_string <select> [0]), _string];
/*
return is good: "[9,10,9] [9,10,9] [9,10,9] x
x"
*/

_string [=](a___b) '
';
<copyToClipboard> _string;
<diag_log> <format> ["%1 %2 %3 x%4x", <toArray> _string, <toArray> <copyFromClipboard>, <toArray> (_string <select> [0]), _string];
/*
return: "[9,10] [9,10] [9,10] x
x" - second tab vanished
*/

Example courtesy of [Rydygier](http://forums.bistudio.com/member.php?81568-Rydygier)

## Examples

### Quotes in Quotes

<private> _string [=](a___b) "my string ""with"" quotes";
<private> _string [=](a___b) 'my string "with" quotes';
<private> _string [=](a___b) 'my string with quotes';

### String Formats

// Operation Flashpoint
_string [=](a___b) "Hello there" // works
_string [=](a___b) 'Hello there' // does NOT work
_string [=](a___b) {Hello there} // works

// since Armed Assault
_string [=](a___b) "Hello there" // works
_string [=](a___b) 'Hello there' // works
_string [=](a___b) {Hello there} // does NOT work

### Operators

<private> _finalString [=](a___b) "Hello" [+](_) " " [+](_) "there"; // outputs "Hello there" - the + sign concatenates strings

The only basic operator to be used on strings is "plus". You can use "plus" to concatenate two strings.

### Conversion

<private> _value [=](a___b) 42; // this is a Number
<hint> _value; // error - hint takes a String, not a Number
<hint> <format> ["%1", _value]; // ok
<hint> <str> _value; // ok - since Armed Assault

Retrieved from "<https://community.bistudio.com/wiki?title=String&oldid=373361>"

[Category](offline_stub "Special:Categories"):

* [Data Types](offline_stub "Category:Data Types")