From Bohemia Interactive Community

(Redirected from [ArmA: Armed Assault: Introduction to Scripting](index "ArmA: Armed Assault: Introduction to Scripting"))  

Categories: [To-do](offline_stub "Category:To-do")[Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")

Scripting is one of the most powerful and most versatile tools available in the Arma sandbox. Unfortunately, it is also one of the most complex and unforgiving aspects of addon (i.e. mod) and mission creation.

All Arma games from Arma: Cold War Assault to Arma 3 use a scripting language called [SQF](SQF_Syntax "SQF Syntax"). Its predecessor [SQS](SQS_Syntax "SQS Syntax") has been considered deprecated since Armed Assault (2006) and is no longer used.
As of Arma Reforger (2022), SQF has been succeeded by [Enforce Script](offline_stub "Category:Arma Reforger/Modding/Scripting/Guidelines"). This document only considers SQF.

## Scripting Topics

There is a plethora of topics to learn about in the context of Arma scripting (see the table below).
Fortunately, there is no need to acquire detailed knowledge about all of these things in order to get started with scripting.
To aid with prioritisation, this page provides three selections of topics, each relevant to beginner, intermediate and advanced scripters respectively.

| [Real Virtuality](Real_Virtuality "Real Virtuality") Scripting | | |
| --- | --- | --- |
| Terminology | | [Argument](Argument "Argument") ● [Identifier](Identifier "Identifier") ● [Expression](Expression "Expression") ● [Operand](Operand "Operand") ● [Operators](Operators "Operators") ● [Parameter](Parameter "Parameter") ● [Statement](Statement "Statement") ● [Variables](Variables "Variables") ● [Magic Variables](Magic_Variables "Magic Variables") ● [Function](Function "Function") |
| Syntax | | [SQF Syntax](SQF_Syntax "SQF Syntax") ● [SQS Syntax](SQS_Syntax "SQS Syntax") ● [Order of Precedence](Order_of_Precedence "Order of Precedence") ● [Control Structures](Control_Structures "Control Structures") |
| Tutorials | | Introduction to Arma Scripting ● [Code Best Practices](Code_Best_Practices "Code Best Practices") ● [Example Code](offline_stub "Category:Example Code") ● [Code Optimisation](Code_Optimisation "Code Optimisation") ● [Mission Optimisation](Mission_Optimisation "Mission Optimisation") ● [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting") ● [SQS → SQF](SQS_to_SQF_conversion "SQS to SQF conversion") |
| Data Types | General | [Array](Array "Array") ● [Boolean](Boolean "Boolean") ● [Code](Code "Code") ● [Config](Config "Config") ● [Control](Control "Control") ● [Diary Record](Diary_Record "Diary Record") ● [Display](Display "Display") ● [Eden Entity](Eden_Entity "Eden Entity") ● [Eden ID](Eden_ID "Eden ID") ● [Editor Object](Editor_Object "Editor Object") ● [Group](Group "Group") ● [HashMap](HashMap "HashMap") ● [Location](Location "Location") ● [Namespace](Namespace "Namespace") ● [Number](Number "Number") ● [Object](Object "Object") ● [Script Handle](Script_Handle "Script Handle")   [Side](Side "Side") ● [String](String "String") ● [Structured Text](Structured_Text "Structured Text") ● [Task](Task "Task") ● [Team](Team "Team") ● [Team Member](Team_Member "Team Member") ● [NaN](NaN "NaN") ● [Anything](Anything "Anything") ● [Nothing](Nothing "Nothing") ● [Void](Void "Void") ● [Switch Type](Switch_Type "Switch Type") ● [While Type](While_Type "While Type") ● [With Type](With_Type "With Type") ● [For Type](For_Type "For Type") ● [If Type](If_Type "If Type") |
| Special Arrays | [Array of Eden Entities](Array_of_Eden_Entities "Array of Eden Entities") ● [Color](Color "Color") ● [Date](Date "Date") ● [ParticleArray](ParticleArray "ParticleArray") ● [Position](Position "Position") ● [Unit Loadout Array](Unit_Loadout_Array "Unit Loadout Array") ● [Vector3D](Vector3D "Vector3D") ● [Waypoint](Waypoint "Waypoint") |
| Scripting Commands | | [Scripting Commands](offline_stub "Category:Scripting Commands") ● [Scripting Commands by Functionality](offline_stub "Category:Scripting Commands by Functionality") |
| Scripting Functions | | [Scripting Functions](offline_stub "Category:Functions") ● [Functions by Functionality](offline_stub "Category:Functions by Functionality") |
| Debugging | | [Common Scripting Errors](offline_stub "Category:Common Scripting Errors") ● [Debugging Techniques](Debugging_Techniques "Debugging Techniques") ● [Exception handling](Exception_handling "Exception handling") |
| Advanced | | [Event Scripts](Event_Scripts "Event Scripts") ● [Event Handlers](offline_stub "Category:Event Handlers") ● [PreProcessor Commands](PreProcessor_Commands "PreProcessor Commands") ● [Initialisation Order](Initialisation_Order "Initialisation Order") ● [Performance Profiling](Performance_Profiling "Performance Profiling") |

## Beginner Scripting

🚧

**[TODO](offline_stub "Category:To-do"):**

* Using existing functions

### Variables

[Variables](Variables "Variables") are a fundamental building block of scripting (and programming in general). Like in mathematics, they serve as placeholders for values. A few examples:

* A [=](a___b) 1; The variable A now has the value 1.
* B [=](a___b) 2; The variable B now has the value 2.
* C [=](a___b) "Hello World!"; The variable C now has the value "Hello World!".

A variable always has a [Data Type](Data_Types "Data Types"). In the example above, the variables A and B both have the data type [Number](Number "Number"), while C has the data type [String](String "String"). The data type of a variable is not fixed and changes automatically based on the current value of the variable.

### Commands and Operators

Two other basic tools of scripting are commands and [Operators](Operators "Operators"). In fact, they are so basic that the examples in the [Variables](#Variables) section above already had to make use of an operator: The equals sign ([=](a___b)) serves as the assignment operator, assigning values to variables. Similarly, symbols such as [+](_), <->, [*](a___b) and [/](a___b) are also operators. Using operators is quite simple:

A [=](a___b) 1.5;
B [=](a___b) -2 [*](a___b) A;
C [=](a___b) A [+](_) B [+](_) 3.5; // Result: C is 2

Commands are often more versatile and complex than operators and can sometimes be used to interact with the game in some way. For instance, the [setPosATL](setPosATL "setPosATL") command can be used to change the position of an object in the game world, the [damage](damage "damage") command returns the amount of damage an object has suffered and the [systemChat](systemChat "systemChat") command can be used to display a message in the system chat.

While operators are usually fairly intuitive to use, commands are often more complicated. As such, every single command (and every single operator) has a dedicated [Community Wiki](Main_Page "Main Page") page documenting it. This makes the Community Wiki an essential resource for scripting as it can be consulted whenever an unfamiliar command is encountered or needs to be used. The documentation commonly includes information about the behaviour and effect of the command, its return value and the purpose and data types of its parameters.

ⓘ

Commands List can be found here: [Scripting Commands](offline_stub "Category:Scripting Commands").

### Control Structures, Conditions and Booleans

[Control Structures](Control_Structures "Control Structures") allow scripts to accomplish complex tasks. See the following:

<if> (<damage> <player> [>](a_greater_b) 0.5) <then>
{
<player> <setDamage> 0;
<systemChat> "The player has been healed.";
}
<else>
{
<systemChat> "The player is fine.";
};

This code behaves differently depending on the damage status of the player. The [systemChat](systemChat "systemChat") output and whether or not the player is healed changes dynamically based on how much health the player has when the code is executed.

#### Conditions

In the example above, the condition is <damage> <player> [>](a_greater_b) 0.5. Like all conditions, it results in a [Boolean](Boolean "Boolean") value when evaluated:

1. First, <damage> <player> is evaluated and returns a number.
2. Then, the [>](a_greater_b) operator compares that number to 0.5:
   * If the number is greater than 0.5, the [>](a_greater_b) operator returns [true](true "true").
   * If the number is less than or equal to 0.5, the [>](a_greater_b) operator returns [false](false "false").

#### Booleans

The data type [Boolean](Boolean "Boolean") only has two possible values: [true](true "true") and [false](false "false").

##### Boolean Operations

There are three basic operations that can be performed on Boolean values:

| Operation | Description | SQF Operator | SQF Command |
| --- | --- | --- | --- |
| NOT (Negation) | Inverts the input value. | [!](__a) | [not](not "not") |
| AND (Conjunction) | Combines two Booleans into one. Only returns [true](true "true") if both input values are [true](true "true"). | [&&](a____b) | [and](and "and") |
| OR (Disjunction) | Combines two Booleans into one. Returns [true](true "true") if at least one of the input values is [true](true "true"). | [||](a_or_b) | [or](or "or") |

Both the input and the output of these operations are Boolean values. Their behaviour is defined as follows:

|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | NOT | | | --- | --- | | Expression | Result | | [!](__a)<true> | [false](false "false") | | [!](__a)<false> | [true](true "true") | | | AND | | | --- | --- | | Expression | Result | | <true> [&&](a____b) <true> | [true](true "true") | | <true> [&&](a____b) <false> | [false](false "false") | | <false> [&&](a____b) <true> | [false](false "false") | | <false> [&&](a____b) <false> | [false](false "false") | | | OR | | | --- | --- | | Expression | Result | | <true> [||](a_or_b) <true> | [true](true "true") | | <true> [||](a_or_b) <false> | [true](true "true") | | <false> [||](a_or_b) <true> | [true](true "true") | | <false> [||](a_or_b) <false> | [false](false "false") | |

#### Complex Conditions

Boolean operations can be used to create complex conditions by combining multiple conditions into one.

<if> ((<alive> VIP_1 [&&](a____b) <triggerActivated> VIP_1_Task_Complete) [||](a_or_b) (<alive> VIP_2 [&&](a____b) <triggerActivated> VIP_2_Task_Complete)) <then>
{
<systemChat> "At least one VIP has been rescued.";
};

ⓘ

Beginners sometimes write conditions such as <if> (Condition [==](a____b) <true>) or <if> (Condition [==](a____b) <false>).  

While doing so is not a real error, it is unnecessary because [Control Structures](Control_Structures "Control Structures") (and [Triggers](Trigger "Trigger")) always implicitly compare the condition to [true](true "true").

The correct (as in faster, more common and more readable) way to write such conditions is <if> (Condition) and <if> ([!](__a)Condition) respectively.

### Arrays

An [Array](Array "Array") is a [Data Type](offline_stub "Category:Data Types") that can be seen as a list of items. This list can hold none to multiple elements of different types:

[] // an empty array
[<true>] // an array of 1 element (Boolean)
[0, 10, 20, 30, 40, 50] // an array of 6 elements of Number type
["John Doe", 32, <true>] // an array of 3 elements of different types (String, Number, Boolean)

An array is a useful way to keep data together and is used for example to store positions.

#### Positions

[Positions](Position "Position") are represented as 2D or 3D [Arrays](Array "Array") of [Numbers](Number "Number") (usually in the format [X, Y] or [X, Y, Z]) where X represents West-East, Y represents South-North and Z represents altitude.
However, there are some important caveats and distinctions one should be aware of - for instance, the positions [0, 0, 0] ASL (**A**bove **S**ea **L**evel) and [0, 0, 0] AGL (**A**bove **G**round **L**evel) are not necessarily equivalent.
It is therefore highly recommended to read the [Positions](Position "Position") page before working with positions.

### Script Files

Scripts are usually placed in [Script Files](Script_File "Script File"). It is of course possible and sometimes even necessary to use short pieces of code in the Editor (e.g. in the *On Activation* expression of a [Trigger](Trigger "Trigger")), but scripts can become long and complex, and then working with them is far easier when they are properly placed in script files. Additionally, some features are only accessible through the use of script files ([Event Scripts](Event_Scripts "Event Scripts") for example).

Script files are basically just text files with a certain filename extension. For script files, that file extension is .sqf (or .sqs), but in the broader context of Arma scripting, modification, configuration and mission design, more file extensions can be encountered: .ext, .hpp, .cpp and .cfg to mention the most common ones.

#### File Creation

Unfortunately, Windows does not make the creation of blank files with a desired file extension easily accessible.

For instance, a common pitfall when trying to use [Description.ext](Description.ext "Description.ext") (a file that is used to configure certain mission features such as the respawn settings) for the first time is (unknowingly) creating Description.ext.txt instead of Description.ext because the Windows File Explorer hides file extensions by default.
Obviously, Description.ext.txt will not work and will not have any of the desired effects on the mission because the game does not recognize it as Description.ext, but identifying a wrong file extension as the root cause of an issue when troubleshooting is notoriously difficult as one is usually looking for errors in the code and not in the filename.

While there are many different ways to create a blank text file with a specific file extension, the easiest method using native Windows tools is probably this:

* Preparation (only needs to be done once):

1. Open the File Explorer
2. Open the *View* tab at the top
3. Tick the *File name extensions* checkbox

* File Creation:

1. Navigate to the location where you want to create a new script file
2. Right-click
3. Go to *New*
4. Click on *Text Document*
5. Rename New Text Document.txt to what you need

ⓘ

It is also possible to bypass Notepad's automatic addition of the .txt extension by wrapping the file name in quote, e.g "description.ext".

#### File Locations

In the context of mission creation, script files generally need to be placed in the corresponding *scenario folder* (often also called the *mission root folder*). Every mission has its own scenario folder, it is created by the Editor when saving the scenario for the first time.
By default it only contains a single file called [mission.sqm](Mission.sqm "Mission.sqm"); this file mostly stores data regarding Editor-placed entities and does not need to be touched when scripting.

[Description.ext](Description.ext "Description.ext") and [Event Scripts](Event_Scripts "Event Scripts") have to be placed directly in the root of the scenario folder (i.e. next to mission.sqm), but all other files can be placed in subfolders of the scenario folder.
A well-structured scenario folder could look like this:

```
Apex%20Protocol.Tanoa/
├── functions/
│   ├── fn_myFirstFunction.sqf
│   └── fn_mySecondFunction.sqf
├── scripts/
│   ├── myFirstScript.sqf
│   └── mySecondScript.sqf
├── description.ext
├── initPlayerLocal.sqf
├── initServer.sqf
└── mission.sqm
```

Each scenario folder is stored in either the missions or the mpmissions subfolder of the folder containing the [Arma Profile](Profile "Profile") that was used to create the scenario.
For instance, the path to the scenario folder from the example above could be:

```
C:\Users\Scott Miller\Documents\Arma 3 - Other Profiles\Keystone\missions\Apex%20Protocol.Tanoa
```

The Editor uses [percent-encoding](https://en.wikipedia.org/wiki/Percent-encoding) for scenario folder names, that is why whitespaces in the scenario name are replaced with %20.

ⓘ

The [Eden Editor](offline_stub "Category:Eden Editor") provides a useful shortcut to quickly open a mission's scenario folder in the Windows File Explorer:
With the mission open in the Editor, go to *Scenario* in the top left and then click on *Open Scenario Folder*.

**See Also:**

* [2D Editor: External](2D_Editor__External "2D Editor: External")
* [Eden Editor: Scenario Folder](Eden_Editor__Scenario_Folder "Eden Editor: Scenario Folder")
* [Profile](Profile "Profile") (the possible profile folder paths are listed there)

#### Editing Script Files

Because script files are essentially plain text files, they can be edited with just about any text editor. For instance, the native Windows Notepad can be used, but working with it is not very comfortable. As such, regular scripters typically use more versatile applications such as [Notepad++](https://notepad-plus-plus.org) or [Visual Studio Code](https://code.visualstudio.com), usually in combination with plugins that add additional support for SQF. One feature commonly provided by these plugins is *syntax highlighting*, and for good reason: Syntax highlighting makes code significantly more readable and helps recognizing and avoiding basic syntax errors. Consequently, it is highly recommended to use syntax highlighting.

See [Community Tools - Code Edition](offline_stub "Category:Community Tools") for a selection of community-made applications and plugins for Arma Scripting.

#### Script Execution

The [execVM](execVM "execVM") command is used to execute script files.

For instance, myFirstScript.sqf from the [File Locations](#File_Locations) example above can simply be executed like so:

<execVM> "scripts\myFirstScript.sqf";

This can be done anywhere: Within another script, from the [Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console"), in the *On Activation* or *On Deactivation* expression of a [Trigger](Trigger "Trigger") or in the init field of an [Object](Eden_Editor__Object "Eden Editor: Object") in the Editor.

## Intermediate Scripting

🚧

**[TODO](offline_stub "Category:To-do"):**

* [Functions](offline_stub "Category:Functions")
* [Namespaces](Namespace "Namespace"), [Scopes](Variables#Scopes "Variables")
* [Event Handlers](offline_stub "Category:Event Handlers")
* [HashMaps](HashMap "HashMap")

## Advanced Scripting

🚧

**[TODO](offline_stub "Category:To-do"):**

* [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting")
* [GUIs](GUI_Tutorial "GUI Tutorial")
* [Code Optimisation](Code_Optimisation "Code Optimisation")
* [Debugging Techniques](Debugging_Techniques "Debugging Techniques")

## Miscellaneous

ⓘ

This section contains content from an old version of this page which is due to be updated.

## Before anything

Is your idea necessary?
:   Will players even notice or use what you want to script? Just because you can does not mean you should. Sometimes less is more!

Is it possible to do this in the editor?
:   The [Eden Editor](offline_stub "Category:Eden Editor") is a powerful tool and with it alone one can achieve a lot of things without writing a single line of code.
:   Poorly written scripts are a frequent cause of poor performance, both in singleplayer and multiplayer scenarios.

Can it be scripted using SQF?
:   This question might be hard to answer. Try to get as much information about what you want to do and what [commands](offline_stub "Category:Scripting Commands") and [functions](offline_stub "Category:Functions") there are before spending time on writing a script, just to find out that what you hoped to achieve is not possible after all.

ⓘ

Scripting is not the solution for everything!

### Terms

The following is a collection of terms frequently encountered when talking or reading about scripting.

Game Engine
:   The core program of the game which executes your scripting commands at run time.

Script / Script File
:   Scripts are usually placed in [script files](Script_File "Script File"). Script files contain code.

Syntax
:   See [SQF Syntax](SQF_Syntax "SQF Syntax") (Arma, Arma 2, Arma 3).
:   See [SQS Syntax](SQS_Syntax "SQS Syntax") (Operation Flashpoint, Arma).

Variables
:   A [Variable](Variables "Variables") is a named storage container for data.
:   The name of a variable is called its [Identifier](Identifier "Identifier").

Data Types
:   The [Data Type](offline_stub "Category:Data Types") of a variable specifies which kind of data that variable can contain.

Operators
:   See [Operators](Operators "Operators")

Control Structures
:   See [Control Structures](Control_Structures "Control Structures")

Functions
:   See [Function](Function "Function")

### Must-Read Articles

#### Best Practices

See [Code Best Practices](Code_Best_Practices "Code Best Practices")

#### Debugging

* [Debugging Techniques](Debugging_Techniques "Debugging Techniques")
* [Community Tools - Debug Console/System](offline_stub "Category:Community Tools")

#### Optimisation

* [Code Optimisation](Code_Optimisation "Code Optimisation")
* [Mission Optimisation](Mission_Optimisation "Mission Optimisation")

### Useful Links

These pages cover further aspects of scripting:

* [Example Code](offline_stub "Category:Example Code")
* [Control Structures](Control_Structures "Control Structures")
* [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting")
* [Exception handling](Exception_handling "Exception handling")
* [Script File](Script_File "Script File")
* [Function](Function "Function")
* [SQS to SQF conversion](SQS_to_SQF_conversion "SQS to SQF conversion")

Consider the following resources for more general learning:

* [6thSense.eu Editing Guide](6thSense.eu_EG "6thSense.eu/EG")
* *Fockers Arma 3 Scripting Guide* (dead link)
* *Mr-Murray's Armed Assault Editing Guide - Deluxe Edition* (dead link)
* [Excellent German SQF tutorial (YouTube)](https://youtu.be/WmEBN-RbK44)

Retrieved from "<https://community.bistudio.com/wiki?title=Introduction_to_Arma_Scripting&oldid=371144>"

[Categories](offline_stub "Special:Categories"):

* [To-do](offline_stub "Category:To-do")
* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")