From Bohemia Interactive Community

Categories: [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")[Arma 3: Troubleshooting](offline_stub "Category:Arma 3: Troubleshooting")[Startup Parameters](offline_stub "Category:Startup Parameters")[Scripting Topics](offline_stub "Category:Scripting Topics")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Arma 3 now has an additional debug mode that can be enabled with the [-debug startup parameter](Arma_3__Startup_Parameters "Arma 3: Startup Parameters").
Enabling it causes the game engine to be more verbose with its logging, providing additional contextual information for some information, and logging information that it otherwise would not.

### Additional context

When in debug mode, many errors will provide additional context around where the error occurred. This will happen for script, [Stringtable.xml](Stringtable.xml "Stringtable.xml") and [Description.ext](Description.ext "Description.ext") errors, as well as in other areas. For example in scripts, this is the full stack trace showing error origin:

```
18:01:30 Attempt to override final function - ace_captives_fnc_doapplyhandcuffs
18:01:30  ➥ Context:     [] L582 (A3\functions_f\initFunctions.sqf)
    [] L609 (A3\functions_f\initFunctions.sqf)
    [] L608 (A3\functions_f\initFunctions.sqf)
    [] L603 (A3\functions_f\initFunctions.sqf)
    [] L605 (A3\functions_f\initFunctions.sqf)
    [] L5 (z\gf_scripts\addons\gf_scripts\functions\fn_postInit.sqf)
    [] L3 (z\gf_scripts\addons\gf_scripts\functions\fn_logHandcuffs.sqf)
    [] L4 (z\gf_scripts\addons\gf_scripts\functions\fn_logHandcuffs.sqf)
    [] L13 (z\gf_scripts\addons\gf_scripts\functions\fn_logHandcuffs.sqf)
```

### Additional errors

Debug mode also unlocks additional errors that are hidden during normal execution.
An example of it, coming in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08"), is a check on [getVariable](getVariable "getVariable") that logs if it is called on a null object.

ⓘ

See [Arma 3: Error Messages](Arma_3__Error_Messages "Arma 3: Error Messages").

### A3_DEBUG Preprocessor Macros

When Arma 3 is in debug mode, an additional preprocessor macro is set that can be used by developers to change functionality when this mode.

ⓘ

See [PreProcessor Commands - A3_DEBUG](PreProcessor_Commands#A3_DEBUG "PreProcessor Commands").

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Debug_Mode&oldid=377924>"

[Categories](offline_stub "Special:Categories"):

* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: Troubleshooting](offline_stub "Category:Arma 3: Troubleshooting")
* [Startup Parameters](offline_stub "Category:Startup Parameters")
* [Scripting Topics](offline_stub "Category:Scripting Topics")