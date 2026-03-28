From Bohemia Interactive Community

Category: [Scripting Topics](offline_stub "Category:Scripting Topics")

A variable is a "storage container" or "named placeholder" for data. You can read and modify the data once this container is created.  
Its "name" is referenced as [Identifier](Identifier "Identifier").

## Requirements

The following links guide to the basics to understand this article:

* [Introduction to Arma Scripting](Introduction_to_Arma_Scripting "Introduction to Arma Scripting")
* [Identifier](Identifier "Identifier")

## Initialisation

The first thing to do to create a variable is to find its name, also called [identifier](Identifier "Identifier"); this name must be speaking to the reader - keep in mind that code is meant to be read by *human beings* (see [Code Best Practices - Variable format](Code_Best_Practices#Variable_format "Code Best Practices")).

Once a proper name is found, it can be used to **declare** (or **initialise**) the variable:

myVariable [=](a___b) 0;

Before [Arma 2](offline_stub "Category:Arma 2"), querying undefined (or uninitialised) variables returns [nil](nil "nil") (undefined value); from [Arma 2](offline_stub "Category:Arma 2") and later, it returns an "Error Undefined variable in expression" error.

ⓘ

An undefined ([nil](nil "nil")) variable converted to [String](String "String") with [str](str "str") will return [scalar bool array string 0xe0ffffef](scalar_bool_array_string_0xe0ffffef "scalar bool array string 0xe0ffffef") (in [Armed Assault](offline_stub "Category:ArmA: Armed Assault")) and [scalar bool array string 0xfcffffef](scalar_bool_array_string_0xfcffffef "scalar bool array string 0xfcffffef") (in [Operation Flashpoint](offline_stub "Category:Operation Flashpoint")).  
Unless trying to emulate [isNil](isNil "isNil"), **always** declare your variable before trying to access it.

## Deletion

Once created, variables take up space in the computer's memory.  
This is not drastic for small variables, but if a big number of very large variables is used, it is recommended to undefine the unneeded ones in order to free up memory.

Variable deletion is done by setting its value to [nil](nil "nil"):

HugeVariable [=](a___b) <nil>;

ⓘ

Local variables are automatically freed (deleted from memory) when their scope is exited, avoiding the need to manually deallocate them.

## Scopes

Variables are only visible in certain scopes of the game. This prevents name conflicts between different variables in different [scripts](Script_File "Script File").

There are two main scopes:

### Global Scope

A global variable is visible from all scripts on the computer on which it was defined.
Names given to units in the [Mission Editor](Mission_Editor "Mission Editor") are also global variables pointing to those units, which may not be redefined or modified.

⚠

a global variable can be different from one machine to another! To ensure the global variable's proper broadcast, see [publicVariable](publicVariable "publicVariable"), [publicVariableServer](publicVariableServer "publicVariableServer") and [publicVariableClient](publicVariableClient "publicVariableClient").

If the value changes, the broadcast must be reapplied. e.g:

GlobalVariable [=](a___b) 33;
<publicVariable> "GlobalVariable";
GlobalVariable [=](a___b) 42; // GlobalVariable is now 42 on the current machine but still 33 on the others
<publicVariable> "GlobalVariable"; // updates the value to 42 for everyone

### Local Scope

A local variable is only visible in the [Script](Script_File "Script File"), [Function](Function "Function") or [Control Structure](Control_Structures "Control Structures") in which it was defined.

ⓘ

A local variable cannot be broadcast. In order to broadcast a local variable's *value*, it must be assigned to a global variable first:

<private> _myLocalVariable [=](a___b) 33;
<publicVariable> "_myLocalVariable"; // incorrect
GlobalVariable [=](a___b) _myLocalVariable;
<publicVariable> "GlobalVariable"; // correct

### Local Variables Scope

⚠

Local variables in [callable](call "call") code (e.g [Functions](Arma_3__Functions_Library "Arma 3: Functions Library")) should be scoped using the [private](private "private")/[privateAll](privateAll "privateAll") commands,
otherwise you may modify local variables of the [calling](call "call") script that are visible in the function.

// Since Arma 3 v1.54
<private> _myLocalVariable [=](a___b) 0;
// From Arma 2 until Arma 3 v1.54
<local> _myLocalVariable [=](a___b) 0;
// Before Arma 2
<private> "_myLocalVariable";
_myLocalVariable [=](a___b) 0;
// Alternative method to private multiple local variables at the same time
<private> ["_myLocalVariable1", "_myLocalVariable2"];
_myLocalVariable1 [=](a___b) 1;
_myLocalVariable2 [=](a___b) 2;

If a [private](private "private") variable is initialised within a [Control Structure](Control_Structures "Control Structures") (i.e. [if](if "if"), [for](for "for"), [switch](switch "switch"), [while](while "while")),
its existence will be limited to it and its sub-structures - the variable does not exist outside of the structure and will be seen as undefined.

| Variables lifespan | | | | | | | | | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  | **BEGINNING OF FILE** - e.g <execVM> "script.sqf"; |
|  |  |  |  |  |  |  |  |  | **TAG_GlobalVariable** = "Global variable"; // Global variable is accessible from any scope |
|  |  |  |  |
|  |  |  | [private](private "private") **_myVariable** = 0; |
|  |  | [if](if "if") (**_condition**) [then](then "then") |
|  |  | { |
|  |  | **_myVariable** = 1; |
|  |  |  | [private](private "private") **_myVariable** = 2; |
|  |  | **_myVariable** = 3; |
|  |  |  | } [else](else "else") { |
|  |  | **_myVariable** = 4; |
|  |  | [private](private "private") **_anotherVariable** = 10; |
|  |  | }; |
|  |  |  |
|  |  | [hint](hint "hint") [str](str "str") **_myVariable**; // if **_condition** is [true](true "true"), **_myVariable'**s value is **1**; |
|  |  | // if **_condition** is [false](false "false"), **_myVariable'**s value is **4**. |
|  |  |  |
|  |  | 0 [call](call "call") { |
|  |  | [hint](hint "hint") [str](str "str") **_myVariable**; // works, as [called](call "call") code runs in the same scope |
|  |  | }; |
|  |  |  |
|  |  | [**_myVariable**] [spawn](spawn "spawn") { |
|  |  |  | [hint](hint "hint") **TAG_GlobalVariable**; // works |
|  |  |  | [hint](hint "hint") [str](str "str") _myVariable; // throws an ["undefined variable" error](Debugging_Techniques#Common_errors "Debugging Techniques"), |
|  |  |  | // as **_myVariable** does **not** exist in this new script |
|  |  |  | }; |
|  |  |  |
|  |  | // trying to use **_anotherVariable** here would result in an ["undefined variable" error](Debugging_Techniques#Common_errors "Debugging Techniques"), |
|  |  | // **_anotherVariable** being only scoped in the [else](else "else") block. |
|  |  |  |  |  |  |  |  | **END OF FILE** - **TAG_GlobalVariable** keeps on living in [missionNamespace](missionNamespace "missionNamespace") |

| Correct | Incorrect |
| --- | --- |
| <private> _living [=](a___b) <false>; <if> (<alive> <player>) <then> { _living [=](a___b) <true>; }; <hint> <format> ["%1", _living]; // returns true | // - <if> (<alive> <player>) <then> { <private> _living [=](a___b) <true>; }; // throws an error since the private variable was // not initialised outside of the if control structure. <hint> <format> ["%1", _living]; |

## Data Types

Variables may store values of a certain [Data Types](offline_stub "Category:Data Types") ([String](String "String"), [Number](Number "Number"), etc). The kind of the value specifies the *type* of the variable.
Different [operators](Operators "Operators") and [commands](offline_stub "Category:Scripting Commands") require variables to be of different types.

A variable is not strongly typed and changes its type according to the new data:

<private> "_myVariable"; // nil
_myVariable [=](a___b) 1; // 1 (Number)
_myVariable [=](a___b) "test"; // "test" (String)

## Multiplayer Considerations

Storing functions (or any callable code) into global variables without securing them with [compileFinal](compileFinal "compileFinal") (since Arma 3) is a **very** bad practice in multiplayer.
The biggest security risk would be to see it being overridden by a malicious usage of [publicVariable](publicVariable "publicVariable"), setting potentially dangerous code in it.

The best option is to declare your function in [CfgFunctions](Arma_3__Functions_Library "Arma 3: Functions Library") so the engine secures it for you.

If you want to manually create a global function anyway, the best practice is the following:

TAG_MyGlobalVariableFunction [=](a___b) <compileFinal> <preprocessFileLineNumbers> "functionFile.sqf";

ⓘ

You should ideally run this code locally on every machine.
Using [publicVariable](publicVariable "publicVariable") on a "final" global function (created with [compileFinal](compileFinal "compileFinal")) will indeed broadcast the variable **and** make it final on other clients as well, but the network can quickly become saturated from sending big pieces of code.

## See also

* [Introduction to Arma Scripting](Introduction_to_Arma_Scripting "Introduction to Arma Scripting")
* [Identifier](Identifier "Identifier")
* [Data Types](offline_stub "Category:Data Types")
* [Control Structures](Control_Structures "Control Structures")
* [Magic Variables](Magic_Variables "Magic Variables")
* [private](private "private")/[privateAll](privateAll "privateAll") (Arma 3)
* [local](local "local") (Arma 2)

Retrieved from "<https://community.bistudio.com/wiki?title=Variables&oldid=376701>"

[Category](offline_stub "Special:Categories"):

* [Scripting Topics](offline_stub "Category:Scripting Topics")