From Bohemia Interactive Community

(Redirected from [Arma 3 CfgRemoteExec](index "Arma 3 CfgRemoteExec"))  

Categories: [Arma 3: Remote Execution](offline_stub "Category:Arma 3: Remote Execution")[Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

CfgRemoteExec defines rules for the remote execution of functions and commands. These rules only apply to clients. The server is not subject to any limitations, everything is enabled and allowed for it.

ⓘ

As usual, the more local config takes precedence: [Mission Description.ext](Description.ext "Description.ext") ([missionConfigFile](missionConfigFile "missionConfigFile")) > [Campaign Description.ext](Campaign_Description.ext "Campaign Description.ext") ([campaignConfigFile](campaignConfigFile "campaignConfigFile")) > Game / Mod Config ([configFile](configFile "configFile")).

If several definitions for CfgRemoteExec exist, the mode attribute will be overridden by the last parsed config and whitelisted functions and commands will be merged.

To allow for a mission's mod compatibility, see [Mission Compatibility With Mods](#Mission_Compatibility_With_Mods).

See [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution") for more information about remote execution.

## Format

```
class CfgRemoteExec
{
	class Functions
	{
		mode = 2;
		jip = 1;

		class BIS_fnc_someFunction
		{
			allowedTargets = 0;
			jip = 0;
		};
	};

	class Commands
	{
		mode = 1;

		class setDir
		{
			allowedTargets = 2;
			jip = 0;
		};
	};
};
```

In a `class CfgRemoteExec` block, two objects can be defined:

* Functions
  + children of this object are named like the [function](offline_stub "Category:Functions") they filter (e.g `class BIS_fnc_showSubtitle`)
* Commands
  + children of this object are named like the [command](offline_stub "Category:Scripting Commands") they filter (e.g `class setDir`)

Both main objects can be configured using the following values:

* mode - operation mode
  + 0 - remote execution is blocked
  + 1 - only whitelisted functions / commands are allowed
  + 2 - remote execution is fully allowed, ignoring the whitelist (default, because of backward compatibility)
* jip - [Join In Progress](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") settings
  + 0 - JIP flag can not be set
  + 1 - JIP flag can be set (default)

Their elements (functions, commands) can be configured with the following values:

* allowedTargets - which machine can be reached by it
  + 0 - can target all machines (default)
  + 1 - can only target clients, execution on the server is denied
  + 2 - can only target the server, execution on clients is denied
* jip - [Join In Progress](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") settings parent override
  + 0 - JIP flag can not be set
  + 1 - JIP flag can be set

## Safe Config

This config only allows required default game functions (see [Notes](#Notes)).

```
class CfgRemoteExec
{
	class Functions
	{
		mode = 1;	// whitelist only
		jip = 0;	// JIP flag not allowed

		class BIS_fnc_effectKilledAirDestruction	{ allowedTargets = 0; jip = 0; };
		class BIS_fnc_effectKilledSecondaries		{ allowedTargets = 0; jip = 0; };
		class BIS_fnc_fire							{ allowedTargets = 0; jip = 0; };
		class BIS_fnc_objectVar						{ allowedTargets = 0; jip = 0; };
		class BIS_fnc_setCustomSoundController		{ allowedTargets = 0; jip = 0; };

/*
		class BIS_fnc_debugConsoleExec				{ allowedTargets = 0; }; //Allow debug console (optional)
*/
	};
};
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

## Mission Compatibility With Mods

A mod can define its own CfgRemoteExec to allow its own functions. If a mission defines it too, the mission overrides all the existing settings.

To circumvent that, use [import](import__Config_ "import (Config)") in the mission's [Description.ext](Description.ext "Description.ext"):

```
import CfgRemoteExec as CfgRemoteExecMod;

class CfgRemoteExec : CfgRemoteExecMod
{
	// your settings
};
```

## initPlayerServer.sqf

If [execVM](execVM "execVM") is not whitelisted, [initPlayerServer.sqf](Event_Scripts "Event Scripts") will not be executed.
To have it functional without allowing [execVM](execVM "execVM"), use the following workaround through [CfgFunctions](Arma_3__Functions_Library "Arma 3: Functions Library"):

```
class CfgFunctions
{
	class TAG
	{
		class Category
		{
			class initPlayerServer { file = "initPlayerServer.sqf"; };
		};
	};
};
```

```
class CfgRemoteExec
{
	class Functions
	{
		mode = 1;
		class TAG_fnc_initPlayerServer { allowedTargets = 2; };
	};
};
```

Then execute it from [init.sqf](Event_Scripts "Event Scripts"):

<if> (<hasInterface>) <then>
{
[] <spawn> {
<waitUntil> {[!](__a)<isNull> <player>};
[<player>, <didJIP>] <remoteExec> ["TAG_fnc_initPlayerServer", 2];
};
};

## Default Config

ⓘ

The default CfgRemoteExec in the game's main config uses an outdated format and is left for backward compatibility only (it was used directly by [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP")). The Client and Server classes are obsolete now. The new [Remote Execution Framework](Arma_3__Remote_Execution#Remote_Execution_Framework "Arma 3: Remote Execution") ignores it (by default, all functions and commands are allowed).

This is the default [config.cpp](config.cpp "config.cpp") entry (obsolete):
Show text

```
class CfgRemoteExec
{
	class Server
	{
		class Functions
		{
			mode = 2;
		};
		class Commands
		{
			mode = 2;
		};
	};
	class Client
	{
		class Functions
		{
			mode = 2;
		};
		class Commands
		{
			mode = 2;
		};
	};
};
```

## Notes

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Jan 02, 2016 - 05:28 (UTC)
:   * As [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") now uses [remoteExec](remoteExec "remoteExec"), there are some functions spontaneously called by the game core that require whitelisting in order to work if class Functions is set to mode = 1:

      ```
      class BIS_fnc_effectKilledAirDestruction {};
      class BIS_fnc_effectKilledSecondaries {};
      class BIS_fnc_fire {};
      class BIS_fnc_objectVar {};
      class BIS_fnc_setCustomSoundController {};
      ```
    * For [initPlayerServer.sqf](Event_Scripts "Event Scripts") to work, [BIS_fnc_execVM](BIS_fnc_execVM "BIS fnc execVM") would need to be whitelisted, but that should be avoided at all costs, as it allows hackers to bypass the whitelist. Use [this method](https://www.reddit.com/r/armadev/comments/8fkitd/initplayerserversqf_therefore_initplayerserversqf/dy5k5pf/) instead.
    * For the debug console to be able to execute anything (even locally), [BIS_fnc_debugConsoleExec](BIS_fnc_debugConsoleExec "BIS fnc debugConsoleExec") must be whitelisted. This function only works when its [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner") is [admin](admin "admin"), so it is safe to whitelist for everyone.
    * [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall") are filtered by BattlEye's remoteexec.txt, the string analyzed by BE is formatted the same way as the following example's output:

      <format> ["%1 %2", functionName, <str> arguments]

      The following remoteexec.txt exclusion can be used to safely allow all whitelisted *_fnc_* functions taking an array as parameter to go through:

      [!=](a____b)"\w+?_fnc_\w+? \[[\S\s]*\]"

      Any attempt to exploit this exclusion using other RE methods like [createUnit](createUnit "createUnit") will run into "Error Missing ;" without any malicious code being executed. Mod makers should refrain from remote-executing raw commands from clients, as they require individual exclusions, and instead use *_fnc_* functions taking an array as parameter, which are covered by the above exclusion.

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_CfgRemoteExec&oldid=369492>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Remote Execution](offline_stub "Category:Arma 3: Remote Execution")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")