From Bohemia Interactive Community

Category: [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")

If variables don't exist, their value as string is generally a "scalar bool array string 0xfcffffef" error.

**Compatibility:**

Version [Operation Flashpoint](offline_stub "Category:Operation Flashpoint") **1.96**

[![Armed Assault](/wikidata/images/thumb/e/ef/Logo_A1_black.png/48px-Logo_A1_black.png)](offline_stub "Armed Assault")

For [ArmA: Armed Assault](offline_stub "Category:ArmA: Armed Assault") version, see [scalar bool array string 0xe0ffffef](scalar_bool_array_string_0xe0ffffef "scalar bool array string 0xe0ffffef").

**Examples:**

<hint> <format> ["%1", undefined_variable]

<hint> (<if> (<format> ["%1", undefined_variable] [==](a____b) "scalar bool array string 0xfcffffef") <then> { "Variable undefined" } <else> { "Variable already defined" })

Retrieved from "<https://community.bistudio.com/wiki?title=scalar_bool_array_string_0xfcffffef&oldid=328751>"

[Category](offline_stub "Special:Categories"):

* [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")