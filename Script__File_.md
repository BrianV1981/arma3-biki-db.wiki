From Bohemia Interactive Community

(Redirected from [Script (File)](index "Script (File)"))  

Category: [Scripting Topics](offline_stub "Category:Scripting Topics")

A script file is multiple commands and arguments defining wanted behaviour from the game, all grouped together in a textfile. This code does a specific task handled by the game engine. The common extensions for Arma scripts are **.sqf** and **.sqs**, depending on the used syntax: [SQF](SQF_Syntax "SQF Syntax") or (deprecated) [SQS Syntax](SQS_Syntax "SQS Syntax").

ⓘ

See [Community Tools - Code Edition](offline_stub "Category:Community Tools") for recommended text editors.

## Syntax

In [Operation Flashpoint](offline_stub "Category:Operation Flashpoint"), scripts are limited to [SQS Syntax](SQS_Syntax "SQS Syntax").

* See [exec](exec "exec")

The already existing (since Operation Flashpoint v1.85) [SQF Syntax](SQF_Syntax "SQF Syntax") was introduced for scripts in [Armed Assault](offline_stub "Category:ArmA: Armed Assault"). [SQS Syntax](SQS_Syntax "SQS Syntax") is still usable but is considered deprecated since.

* See [execVM](execVM "execVM"), [spawn](spawn "spawn")

[![](/wikidata/images/a/a9/Script_Execution.png)](offline_stub)

Script Execution Diagram  
**Executing Instance:** script, [function](Function "Function") or game engine

## Execution

Scripts can be executed from several points in the game:

* Other scripts
* Other [functions](Function "Function")
* Init fields and (de)activation triggers in the [Mission Editor](Mission_Editor "Mission Editor")
* [Event Handlers](offline_stub "Category:Event Handlers") in addon config files

The commands to execute scripts are:

exec
:   [exec](exec "exec") starts a thread for a script in [SQS Syntax](SQS_Syntax "SQS Syntax").

execVM
:   [execVM](execVM "execVM") [preprocesses](preprocessFileLineNumbers "preprocessFileLineNumbers") and [compiles](compile "compile") a [SQF Syntax](SQF_Syntax "SQF Syntax") script file and starts a thread for it.

call
:   [call](call "call") adds provided [Code](Code "Code") to the stack and wait for it to execute, then returns the code's last returned value.

spawn
:   [spawn](spawn "spawn") starts a thread for provided [Code](Code "Code").

ⓘ

* [execVM](execVM "execVM") is almost like using [] <spawn> <compile> <preprocessFile>.
* [spawn](spawn "spawn") and [execVM](execVM "execVM") both add the thread to the [Scheduler](Scheduler "Scheduler") and provide a [script handle](Script_Handle "Script Handle") which allows you to check if the spawned script is done (using [scriptDone](scriptDone "scriptDone")).

## See also

* [Functions](Function "Function")
* [Syntax](offline_stub "Category:Syntax")
  + [SQF Syntax](SQF_Syntax "SQF Syntax")
  + [SQS Syntax](SQS_Syntax "SQS Syntax")
* [Statement](Statement "Statement")

Retrieved from "<https://community.bistudio.com/wiki?title=Script_File&oldid=364510>"

[Category](offline_stub "Special:Categories"):

* [Scripting Topics](offline_stub "Category:Scripting Topics")