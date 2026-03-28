From Bohemia Interactive Community

Category: [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")

ⓘ

This page is about Code Optimisation. For *conception* optimisation, see [Mission Optimisation](Mission_Optimisation "Mission Optimisation").

This article will try to be a general guide about improving your code **and** its performance.

* The first part ([Rules](#Rules)) focuses on having a clean, readable and maintainable code.
* The second part ([Code optimisation](#Code_optimisation)) is about **improving performance**, sometimes trading it against code readability.
* The third part ([Equivalent commands performance](#Equivalent_commands_performance)) mentions commands that in appearance have identical effects but may differ in terms of performance according to the use you may have of them.
* The fourth part ([Conversion from earlier versions](#Conversion_from_earlier_versions)) is a hopefully helpful, short guide about useful new commands or syntaxes to replace the old ways.

## Rules

In the domain of development, any rule is a rule of thumb. If a rule states for example that it is *better* that a line of code doesn't go over 80 characters, it doesn't mean that any line ***must not*** go over 80 characters; sometimes, the situation needs it. If you have a good structure, **do not** change your code to enforce a single arbitrary rule. If you break many of them, you may have to change something. Again, this is according to your judgement.

With that being said, here are the three basic rules to get yourself in the clear:

1. [Make it work](#Make_It_Work)
2. [Make it readable](#Make_It_Readable)
3. [Optimise then](#Optimise_Then)

### Make It Work

«

« Premature optimization is the root of all evil. » – [Donald Knuth](https://en.wikipedia.org/wiki/Donald_Knuth)

Your first goal when coding is to make your code do what you want it does. A good way to reach this objective is to read and getting inspired by other people's code. If you understand it by reading it once, it is probably a good source of inspiration.

* When starting from scratch if you know what you want but miss the specific steps to get to your point, it is a good practice to write down in your native language what you want to do. E.g *Get [all the units](allUnits "allUnits") [near](distance "distance") [the city](locationPosition "locationPosition"), and [for each](forEach "forEach") [west](side "side") soldier in them, [add 30% damage](setDamage "setDamage")*.
* Use [-showScriptErrors](Arma_3_Startup_Parameters#Developer_Options "Arma 3 Startup Parameters") startup parameter and **make sure your code doesn't throw errors.** Not only will your code run slower but it may also *not work at all*. Be sure to read the error, isolate the issue and sort it out [thanks to this Wiki](offline_stub "Category:Scripting Commands").
* Read your [Arma RPT](Crash_Files "Crash Files") (report) to read more details about the error that happened in your code.

### Make It Readable

Whether you are cleaning your code or a different person's, you must understand the code without twisting your brain:

* While [SQF](SQF_Syntax "SQF Syntax") *is* (non-noticeably) impacted by variable name length, this should not take precedence on the fact that code must be readable by a human being. Variables like **_u** instead of **_uniform** should not be present.
* *One-lining* (putting everything in one statement) memory improvement is most of the time not worth the headache it gives when trying to read it. Don't overuse it.
* Indentation is important for the human mind, and space is too. Space is free, use it.
* Same goes for line return; it helps to see a code block wrapping multiple common instructions instead of having to guess where it starts and stops.
* Do you see the same code multiple times, only with different parameters? Now is the time to write a function!
* If you have a lot of [if](if "if")..[else](else "else"), you may want to look at a [switch](switch "switch") condition, or again break your code in smaller functions.
* Is your function code far too long? Break it in understandable-sized bites for your own sanity.
* Finally, camel-casing (namingLikeThis) your variables will naturally make the code more readable, especially for long names.

ⓘ

See **[Code Best Practices](Code_Best_Practices "Code Best Practices")** for more information.

See the following code:

```
_w=[]; {_w pushbackunique primaryweapon _x} foreach((allunits+alldeadmen) select{_x call BIS_fnc_objectside==east});
```

The same example is far more readable with proper spacing, good variable names and intermediate results:

```
_weaponNames = [];
_allUnitsAliveAndDead = allUnits + allDeadMen;
_allEastAliveAndDead = _allUnitsAliveAndDead select { _x call BIS_fnc_objectSide == east };
{ _weaponNames pushBackUnique primaryWeapon _x } forEach _allEastAliveAndDead;
```

#### Constants

Using a hard-coded constant more than once? Use preprocessor directives rather than storing it in memory or cluttering your code with numbers. Such as:

a [=](a___b) [_x](Magic_Variables#x) [+](_) 1.053;
b [=](a___b) [_y](Magic_Variables#y) [+](_) 1.053;

And

_buffer [=](a___b) 1.053;
a [=](a___b) [_x](Magic_Variables#x) [+](_) _buffer;
b [=](a___b) [_y](Magic_Variables#y) [+](_) _buffer;

Becomes

#define BUFFER 1.053 // note: no semicolon
_a [=](a___b) [_x](Magic_Variables#x) [+](_) BUFFER;
_b [=](a___b) [_y](Magic_Variables#y) [+](_) BUFFER;

ⓘ

Using the #define macro only works within the current [SQF](SQF_Syntax "SQF Syntax") *file*. Such definition will not propagate anywhere else.

**Global** "constants" can be defined via a [Description.ext](Description.ext "Description.ext") declaration, though, and accessed using [getMissionConfigValue](getMissionConfigValue "getMissionConfigValue") command:

Declaration in [Description.ext](Description.ext "Description.ext"):

```
var1 = 123;
var2 = "123";
var3[] = { 1, 2, 3 };
rand = __EVAL(random 999);
```

Usage in code:

<hint> <str> <getMissionConfigValue> "var1"; // 123 // 0.0007 ms
<hint> <str> <getMissionConfigValue> "var2"; // "123" // 0.0008 ms
<hint> <str> <getMissionConfigValue> "var3"; // [1,2,3] // 0.0017 ms
<hint> <str> <getMissionConfigValue> "rand"; // constant random, for example 935.038 // 0.0007 ms

The [getMissionConfigValue](getMissionConfigValue "getMissionConfigValue") command searching [Description.ext](Description.ext "Description.ext") from top to bottom,
it is better for a matter of performance to put all your definitions at the top of the file.

### Optimise Then

Once you know what is what, you can understand your code better.

* Use [private variables](Variables#Scopes "Variables") instead of global variables (preceded by an underscore) as much as possible.
* You were iterating multiple times on the same array?
  + You should be able to spot your issue now.
* Are you using [execVM](execVM "execVM") on the same file, many times?
  + Store your function in memory to avoid file reading every call ( e.g _myFunction [=](a___b) <compile> <preprocessFileLineNumbers> "myFile.sqf";).
* Is your variable name far too long?
  + Find a smaller name, according to the variable scope;e.g:

    { _opforUnitUniform [=](a___b) <uniform> [_x](Magic_Variables#x); <systemChat> _opforUnitUniform; } <forEach> _allOpforUnits;

    becomes

    { _uniform [=](a___b) <uniform> [_x](Magic_Variables#x); <systemChat> _uniform; } <forEach> _allOpforUnits;

## Code Optimisation

⚠

**Please note:** Tests and benchmarks were done with the latest Arma 3 version at the time [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.82") [1.82](offline_stub "Category:Introduced with Arma 3 version 1.82") with **Tank DLC**. Game engine performance may have changed since.  
Benchmark result in milliseconds (ms) is an average for **10000** iterations.

ⓘ

means you **must** change your ways today, *or with us you will ride…*  
means you may want to look at it if you are targeting pure performance  
means the gain is little to insignificant. Going through your code for this replacement is not worth it. You *may* only consider it for future code.

### Scheduled and Unscheduled Environment

There are two code environment types, [scheduled](Scheduler#Scheduled_Environment "Scheduler") and [unscheduled](Scheduler#Unscheduled_Environment "Scheduler").

* A **scheduled** script has an execution time limit of **3 ms** before being suspended to the benefit of another script until its turn comes back. It is a bit slower than unscheduled, but [suspending](canSuspend "canSuspend") ([sleep](sleep "sleep"), [waitUntil](waitUntil "waitUntil")) is allowed.
* An **unscheduled** script is not watched and will run without limitations. It is recommended for time-critical scripts, but [suspending](canSuspend "canSuspend") ([sleep](sleep "sleep"), [waitUntil](waitUntil "waitUntil")) is **not** allowed!

ⓘ

See [Scheduler](Scheduler "Scheduler") for more information.

### Variable Assignment

<private> _myVar [=](a___b) [33, 66] <select> <false>; // 0.0013 ms
<private> _myVar [=](a___b) <if> (<false>) <then> { 33; } <else> { 66; }; // 0.0020 ms
<private> "_myVar"; <if> (<false>) <then> { _myVar [=](a___b) 33; } <else> { _myVar [=](a___b) 66; }; // 0.0025 ms

### Lazy Evaluation

In [SQF](SQF_Syntax "SQF Syntax") the following code will evaluate every single condition, even if one fails:

<if> (a [&&](a____b) b [&&](a____b) c) <then> {};

Even if a returns [false](false "false") (and thus the entire [Boolean](Boolean "Boolean") expression can no longer become [true](true "true")), b and c will still be executed and evaluated regardless.

To avoid this behaviour, one can either imbricate [if](if "if") statements or use **lazy evaluation**. The latter is done like so:

<if> (a [&&](a____b) { b [&&](a____b) { c } }) <then> {};

In the example above, condition evaluation stops once any condition evaluates to [false](false "false").

#### Influence on Semantics

Depending on the arrangement of the curly brackets, lazy evaluation can change the precedence (and therefore the semantics) of a condition. Consider this example:

| Expression | Condition Value | | | Evaluated Conditions | Result |
| --- | --- | --- | --- | --- | --- |
| a | b | c |
| a [&&](a____b) b [||](a_or_b) c | [false](false "false") | any [Boolean](Boolean "Boolean") | [true](true "true") | a, b, c | [true](true "true") |
| a [&&](a____b) {b} [||](a_or_b) {c} | a, c | [true](true "true") |
| a [&&](a____b) {b [||](a_or_b) {c}} | a | [false](false "false") |

#### Performance

Using lazy evaluation is not always the best way as it can both speed up and slow down the code, depending on the current condition being evaluated:

["true || { false || {false}}", <nil>, 100000] <call> <BIS_fnc_codePerformance>; // 0.00080 ms
["true || {false} || {false} ", <nil>, 100000] <call> <BIS_fnc_codePerformance>; // 0.00105 ms
["false || false || false ", <nil>, 100000] <call> <BIS_fnc_codePerformance>; // 0.00123 ms
["true || false || false ", <nil>, 100000] <call> <BIS_fnc_codePerformance>; // 0.00128 ms
["false || {false} || {false} ", <nil>, 100000] <call> <BIS_fnc_codePerformance>; // 0.00200 ms

### Concatenating Strings

myString [=](a___b) myString [+](_) otherString works fine for small strings, however the bigger the string gets the slower the operation becomes:

myString [=](a___b) ""; <for> "_i" <from> 1 <to> 10000 <do> { myString [=](a___b) myString [+](_) "123" }; // 290 ms

The solution is to use a string array that you will concatenate later:

strings [=](a___b) [];
<for> "_i" <from> 1 <to> 10000 <do> { strings <pushBack> "123" };
strings [=](a___b) strings <joinString> ""; // 30 ms

### Array Manipulation

#### Add Elements

New commands [append](append "append") and [pushBack](pushBack "pushBack") hold the best score.

_array [=](a___b) [0,1,2,3]; _array <append> [4,5,6]; // 0.0020 ms
_array [=](a___b) [0,1,2,3]; _array [=](a___b) _array [+](_) [4,5,6]; // 0.0023 ms
_array [=](a___b) [0,1,2,3]; { _array <set> [<count> _array, [_x](Magic_Variables#x)]; } <forEach> [4,5,6]; // 0.0080 ms

_array [=](a___b) [0,1,2,3]; _array <pushBack> 4; // 0.0016 ms
_array [=](a___b) [0,1,2,3]; _array [=](a___b) _array [+](_) [4]; // 0.0021 ms
_array [=](a___b) [0,1,2,3]; _array <set> [<count> _array, [_x](Magic_Variables#x)]; // 0.0022 ms

#### Iterate Elements

**If [_x](Magic_Variables#x "Magic Variables") is not required**, [for](for "for") is twice as fast as [forEach](forEach "forEach") - otherwise, use [forEach](forEach "forEach") (see results below).

<private> _array [=](a___b) <allUnits>; // 64 units 256 units
// if the amount of loops is known
<for> "_i" <from> 0 <to> 63 <do> {}; // 0.0120 ms 0.0460 ms
<for> "_i" <from> 0 <to> <count> _array -1 <do> {}; // 0.0170 ms 0.0480 ms
<for> "_i" <from> 0 <to> <count> _array -1 <do> { <private> [_x](Magic_Variables#x) [=](a___b) _array <select> _i }; // 0.0500 ms 0.1896 ms <
<for> "_i" <from> 0 <to> <count> _array -1 <do> { <private> [_x](Magic_Variables#x) [=](a___b) array <select> _i; [_x](Magic_Variables#x) <setDamage> 0 }; // 0.107 ms 0.39 ms
{} <forEach> _array; // 0.0250 ms 0.098 ms
{ [_x](Magic_Variables#x) <setDamage> 0 } <forEach> _array; // 0.0770 ms 0.312 ms
_array <apply> {}; // 0.0250 ms 0.098 ms
_array <apply> { [_x](Magic_Variables#x) <setDamage> 0 }; // 0.0770 ms 0.312 ms
<private> _i [=](a___b) 0;
<while> { _i [<](a_less_b) 64 } <do> { _i [=](a___b) _i [+](_) 1; }; // 0.048 ms 0.200 ms
// counts array every loop
<private> _i [=](a___b) 0;
<while> { _i [<](a_less_b) <count> _array } <do> { _i [=](a___b) _i [+](_) 1; }; // 0.062 ms 0.247 ms
<private> _i [=](a___b) 0;
<while> { _i [<](a_less_b) 64 } <do> { <private> [_x](Magic_Variables#x) [=](a___b) _array <select> _i; _i [=](a___b) _i [+](_) 1; }; // 0.086 ms 0.42 ms

#### Remove Elements

_array [=](a___b) [0,1,2,3]; _array <deleteAt> 0; // 0.0015 ms
_array [=](a___b) [0,1,2,3]; _array <set> [0, <objNull>]; _array [=](a___b) _array <-> [<objNull>]; // 0.0038 ms

_array [=](a___b) [0,1,2,3]; _array <deleteRange> [1, 2]; // 0.0018 ms
_array [=](a___b) [0,1,2,3]; { _array <set> [[_x](Magic_Variables#x), <objNull>] } <forEach> [1,2]; _array [=](a___b) _array <-> [<objNull>]; // 0.0078 ms

### Multiplayer Recommendations

* Do not saturate the network with information: [publicVariable](publicVariable "publicVariable") or public [setVariable](setVariable "setVariable") shouldn't be used at high frequency, else **everyone's performance experience** is at risk!
* The server is supposed to have a good CPU and a lot of memory, use it: store functions, run them from it, send only the result to the clients
* [publicVariable](publicVariable "publicVariable") and [setVariable](setVariable "setVariable") variable name length impacts network, be sure to send well-named, understandable variables  
  (*and not **playerNameBecauseThePlayerIsImportantAndWeNeedToKnowWhoTheyAreAllTheTimeEspeciallyInsideThisImpressiveFunction***)
* Use, use and use [remoteExec](remoteExec "remoteExec") & [remoteExecCall](remoteExecCall "remoteExecCall"). Ditch [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") for good!

ⓘ

See [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting") for more information.

## Equivalent Commands Performance

### call

[call](call "call") without arguments is faster than call with arguments:

<call> {}; // 0.0007 ms
123 <call> {}; // 0.0013 ms

Since the variables defined in the parent scope will be available in the [called](call "call") child scope, it could be possible to speed up the code by avoiding passing arguments all together, for example writing:

<player> <addEventHandler> ["HandleDamage", { <call> my_fnc_damage }];

instead of:

<player> <addEventHandler> ["HandleDamage", { [_this](Magic_Variables#this) <call> my_fnc_damage }];

### execVM and call

⚠

Using [execVM](execVM "execVM") multiple times make the game read the file and recompile it every time.  
If you use the script more than once, store its code in a variable or better, make it a [Function](Arma_3__Functions_Library "Arma 3: Functions Library")!

// myFile.sqf is an EMPTY file
<private> _myFunction [=](a___b) <compile> <preprocessFileLineNumbers> "myFile.sqf"; // compile time is done only once
<call> _myFunction; // 0.0009 ms
<execVM> "myFile.sqf"; // 0.275 ms
// myFile.sqf is BIS_fnc_showRespawnMenu
<private> _myFunction [=](a___b) <compile> <preprocessFileLineNumbers> "myFile.sqf"; // compile time is done only once
["close"] <call> _myFunction; // 0.0056 ms
["close"] <execVM> "myFile.sqf"; // 0.506 ms

### loadFile, preprocessFile and preprocessFileLineNumbers

// myFile.sqf is an empty file
<loadFile> "myFile.sqf"; // 0.219 ms
<preprocessFile> "myFile.sqf"; // 0.353 ms
<preprocessFileLineNumbers> "myFile.sqf"; // 0.355 ms

// myFile.sqf is BIS_fnc_showRespawnMenu
<loadFile> "myFile.sqf"; // 0.3516 ms
<preprocessFile> "myFile.sqf"; // 2.75 ms
<preprocessFileLineNumbers> "myFile.sqf"; // 2.73 ms

// myFile.sqf is a missing file
<loadFile> "myFile.sqf"; // 0.692 ms
<preprocessFile> "myFile.sqf"; // 0.6225 ms
<preprocessFileLineNumbers> "myFile.sqf"; // 0.6225 ms

⚠

The comparison of [loadFile](loadFile "loadFile") with preprocessFile* is not exactly fair as [loadFile](loadFile "loadFile") doesn't preprocess the file's content.  
On the other hand, the loaded file cannot contain any // or /* */ comments nor any [preprocessor instructions](PreProcessor_Commands "PreProcessor Commands") (including debug information like line numbers or file information).

### if

<if> (condition) <then> { /* thenCode */ }; // 0.0011 ms
<if> (condition) <exitWith> { /* exitCode */ }; // 0.0014 ms
<if> (condition) <then> { /* thenCode */ } <else> { /* elseCode */ }; // 0.0015 ms
<if> (condition) <then> [{ /* thenCode */ }, { /* elseCode */ }]; // 0.0016 ms

### if and select

Use [array] <select> boolean instead of the lazy-evaluated [if](if "if").

_result [=](a___b) ["false result", "true result"] <select> <true>; // 0.0011 ms
_result [=](a___b) <if> (<true>) <then> { "true result"; } <else> { "false result"; }; // 0.0017 ms

### if and switch

_result [=](a___b) <call> {
<if> (<false>) <exitWith> {};
<if> (<false>) <exitWith> {};
<if> (<true>) <exitWith> {};
<if> (<false>) <exitWith> {};
<if> (<false>) <exitWith> {};
}; // 0.0032 ms

_result [=](a___b) <switch> (<true>) <do> {
<case> (<false>)[:](a___b) {};
<case> (<false>)[:](a___b) {};
<case> (<true>) [:](a___b) {};
<case> (<false>)[:](a___b) {};
<case> (<false>)[:](a___b) {};
}; // 0.0047 ms

### if else and switch

_mode [=](a___b) "killed";
<switch> _mode <do> {
<case> "init"[:](a___b) {};
<case> "killed"[:](a___b) {};
<case> "respawned"[:](a___b) {};
}; // 0.0019 ms

_mode [=](a___b) "killed";
<if> (_mode [==](a____b) "init") <then> {} <else> {
<if> (_mode [==](a____b) "killed") <then> {} <else> {
<if> (_mode [==](a____b) "respawned") <then> {};
};
}; // 0.0019 ms

### in vs find

// String search
"bar" <in> "foobar" // 0.0008 ms
"foobar" <find> "bar" [>](a_greater_b) -1 // 0.0012 ms

// array search - case-sensitive
"bar" <in> ["foo", "Bar", "bar", "BAR"]; // 0.0012 ms
["foo", "Bar", "bar", "BAR"] <find> "bar" [>](a_greater_b) -1; // 0.0016 ms

### for

The [for](for "for")..[from](from "from")..[to](to "to")..[do](do "do") is twice as fast as its alternative syntax, [for](for "for")..[do](do "do").

<for> "_i" <from> 0 <to> 10 <do> { /* forCode */ }; // 0.015 ms
<for> [{ _i [=](a___b) 0 }, { _i [<](a_less_b) 100 }, { _i [=](a___b) _i [+](_) 1 }] <do> { /* forCode */ }; // 0.030 ms

### forEach vs count vs findIf

Both [forEach](forEach "forEach") and [count](count "count") commands will step through *all* the array elements and both commands will contain reference to current element with the [_x](Magic_Variables#x "Magic Variables") variable.
However, [count](count "count") loop is a little faster than [forEach](forEach "forEach") loop, but it does not benefit from the [_forEachIndex](Magic_Variables#forEachIndex "Magic Variables") variable.  
Also, there is a limitation as the code inside [count](count "count") expects [Boolean](Boolean "Boolean") or [Nothing](Nothing "Nothing") while the command itself returns [Number](Number "Number").
This limitation is very important if you try to replace your [forEach](forEach "forEach") by [count](count "count"). If you have to add an extra [true](true "true")/[false](false "false")/[nil](nil "nil") at the end to make [count](count "count") work, it will be slower than the [forEach](forEach "forEach") equivalent.

{ <diag_log> [_x](Magic_Variables#x) } <count> [1,2,3,4,5]; // 0.082 ms
{ <diag_log> [_x](Magic_Variables#x) } <forEach> [1,2,3,4,5]; // 0.083 ms

// with an empty array
_someoneIsNear [=](a___b) (<allUnits> <findIf> { [_x](Magic_Variables#x) <distance> [0,0,0] [<](a_less_b) 1000 }) [!=](a____b) -1; // 0.0046 ms
_someoneIsNear [=](a___b) { [_x](Magic_Variables#x) <distance> [0,0,0] [<](a_less_b) 1000 } <count> <allUnits> [>](a_greater_b) 0; // 0.0047 ms <
_someoneIsNear [=](a___b) {
<if> ([_x](Magic_Variables#x) <distance> [0,0,0] [<](a_less_b) 1000) <exitWith> { <true> };
<false>
} <forEach> <allUnits>; // 0.0060 ms

// with a 30 items array
_someoneIsNear [=](a___b) (<allUnits> <findIf> { [_x](Magic_Variables#x) <distance> [0,0,0] [<](a_less_b) 1000 }) [!=](a____b) -1; // 0.0275 ms
_someoneIsNear [=](a___b) { [_x](Magic_Variables#x) <distance> [0,0,0] [<](a_less_b) 1000 } <count> <allUnits> [>](a_greater_b) 0; // 0.0645 ms <
_someoneIsNear [=](a___b) {
<if> ([_x](Magic_Variables#x) <distance> [0,0,0] [<](a_less_b) 1000) <exitWith> { <true> };
<false>
} <forEach> <allUnits>; // 0.0390 ms

### findIf

[findIf](findIf "findIf") stops array iteration as soon as the condition is met.

[0,1,2,3,4,5,6,7,8,9] <findIf> { [_x](Magic_Variables#x) [==](a____b) 2 }; // 0.0050 ms
{ <if> ([_x](Magic_Variables#x) [==](a____b) 2) <exitWith> { [_forEachIndex](Magic_Variables#forEachIndex); }; } <forEach> [0,1,2,3,4,5,6,7,8,9]; // 0.0078 ms
_quantity [=](a___b) { [_x](Magic_Variables#x) [==](a____b) 2 } <count> [0,1,2,3,4,5,6,7,8,9]; // 0.0114 ms

### format vs str

<str> 33; // 0.0016 ms
<format> ["%1", 33]; // 0.0022 ms

### + vs format vs joinString

non-[String](String "String") data:

[33, 45, 78] <joinString> ""; // 0.0052 ms - no length limit
<format> ["%1%2%3", 33, 45, 78]; // 0.0054 ms - limited to ~8Kb
<str> 33 [+](_) <str> 45 [+](_) <str> 78; // 0.0059 ms - no length limit

[String](String "String") data:

["str1", "str2", "str3"] <joinString> ""; // 0.0015 ms - no length limit
<format> ["%1%2%3", "str1", "str2", "str3"]; // 0.0015 ms - limited to ~8Kb
"str1" [+](_) "str2" [+](_) "str3"; // 0.0012 ms - no length limit

### private

Direct declaration (<private> _var [=](a___b) value) is faster than declaring *then* assigning the variable.

<private> _a [=](a___b) 1;
<private> _b [=](a___b) 2;
<private> _c [=](a___b) 3;
<private> _d [=](a___b) 4;
// 0.0023 ms

<private> ["_a", "_b", "_c", "_d"];
_a [=](a___b) 1;
_b [=](a___b) 2;
_c [=](a___b) 3;
_d [=](a___b) 4;
// 0.0040 ms

However, if you have to reuse the same variable in a loop, external declaration is faster.  
The reason behind this is that a declaration in the loop will create, assign and delete the variable in each loop.  
An external declaration creates the variable only once and the loop only assigns the value.

<private> ["_a", "_b", "_c", "_d"];
<for> "_i" <from> 1 <to> 10 <do>
{
_a [=](a___b) 1; _b [=](a___b) 2; _c [=](a___b) 3; _d [=](a___b) 4;
};
// 0.0195 ms

<for> "_i" <from> 1 <to> 10 <do>
{
<private> _a [=](a___b) 1; <private> _b [=](a___b) 2; <private> _c [=](a___b) 3; <private> _d [=](a___b) 4;
};
// 0.0235 ms

### isNil

<isNil> "varName"; // 0.0007 ms
<isNil> { varName }; // 0.0012 ms

### isEqualType and typeName

[isEqualType](isEqualType "isEqualType") is much faster than [typeName](typeName "typeName")

"string" <isEqualType> 33; // 0.0006 ms
<typeName> "string" [==](a____b) <typeName> 33; // 0.0018 ms

### isEqualTo and count

// with a items array
<allUnits> <isEqualTo> []; // 0.0040 ms
<count> <allUnits> [==](a____b) 0; // 0.0043 ms

### select and param

[1,2,3] <select> 0; // 0.0008 ms
[1,2,3] <param> [0]; // 0.0011 ms

### createSimpleObject vs createVehicle

// createSimpleObject is over 43× faster than createVehicle!
<deleteVehicle> <createSimpleObject> ["a3\structures_f_mark\vr\shapes\vr_shape_01_cube_1m_f.p3d", [0,0,0]]; // ~0.08 ms
<deleteVehicle> <createSimpleObject> ["Land_VR_Shape_01_cube_1m_F", [0,0,0]]; // ~3.2 ms
<deleteVehicle> <createVehicle> ["Land_VR_Shape_01_cube_1m_F", [0,0,0], [], 0, "CAN_COLLIDE"]; // ~2.7 ms
<deleteVehicle> <createVehicle> ["Land_VR_Shape_01_cube_1m_F", [0,0,0], [], 0, "NONE"]; // ~78 ms

### objectParent and vehicle

<isNull> <objectParent> <player>; // 0.0013 ms
<vehicle> <player> [==](a____b) <player>; // 0.0022 ms

[![](/wikidata/images/thumb/9/9b/nearEntities_vs_nearestObjects.png/150px-nearEntities_vs_nearestObjects.png)](offline_stub)

nearEntities vs nearestObjects

### nearEntities and nearestObjects

[nearEntities](nearEntities "nearEntities") is much faster than [nearestObjects](nearestObjects "nearestObjects") given on range and amount of objects within the given range.
If range is over 100 meters it is highly recommended to use [nearEntities](nearEntities "nearEntities") over [nearestObjects](nearestObjects "nearestObjects").

// tested with a NATO rifle squad amongst solar power plant panels on Altis at coordinates [20762,15837]
<getPosATL> <player> <nearEntities> [["CAManBase"], 50]; // 0.0075 ms
<nearestObjects> [<getPosATL> <player>, ["CAManBase"], 50]; // 0.0145 ms

⚠

[nearEntities](nearEntities "nearEntities") only searches for [alive](alive "alive") objects and on-foot soldiers.  
In-vehicle units, killed units, destroyed vehicles, static objects and buildings will be ignored.

### Global Variables vs Local Variables

If you need to use global variable repeatedly in a loop, copy its value to local variable and use local variable instead:

SomeGlobalVariable [=](a___b) [123];
<for> "_i" <from> 1 <to> 100 <do>
{
SomeGlobalVariable <select> 0;
};
// 0.13 ms

is noticeably slower than

SomeGlobalVariable [=](a___b) [123];
<private> _var [=](a___b) SomeGlobalVariable;
<for> "_i" <from> 1 <to> 100 <do>
{
_var <select> 0;
};
// 0.08 ms

### Config path delimiter

[>>](config_greater_greater_name "config greater greater name") is slightly faster than [/](a___b "a / b") when used in config path with [configFile](configFile "configFile") or [missionConfigFile](missionConfigFile "missionConfigFile").

<configFile> [>>](config_greater_greater_name) "CfgVehicles"; // 0.0019 ms
<configFile> [/](a___b) "CfgVehicles"; // 0.0023 ms

ⓘ

A config path can be stored in a variable for later use, saving CPU time: _cfgVehicles [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgVehicles".

### getPos* and setPos*

<getPosWorld> // 0.0015 ms
<getPosASL> // 0.0016 ms
<getPosATL> // 0.0016 ms
<getPosASLW> // 0.0023 ms
<getPos> // 0.0030-0.0300 ms; performance depends on where this command is used - see its documentation
<position> // same as getPos
<getPosVisual> // same as getPos
<visiblePosition> // same as getPos

<setPosWorld> // 0.0060 ms
<setPosASL> // 0.0060 ms
<setPosATL> // 0.0060 ms
<setPos> // 0.0063 ms
<setPosASLW> // 0.0068 ms
<setVehiclePosition> // 0.0077 ms with "CAN_COLLIDE"
// 0.0390 ms with "NONE"

### toLower/toUpper vs toLowerANSI/toUpperANSI

// _myString is a 100 chars "aAaAaA(…)" string
<toLowerANSI> _myString; // 0.0006 ms
<toLower> _myString; // 0.0016 ms
<toUpperANSI> _myString; // 0.0006 ms
<toUpper> _myString; // 0.0016 ms

## Equivalent Data Structures Performance

### Key-Value Data Structures

<private> _hashMap [=](a___b) <createHashMapFromArray> [["id", 123], ["name", "player name"], ["unit", <player>]]; // since Arma 3 v2.02
<private> _goodFormat [=](a___b) [["id", "name", "unit"], [123, "player name", <player>]];
<private> _slowFormat [=](a___b) [["id", 123], ["name", "player name"], ["unit", <player>]];

<private> _name [=](a___b) _hashMap <get> "name"; // 0.0018ms
// this takes 0.0038ms:
<private> _index [=](a___b) _goodFormat <select> 0 <find> "name"; // loop in engine
<private> _name [=](a___b) _goodFormat <select> 1 <select> _index;
// this takes 0.0116ms:
<private> _index [=](a___b) _slowFormat <findIf> { [_x](Magic_Variables#x) <select> 0 [==](a____b) "name" }; // loop in script
<private> _name [=](a___b) _slowFormat <select> _index <select> 1;

ⓘ

[Database Functions](offline_stub "Category:Function Group: Database") use a slow format.

## Conversion From Earlier Versions

Each iteration of Bohemia games (Operation Flashpoint, Armed Assault, Arma 2, Take On Helicopters, Arma 3) brought their own new commands, especially Arma 2 and Arma 3.  
For that, if you are converting scripts from older versions of the engine, the following aspects should be reviewed.

### Loops

* [forEach](forEach "forEach") loops, depending on the situation, can be replaced by:
  + [apply](apply "apply")
  + [count](count "count")
  + [findIf](findIf "findIf")
  + [select](select "select")

### Array Operations

* **Adding an item:** myArray [+](_) [element] and myArray <set> [<count> myArray, element] have been replaced by [pushBack](pushBack "pushBack")
* **Selecting a random item:** [BIS_fnc_selectRandom](BIS_fnc_selectRandom "BIS fnc selectRandom") has been replaced by [selectRandom](selectRandom "selectRandom")
* **Removing items:** myArray <set> [1, <objNull>]; myArray <-> [<objNull>] has been replaced by [deleteAt](deleteAt "deleteAt") and [deleteRange](deleteRange "deleteRange")
* **Concatenating:** myArray [=](a___b) myArray [+](_) [element] has been *reinforced* with [append](append "append"): if you don't need the original array to be modified, use [+](_ "+")
* **Comparing:** use [isEqualTo](isEqualTo "isEqualTo") instead of [BIS_fnc_areEqual](BIS_fnc_areEqual "BIS fnc areEqual")
* **Finding common items:** [in](in "in") [forEach](forEach "forEach") loop has been replaced by [arrayIntersect](arrayIntersect "arrayIntersect")
* **Condition filtering:** [forEach](forEach "forEach") can be replaced by [select](select "select") (alternative syntax)

result [=](a___b) (arrayOfNumbers <select> { [_x](Magic_Variables#x) [%](a___b) 2 [==](a____b) 0 }); // 1.55 ms

result [=](a___b) [];
{
<if> ([_x](Magic_Variables#x) [%](a___b) 2 [==](a____b) 0) <then> { result <pushBack> [_x](Magic_Variables#x); };
} <forEach> arrayOfNumbers; // 2.57 ms

### Vector Operations

* [BIS_fnc_vectorMultiply](BIS_fnc_vectorMultiply "BIS fnc vectorMultiply") has been replaced by [vectorMultiply](vectorMultiply "vectorMultiply") (at least 6x faster)
* [BIS_fnc_vectorDivide](BIS_fnc_vectorDivide "BIS fnc vectorDivide") too, to an extent (see [its page](BIS_fnc_vectorDivide "BIS fnc vectorDivide") for more information)

<private> _vector [=](a___b) [102, 687, 1543];
<private> _factor [=](a___b) 53;
_vector <vectorMultiply> _factor; // 0.0028 ms
[_vector, _factor] <call> <BIS_fnc_vectorMultiply>; // 0.0145 ms
_vector <vectorMultiply> (1 [/](a___b) _factor); // 0.003 ms - but beware of 0 divisor
[_vector, _factor] <call> <BIS_fnc_vectorDivide>; // 0.017 ms

### String Operations

[String](String "String") manipulation has been simplified with the following commands:

* alternative syntax for [select](select "select"): string <select> index
* [toArray](toArray "toArray") and [toString](toString "toString") have been *reinforced* with [splitString](splitString "splitString") and [joinString](joinString "joinString")

### Number Operations

* [BIS_fnc_linearConversion](BIS_fnc_linearConversion "BIS fnc linearConversion") has been replaced by [linearConversion](linearConversion "linearConversion"). The command is **9 times faster**.
* [BIS_fnc_selectRandomWeighted](BIS_fnc_selectRandomWeighted "BIS fnc selectRandomWeighted") has been replaced by [selectRandomWeighted](selectRandomWeighted "selectRandomWeighted"). The command is **7 times faster**.

### Type Comparison

* [typeName](typeName "typeName") has been more than *reinforced* with [isEqualType](isEqualType "isEqualType").

### Multiplayer

* [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") has been replaced by [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall") and internally uses them. Use the engine commands from now on!

ⓘ

See also [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting").

### Parameters

* [BIS_fnc_param](BIS_fnc_param "BIS fnc param") has been replaced by [param](param "param") and [params](params "params"). The commands are approximately **14 times** faster. Use them!

Retrieved from "<https://community.bistudio.com/wiki?title=Code_Optimisation&oldid=376146>"

[Category](offline_stub "Special:Categories"):

* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")