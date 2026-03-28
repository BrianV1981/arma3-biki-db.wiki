From Bohemia Interactive Community

(Redirected from [Mission Editor: Debug Console (Arma 3)](index "Mission Editor: Debug Console (Arma 3)"))  

Categories: [2D Editor](offline_stub "Category:2D Editor")[Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Introduced with Arma 3 version 0.54](offline_stub "Category:Introduced with Arma 3 version 0.54")

[![](/wikidata/images/thumb/8/86/A3_console_mission.jpg/300px-A3_console_mission.jpg)](offline_stub)

Debug Console in pause menu

[![](/wikidata/images/thumb/8/83/A3_console_editor.jpg/300px-A3_console_editor.jpg)](offline_stub)

Debug Console in editor

[![](/wikidata/images/thumb/e/e1/debug_console_history.jpg/300px-debug_console_history.jpg)](offline_stub)

Debug Console History (10 slots accessible via `↟ PgUp` and `↡ PgDown`)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.54") [0.54](offline_stub "Category:Introduced with Arma 3 version 0.54")

The **Debug Console** is an editing tool that provides scenario designers with the ability to observe variables and to execute code on the fly.

## Access

While playing a mission from the editor, the console is immediately available in pause menu.
In the old [2D Editor](2D_Editor "2D Editor") map screen, you can open it by clicking the "Debug Console" button or with `Ctrl` + `D`.
In Eden editor it is available under Tools > Debug Console.  
  
In multiplayer the debug console is available by default only when MP preview is started from [Eden Editor](offline_stub "Category:Eden Editor"), and is only available to the host who started it.
In all other cases debug console needs to be explicitly enabled with either editor attribute or *enableDebugConsole* param (see below).
It is worth noting that when debug console is configured for admin access, it is only available for [logged in](Arma_3__Server_Config_File#Logged_In_Admin "Arma 3: Server Config File") admin, [voted in](Arma_3__Server_Config_File#Voted_In_Admin "Arma 3: Server Config File") admin is treated just like any other user in this respect.

## Configuration

The console is automatically available in missions running from editor.
If mission designer wishes to enable it elsewhere, he can achieve it in one of the three ways:

* Using mission config param. You can add *"\a3\functions_f\Params\paramDebugConsole.hpp"* [mission parameter](Mission_Parameters "Mission Parameters"), where server host / admin can choose whether or not he'll allow debug console.
* Using following [Description.ext](Description.ext "Description.ext") param, for example:

  ```
  enableDebugConsole = 1;
  ```

  Possible values:
  + 0 - Default behavior, available only in editor
  + 1 - Available in SP and for hosts / logged in admins in MP
  + 2 - Available for everyone
* Using Eden attribute Debug Console, available in Attributes > General > States > Debug Console
* Using global/mod config param, for example:

  ```
  enableDebugConsole = 2;
  ```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")

### Whitelisting Multiple Users

It is possible to let more than one person access debug console in Multiplayer.
This is done by defining enableDebugConsole param as [Array](Array "Array") and adding UIDs of whitelisted users to this array, for example:

```
enableDebugConsole[] = { "81273982178973213", "3749832749732749", "7492374983274234" };
```

All users with UIDs matching the added UIDs will be able to access debug console in Multiplayer.
Additionally, server host will also be able to use debug console, as well as any logged in admin on dedicated server.

### Mod support

Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72") it is possible to configure debug console availability with a mod param enableDebugConsole.
This param is checked if no debug console option is set in the mission.
If a server admin would like to make debug console available for a group of trusted people, he can create a custom mod, for example with `enableDebugConsole = 2;` then sign it and distribute it amongst trusted people.
This way anyone who has this custom mod signed with correct signature, will be able to connect to the server and use debug console.
Array of UIDs is also supported here.

To whitelist (multiple) users with a mod, if *enableDebugConsole* has already been defined, use the delete keyword:

```
delete enableDebugConsole;
enableDebugConsole[] = { "81273982178973213" };
```

### Order of Precedence

1. [Mission param](Mission_Parameters "Mission Parameters") is checked. If it is not defined then...
2. [description.ext](Description.ext "Description.ext") param enableDebugConsole is checked. If is not defined then...
3. [Eden](offline_stub "Category:Eden Editor") attribute option is checked. If not defined then...
4. Global/mod param enableDebugConsole is checked.

### BattlEye Filters

Debug Console uses [Remote Execution](Remote_Execution "Remote Execution"). If you wish to exclude Debug Console execution from BE Filters, add this to your remoteexec.txt

```
!="BIS_fnc_debugConsoleExec \[[0-2],\{.*\}\]"
```

## Features

ⓘ

You can clear large amounts of text from the expression field or a watch field by selecting the field and pressing `Ctrl` + `A` and then `Del`.

### Expression field

* The expression is saved when the debug console is closed and restored again upon return.
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.74") [1.74](offline_stub "Category:Introduced with Arma 3 version 1.74") Comments with // are supported (use `⇧ Shift` + `Return ↵` to start a new line).
* The expression can be executed in the [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler") using the following buttons:
  + Local - execute on player's computer using [remoteExec](remoteExec "remoteExec") to [call](call "call") the given code.
  + Global - execute on all computers using [remoteExec](remoteExec "remoteExec") to [call](call "call") the given code. Only enabled in MP.
  + Server - execute only on the server using [remoteExec](remoteExec "remoteExec") to [call](call "call") the given code. Only enabled in MP.
  + Performance Test - See: [diag_codePerformance](diag_codePerformance "diag codePerformance")

### 4x Watch field

* The expression is saved when the debug console is closed and restored again upon return.
* When the code is taking too long to evaluate (>0.003s), the background turns orange and the value is not saved.
* Watch field execution is paused when the user edits the watch expression and resumed on change of focus or when pressing `Return ↵`.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.74") [1.74](offline_stub "Category:Introduced with Arma 3 version 1.74")

### Execution result field

[![](/wikidata/images/thumb/8/88/Arma3_Debug_ExecutionResult.jpg/300px-Arma3_Debug_ExecutionResult.jpg)](offline_stub)

Execution result field

* The execution result field shows result of local execution of the expression code.
* In MP the execution result field shows remote result for server execution.

### Expression History

The debug console will keep track of the last ten expressions which were executed.
One can use `↟ PgUp` and `↡ PgDown` to cycle through them.

### Buttons

All of the following buttons close the pause menu and open another window.

* [Spectator Camera](Spectator_Mode "Spectator Mode")
* [Arma 3: Splendid Camera](Arma_3__Splendid_Camera "Arma 3: Splendid Camera")
* [Functions Viewer](Arma_3__Functions_Viewer "Arma 3: Functions Viewer")
* [Config Viewer](Arma_3__Splendid_Config_Viewer "Arma 3: Splendid Config Viewer")
* [Animation Viewer](Arma_3__Splendid_Animation_Viewer "Arma 3: Splendid Animation Viewer")
* [User Interface Editor](User_Interface_Editor "User Interface Editor")

### Profile Saving

The debug console automatically saves each field as you go, even after game restart.
These can also be access using [profileNamespace](profileNamespace "profileNamespace") [getVariable](getVariable "getVariable") with the following code:

* **Expression Field**

  <profileNamespace> <getVariable> "rscdebugconsole_expression";
* **4x Watch Field**

  <profileNamespace> <getVariable> "rscdebugconsole_watch1";
  <profileNamespace> <getVariable> "rscdebugconsole_watch2";
  <profileNamespace> <getVariable> "rscdebugconsole_watch3";
  <profileNamespace> <getVariable> "rscdebugconsole_watch4";

Using the same variables you can also clear or change the fields.

## Utilities

In order to access [Arma 3: Utilities](Arma_3__Utilities "Arma 3: Utilities") from debug console, type utils in the debug console and press local exec.
To go directly to the utility of your choice use utils n, where n is the number of the utility in the list.
For example utils 2 will take you to config browser.

## See Also

* [Debugging Techniques](Debugging_Techniques "Debugging Techniques")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Debug_Console&oldid=377942>"

[Categories](offline_stub "Special:Categories"):

* [2D Editor](offline_stub "Category:2D Editor")
* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Introduced with Arma 3 version 0.54](offline_stub "Category:Introduced with Arma 3 version 0.54")