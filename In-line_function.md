From Bohemia Interactive Community

(Redirected from [In-line function](index "In-line function"))  

Category: [Scripting Topics](offline_stub "Category:Scripting Topics")

⚠

For a proper writing tutorial, see [Writing a Function](Arma_3__Writing_a_Function "Arma 3: Writing a Function").  

See also:

* [Arma 2: Functions Library](Arma_2__Functions_Library "Arma 2: Functions Library")
* [Take On Helicopters: Functions Library](Take_On_Helicopters__Functions_Library "Take On Helicopters: Functions Library")
* [Arma 3: Functions Library](Arma_3__Functions_Library "Arma 3: Functions Library")

A **function** contains [code](Code "Code") which usually consists of an *input*, *processing* and *output* part. Functions were first introduced in the [Operation Flashpoint: Resistance](Operation_Flashpoint__Resistance_Version_History "Operation Flashpoint: Resistance Version History") patch.
The main advantages of functions are:

Improved legibility
:   By writing the code once and re-using it by calling the function

Easier debugging
:   If your function contains an error, you only have to fix it in one place

## Types of function

### Functions-as-files

:   *See [calling functions](Function#Call "Function") for how a function-as-file is called.*

Functions as files are functions stored within a file. These are usually used for larger and more complex functions. The code is evaluated in the same way, however, there are additional commands which must include the file before the function itself can be called.

// Code inside fn_showHint.sqf
<hint> "Function was executed!"; // Function will show a hint when executed

### Inline functions

Inline functions are functions are technically [code](Code "Code") which is often stored within a variable or declared as a function parameter. Inline functions operate the same way as functions-as-files as both are evaluated in the same way, but the difference is that inline functions are stored within parentheses {}, whereas functions-as-files do not require these.

// Inline function as variable
TAG_fnc_showHint [=](a___b)
{
<hint> "Function was executed!"; // Function will show a hint when executed
};
<call> TAG_fnc_showHint;

## Anatomy of a function

When scripting, there are two types of functions: functions-as-files and inline functions.
Functions-as-files are instances where the a whole file itself is used to house a function, whereas inline functions are either contained within a variable or as a parameter of a function.
Some built-in functions require functions-as-files, whereas most will support both.

### Parameters (input)

Parameters for functions are available to the function via the [magic variable](Magic_Variables "Magic Variables") [_this](Magic_Variables#this "Magic Variables").
Declaration of parameters can be done using the [params](params "params") command. Common practice for defining parameters is done via the use of [private](private "private") variables and defined variables.

// Code inside fn_showHint.sqf
<params> ["_text"];
<hint> _text;

// Inline function as variable
TAG_fnc_showHint [=](a___b)
{
<params> ["_text"];
<hint> _text;
};

"Function was executed!" <call> TAG_fnc_showHint;

Parameters passed to functions are passed **before** the function, rather than after (such as the mathematical or c-like syntax *f(x)*).

// Array variable as parameter
_myTempParams [=](a___b) [_parameterOne, _parameterTwo];
_myTempVariableTwo [=](a___b) _myTempParams <call> myInlineFunction;

// Array as parameter
_myTempVariable [=](a___b) [_parameterOne,_parameterTwo] <call> myInlineFunction;

### Return Values (output)

The value of the last executed statement in a function is returned to the calling instance.

my_fnc [=](a___b) {
<if> ([_this](Magic_Variables#this) [>](a_greater_b) 0) <exitWith> {
[_this](Magic_Variables#this) [+](_) 1
};
[_this](Magic_Variables#this) <-> 1
};
<hint> <str> ( 5 <call> my_fnc); // 6
<hint> <str> (-5 <call> my_fnc); // -6

In the first example "_this + 1" is the last executed statement in my_fnc, in the second example it is "_this - 1".

ⓘ

It was believed at one point that the returning statement should not have a semicolon ; after it; this is false and having a semicolon does not change anything and is recommended.

my_fnc [=](a___b) {
a [=](a___b) 1;
b [=](a___b) 2;
c [=](a___b) a [+](_) b;
c // ← fine
};

my_fnc [=](a___b) {
a [=](a___b) 1;
b [=](a___b) 2;
c [=](a___b) a [+](_) b;
c; // ← better
};

More examples:

// myCode.sqf
<private> _myName [=](a___b) [_this](Magic_Variables#this) <select> 0;
<private> _returnMe [=](a___b) "FAIL";
<if> (_myName [==](a____b) "Test") <then>
{
_returnMe [=](a___b) "PASS";
};
_returnMe;

// myCodeInline
myCodeReturnValue [=](a___b) {
<private> _myName [=](a___b) [_this](Magic_Variables#this) <select> 0;
<private> _returnMe [=](a___b) "FAIL";
<if> (_myName [==](a____b) "Kaboom") <then>
{
_returnMe [=](a___b) "PASS";
};
_returnMe
};
_myCalledVariable [=](a___b) ["Kaboom"] <call> myCodeReturnValue; // "PASS"
_myCalledVariableFail [=](a___b) ["Blah"] <call> myCodeReturnValue; // "FAIL"

// return.sqf
STATEMENT 1;
STATEMENT 2;
RETURN_VALUE

// test.sqf
value [=](a___b) <call> <compile> <preprocessFile> "return.sqf";
// value is now RETURN_VALUE
<call> <compile> <preprocessFile> "return.sqf";
// valid, but RETURN_VALUE is not saved anywhere

### Execution

[![](/wikidata/images/4/46/Function_Execution.png)](offline_stub)

Function Execution Diagram in [scheduled environment](Scheduler#Scheduled_Environment "Scheduler")  
  
**Executing Instance :** [script](Script_File "Script File"), function or game engine

Functions can be executed from several points in the game:

* Other [scripts](Script_File "Script File")
* Other functions
* Scripting lines in the [Mission Editor](ArmA__Mission_Editor "ArmA: Mission Editor")
* [Event Handlers](offline_stub "Category:Event Handlers") in addon config files

Functions are first loaded as [String](String "String") from a file via [preprocessFile](preprocessFile "preprocessFile") or [loadFile](loadFile "loadFile"). They are then executed via the [call](call "call") or [spawn](spawn "spawn") command. Since Armed Assault the loaded [String](String "String") needs to be [compiled](compile "compile") in order to convert it to [Code](Code "Code"), which is required for [call](call "call") or [spawn](spawn "spawn").

#### Call

Example (Operation Flashpoint):

myFunction1 [=](a___b) <loadFile> "myFunction1.sqf";
myFunction2 [=](a___b) <preprocessFile> "myFunction2.sqf";
<call> myFunction1;
[1, 2] <call> myFunction2;

Example (Armed Assault):

myFunction1 [=](a___b) <compile> <loadFile> "myFunction1.sqf";
myFunction2 [=](a___b) <compile> <preprocessFile> "myFunction2.sqf";
_result1 [=](a___b) <call> myFunction1;
_result2 [=](a___b) [1, 2] <call> myFunction2;

Functions executed using [call](call "call") are run *within* the executing instance, which waits for the result of the function.
Unlike scripts, functions halt all other game engine processes until the function has completed its instructions.
This means functions run faster than scripts, and the result of functions is immediate and unambiguous.
It can also mean that if a function takes too long to run it will have an adverse effect on game play - large functions or CPU intensive functions can cause the game to seize up until it completes.
When creating a functions you want the function to be short and sweet to achieve the best results.

ⓘ

You can still use the special variables and commands of [scripts](Script_File "Script File") in functions (Armed Assault only)!

#### Spawn

Functions may also be executed using [spawn](spawn "spawn"), but then the function result is not accessible, making it behave more like a procedure.
Spawned functions will run asynchronously or *alongside* the executing instance. This helps prevent large CPU intensive functions from seizing up the game.

Example (Armed Assault):

myFunction1 [=](a___b) <compile> <loadFile> "myFunction1.sqf";
myFunction2 [=](a___b) <compile> <preprocessFile> "myFunction2.sqf";
_param <spawn> myFunction1;
[1, 2] <spawn> myFunction2;

## Examples

### Example 1: max.sqf

In this example the function returns maximum of first and second argument.

max.sqf

//"Return maximum of first and second argument";
<params> ["_a", "_b"];
[_b, _a] <select> (_a [>](a_greater_b) _b);

alternative max.sqf (big boys code :))

([_this](Magic_Variables#this) <select> 0) <max> ([_this](Magic_Variables#this) <select> 1);

executing script:

fMax [=](a___b) <compile> <preprocessFile> "max.sqf";
maxValue [=](a___b) [3, 5] <call> fMax;
// maxValue is now 5

### Example 2: infantrySafe.sqf

In this example the function returns no value and switches all units to safe mode.

// Switch all infantry units to safe mode
{
<if> (<vehicle> [_x](Magic_Variables#x) [==](a____b) [_x](Magic_Variables#x)) <then>
{
[_x](Magic_Variables#x) <setBehaviour> "safe";
}
} <forEach> [_this](Magic_Variables#this);

### Example 3: Inline Function

An inline-function can be created in any script:

FNC_sayhello [=](a___b) {<hint> <format> ["hello %1", [_this](Magic_Variables#this)]};

This function can then be called (in other scripts, functions, unit's init lines, trigger activation fields, etc.) via:

<name> <player> <call> FNC_sayhello

In case the function doesn't require any arguments you can just call the function.

<call> FNC_helloall

## See also

* [Scripts](Script_File "Script File")
* [SQF Syntax](SQF_Syntax "SQF Syntax")
* [call](call "call")

Retrieved from "<https://community.bistudio.com/wiki?title=Function&oldid=349916#Inline_functions>"

[Category](offline_stub "Special:Categories"):

* [Scripting Topics](offline_stub "Category:Scripting Topics")