From Bohemia Interactive Community

(Redirected from [SQF syntax](index "SQF syntax"))  

Category: [Syntax](offline_stub "Category:Syntax")

| [Real Virtuality](Real_Virtuality "Real Virtuality") Scripting | | |
| --- | --- | --- |
| Terminology | | [Argument](Argument "Argument") ● [Identifier](Identifier "Identifier") ● [Expression](Expression "Expression") ● [Operand](Operand "Operand") ● [Operators](Operators "Operators") ● [Parameter](Parameter "Parameter") ● [Statement](Statement "Statement") ● [Variables](Variables "Variables") ● [Magic Variables](Magic_Variables "Magic Variables") ● [Function](Function "Function") |
| Syntax | | SQF Syntax ● [SQS Syntax](SQS_Syntax "SQS Syntax") ● [Order of Precedence](Order_of_Precedence "Order of Precedence") ● [Control Structures](Control_Structures "Control Structures") |
| Tutorials | | [Introduction to Arma Scripting](Introduction_to_Arma_Scripting "Introduction to Arma Scripting") ● [Code Best Practices](Code_Best_Practices "Code Best Practices") ● [Example Code](offline_stub "Category:Example Code") ● [Code Optimisation](Code_Optimisation "Code Optimisation") ● [Mission Optimisation](Mission_Optimisation "Mission Optimisation") ● [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting") ● [SQS → SQF](SQS_to_SQF_conversion "SQS to SQF conversion") |
| Data Types | General | [Array](Array "Array") ● [Boolean](Boolean "Boolean") ● [Code](Code "Code") ● [Config](Config "Config") ● [Control](Control "Control") ● [Diary Record](Diary_Record "Diary Record") ● [Display](Display "Display") ● [Eden Entity](Eden_Entity "Eden Entity") ● [Eden ID](Eden_ID "Eden ID") ● [Editor Object](Editor_Object "Editor Object") ● [Group](Group "Group") ● [HashMap](HashMap "HashMap") ● [Location](Location "Location") ● [Namespace](Namespace "Namespace") ● [Number](Number "Number") ● [Object](Object "Object") ● [Script Handle](Script_Handle "Script Handle")   [Side](Side "Side") ● [String](String "String") ● [Structured Text](Structured_Text "Structured Text") ● [Task](Task "Task") ● [Team](Team "Team") ● [Team Member](Team_Member "Team Member") ● [NaN](NaN "NaN") ● [Anything](Anything "Anything") ● [Nothing](Nothing "Nothing") ● [Void](Void "Void") ● [Switch Type](Switch_Type "Switch Type") ● [While Type](While_Type "While Type") ● [With Type](With_Type "With Type") ● [For Type](For_Type "For Type") ● [If Type](If_Type "If Type") |
| Special Arrays | [Array of Eden Entities](Array_of_Eden_Entities "Array of Eden Entities") ● [Color](Color "Color") ● [Date](Date "Date") ● [ParticleArray](ParticleArray "ParticleArray") ● [Position](Position "Position") ● [Unit Loadout Array](Unit_Loadout_Array "Unit Loadout Array") ● [Vector3D](Vector3D "Vector3D") ● [Waypoint](Waypoint "Waypoint") |
| Scripting Commands | | [Scripting Commands](offline_stub "Category:Scripting Commands") ● [Scripting Commands by Functionality](offline_stub "Category:Scripting Commands by Functionality") |
| Scripting Functions | | [Scripting Functions](offline_stub "Category:Functions") ● [Functions by Functionality](offline_stub "Category:Functions by Functionality") |
| Debugging | | [Common Scripting Errors](offline_stub "Category:Common Scripting Errors") ● [Debugging Techniques](Debugging_Techniques "Debugging Techniques") ● [Exception handling](Exception_handling "Exception handling") |
| Advanced | | [Event Scripts](Event_Scripts "Event Scripts") ● [Event Handlers](offline_stub "Category:Event Handlers") ● [PreProcessor Commands](PreProcessor_Commands "PreProcessor Commands") ● [Initialisation Order](Initialisation_Order "Initialisation Order") ● [Performance Profiling](Performance_Profiling "Performance Profiling") |

**SQF** stands for **S**tatus **Q**uo **F**unction - a successor of [**S**tatus **Q**uo **S**cript](SQS_Syntax "SQS Syntax"), which is deprecated since [Armed Assault](offline_stub "Category:ArmA: Armed Assault") but could still be used in Arma 3.
SQF was first introduced in [Operation Flashpoint: Resistance](Operation_Flashpoint__Resistance "Operation Flashpoint: Resistance") together with the [call](call "call") operator in [update 1.85](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.85").

* "Status Quo" was a code name for [Operation Flashpoint](https://en.wikipedia.org/wiki/Operation_Flashpoint)
* "Combined Arms" was a code name for [Arma](https://en.wikipedia.org/wiki/ARMA_(series))
* "Futura" was a code name for [Arma 3](https://en.wikipedia.org/wiki/ARMA_3).

The SQF Language is fairly simple in how it is built.
In fact: there are barely any actual language structures at all.

The functionality is provided via so called *[operators](offline_stub "Category:Arma 3: Scripting Commands")* (or more commonly known [scripting commands](offline_stub "Category:Arma 3: Scripting Commands")).
Those [operators](offline_stub "Category:Scripting Commands Arma 3") are one of the following types: [Nular](#Nular_Operators)[sic](offline_stub "Template:sic"), [Unary](#Unary_Operators), or [Binary](#Binary_Operators).

## Terminating an expression

An SQF expression has to be terminated via either ; (preferred by convention!) or ,.

_num [=](a___b) 10;
_num [=](a___b) _num [+](_) 20; <systemChat> <str> _num;

In the above example, there are three expressions:

1. _num [=](a___b) 10
2. _num [=](a___b) _num [+](_) 20
3. <systemChat> <str> _num

All are separated by ; and not the line return - they could all be inlined and it would not impact the code.

## Brackets

* () - Round brackets are used to override the default [Order of Precedence](Order_of_Precedence "Order of Precedence") or improve legibility.
* [] - Square brackets define [Arrays](Array "Array").
* {} - Curly brackets enclose instances of the [Code](Code "Code") [Data Type](offline_stub "Category:Data Types"). They are also used in [Control Structures](Control_Structures "Control Structures").

## Whitespaces

Whitespace consists of tabs and/or space characters.

```
For the
 purposes of the
   engine
     The 'line' begins at the first non whitespace character.
```

Similarly, trailing whitespace at the end of a line or statement is also ignored.

## Blank Lines

Blank lines are lines containing nothing but whitespace and are therefore ignored by the engine.

## Comments

A comment is additional text that gets ignored when a script is parsed.
They serve as future reference and are often used to explain a specific part of the code.

In SQF, there are two kind of comments:

// in-line comment that ends on new line
/* block comment that can span above multiple lines
and ends on the following character combination: */

A comment can occur anywhere but inside a [string](String "String").
For example, the following would be valid:

1 [+](_) /* some random comment in an expression */ 1

It should be mentioned that there is a [comment](comment "comment") unary [operator](offline_stub "Category:Arma 3: Scripting Commands") that should not be used as it will actually be executed (thus taking time to execute) but does nothing besides consuming a [string](String "String").
There is no benefit in using it and the reason it exists is solely for backward compatibility.
Another way to make a *comment* that way, is to just place a [string](String "String"): /* some code */ "I can be considered as a comment but should not be used"; /* some other code */

*Comments are removed during the [preprocessing](PreProcessor_Commands "PreProcessor Commands") phase.* This is important to know as that prevents usage in e.g a [string](String "String") that gets compiled using the [compile](compile "compile") unary [operator](offline_stub "Category:Scripting Commands") or when only using [loadFile](loadFile "loadFile").

## Nular Operators

A nular[sic](offline_stub "Template:sic") operator is more or less a computed [variable](Variables "Variables"). Each time accessed, it will return the current state of something.
It is tempting to think of a nular[sic](offline_stub "Template:sic") [operator](offline_stub "Category:Arma 3: Scripting Commands") as nothing more but a magic [global variable](Variables "Variables"), but it is important to differentiate!

Consider following example in a mission with e.g. 5 units:

// put the result of allUnits into a Variable
_unitsArray [=](a___b) <allUnits>;
// display the current Array size using systemChat
<systemChat> <str> <count> _unitsArray;
// create a new unit in the player group
<group> <player> <createUnit> ["B_RangeMaster_F", <getPosATL> <player>, [], 0, "NONE"];
// output the Array size again
<systemChat> <str> <count> _unitsArray;
// output the size of allUnits
<systemChat> <str> <count> <allUnits>;

Now, what would the output of this look like?

```
System: 5
System: 5
System: 6
```

As you can see, _unitsArray was not automatically updated as it would have been if it was not generated each time. If [allUnits](allUnits "allUnits") was just a [global variable](Variables "Variables") with a reference to some internal managed array, our private [variable](Variables "Variables") should have had reflected the change as [value types](Data_Types "Data Types") are passed by reference.
The reason for this is because [allUnits](allUnits "allUnits") and other nular[sic](offline_stub "Template:sic") operators just return the current state of something and do not return a reference to eg. an [array](Array "Array") containing all units.
It is generated each time, which is why some of theese operators are more expensive to run then *just* using a [variable](Variables "Variables").

## Unary Operators

The unary [operators](offline_stub "Category:Arma 3: Scripting Commands") are operators that expect an argument on their right side (unary <argument>). They always will take the first argument that occurs.

A common mistake would be the following:

// create some Array containing three arrays
_arr [=](a___b) [[1, 2, 3, 4, 5], [1, 2, 3, 4], [1, 2]];
// wrongly use the select operator to get the count of the third array
<count> _arr <select> 2; // error

Now, what went wrong?

Let's put some brackets in the right places to make the mistake understandable:

(<count> _arr) <select> 2; // error

Due to the nature of unary [operators](offline_stub "Category:Arma 3: Scripting Commands"), count instantly consumes our [variable](Variables "Variables") *_arr* and returns the number *3*.
The *3* then is passed to [select](select "select") which does not knows what to do with a number as left argument and thus errors out.

To do it correctly, one would have to put the _arr <select> 2 in brackets.
The correct code thus would be:

// create an array containing three Arrays
_arr [=](a___b) [[1, 2, 3, 4, 5], [1, 2, 3, 4], [1, 2]];
// use brackets to correctly get count of the third Array
<count> (_arr <select> 2); // good :) will evaluate to 2

## Binary Operators

Binary [operators](offline_stub "Category:Arma 3: Scripting Commands") expect two arguments (<1st argument> binary <2nd argument>) and are executed according to their [precedence](#precedence). If their precedence is equal, they are executed left to right.

As example, we will look into the following expression:

// create a nested Array with 5 levels
_arr [=](a___b) [[[[[1]]]]];
// receive the nested number with some random math expressions
_arr <select> 0 <select> 1 <-> 1 <select> 15 [/](a___b) 3 <-> 5 <select> 0 <select> 10 [*](a___b) 10 [+](_) 4 [*](a___b) 0 <-> 100 // evaluates to 1

Now, let us analyze why this is happening for the first few expressions:

1. _arr is loaded
2. 0 is loaded
3. [select](select "select") is executed with the result of 1. & 2.
4. 1 is loaded
5. 1 is loaded
6. [-](- "-") is executed with the result of 4. & 5.
7. [select](select "select") is executed with the result of 3. & 6.
8. ...

If we now would put brackets at the correct spots, the expression will get clearer:

((((_arr <select> 0) <select> (1 <-> 1)) <select> ((15 [/](a___b) 3) <-> 5)) <select> 0) <select> (((10 [*](a___b) 10) [+](_) (4 [*](a___b) 0)) <-> 100)

As you can see the [*](a___b) and [/](a___b) are executed first which matches their [precedence](Order_of_Precedence "Order of Precedence").
Afterward, the [+](_) and <-> [operators](offline_stub "Category:Scripting Commands") will get executed followed by our [select](select "select") operator, which are executed from the left to the right.

Retrieved from "<https://community.bistudio.com/wiki?title=SQF_Syntax&oldid=363899>"

[Category](offline_stub "Special:Categories"):

* [Syntax](offline_stub "Category:Syntax")