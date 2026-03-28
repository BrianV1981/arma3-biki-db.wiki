From Bohemia Interactive Community

(Redirected from [Block](index "Block"))  

Category: [Data Types](offline_stub "Category:Data Types")

**Code** represents data consisting of commands and their parameters.
It is defined in script by being wrapped in {/} brackets, and is precompiled by the game engine.

The contents of [SQF](SQF_Syntax "SQF Syntax") and [SQS](SQS_Syntax "SQS Syntax") files are Code.

Examples:

<while> { <alive> <player> } <do> { <sleep> 1; <hintSilent> <format> ["Health: %1/100", <round> ((1 <-> <damage> <player>) [*](a___b) 100)]; };
unit <addEventHandler> ["Killed", { <systemChat> <format> ["%1 is dead", <name> ([_this](Magic_Variables#this) <select> 0)]; }];
<onMapSingleClick> { <systemChat> <format> ["You clicked at %1", _pos]; };

ⓘ

See [Code vs. Strings](Code_vs._Strings "Code vs. Strings") for more information on code/string data typing.

Retrieved from "<https://community.bistudio.com/wiki?title=Code&oldid=378166>"

[Category](offline_stub "Special:Categories"):

* [Data Types](offline_stub "Category:Data Types")