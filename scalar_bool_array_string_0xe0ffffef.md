From Bohemia Interactive Community

Category: [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")

If variables don't exist, their value as string is generally a "scalar bool array string 0xe0ffffef" error.

**Compatibility:**

Version [ArmA: Armed Assault](offline_stub "Category:ArmA: Armed Assault") **1.00**

[![Operation Flashpoint](/wikidata/images/thumb/0/04/Logo_A0.png/48px-Logo_A0.png)](offline_stub "Operation Flashpoint")

For [Operation Flashpoint](offline_stub "Category:Operation Flashpoint") version, see [scalar bool array string 0xfcffffef](scalar_bool_array_string_0xfcffffef "scalar bool array string 0xfcffffef").

**Examples:**

<hint> <format> ["%1", undefined_variable]

<hint> (<if> (<format> ["%1", undefined_variable] [==](a____b) "scalar bool array string 0xe0ffffef") <then> { "Variable undefined" } <else> { "Variable already defined" })

Retrieved from "<https://community.bistudio.com/wiki?title=scalar_bool_array_string_0xe0ffffef&oldid=328752>"

[Category](offline_stub "Special:Categories"):

* [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")