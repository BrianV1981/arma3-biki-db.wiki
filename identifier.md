From Bohemia Interactive Community

(Redirected from [identifier](index "identifier"))  

Category: [Syntax](offline_stub "Category:Syntax")

An Identifier is the name given to a [variable](Variables "Variables") that the scripter can choose: It is the name that *identifies* the variable.

## Rules

Regex: [a-zA-Z_][a-zA-Z0-9_]*

| Valid | Invalid |
| --- | --- |
| * variable1 * _my_local_variable * _1variable * _player | * 1variable * _my#localVar * _guy1&2var * player ([player](player "player")) |

Binding rules for identifiers:

* Identifiers may consist of any ASCII text characters (a-z, A-Z), numbers (0-9) and underscores (_).
* Identifiers **must not** start with a number (e.g "9myVariable" is invalid).
* Identifiers of [local variables](Variables "Variables") **must** start with an underscore.
* Identifiers are **case-insensitive**.
* Identifiers **cannot be the same as reserved words** (e.g [commands](offline_stub "Category:Scripting Commands") and [functions](offline_stub "Category:Functions")).

## Recommendations

It is recommended to write **local variable identifiers** in [camel case](https://en.wikipedia.org/wiki/Camel_case) syntax. This makes identifiers more readable:

<private> _myVariableName [=](a___b) 5;

⚠

[Snake case](https://en.wikipedia.org/wiki/Snake_case) is sometimes encountered but is not recommended and should be avoided:

_my_variable_name [=](a___b) 5;

It is also recommended to prefix **global variable identifiers** with **your** [tag](Scripting_Tags "Scripting Tags") in order to avoid any potential conflict between addons, scripts and missions:

```
// Tag_identifier
UNIQUETAG_player = player;
```

## See also

* [Variables](Variables "Variables")

Retrieved from "<https://community.bistudio.com/wiki?title=Identifier&oldid=377927>"

[Category](offline_stub "Special:Categories"):

* [Syntax](offline_stub "Category:Syntax")