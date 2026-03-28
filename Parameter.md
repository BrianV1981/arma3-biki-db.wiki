From Bohemia Interactive Community

Category: [Syntax](offline_stub "Category:Syntax")

A **parameter** is a value that *was passed* to the actual [script](Script_File "Script File"). All parameters are accessible over the array _this.

**Example:**

[5, "text"] <execVM> "script.sqf"

script.sqf

<params> ["_number","_string"];

_number and _string are considered the parameters of the script, and are filled with the values that were provided in the array. _number now contains the value **5**, while _string now contains the value **string**.

## See also

* [params](params "params")
* [param](param "param")
* [select](select "select")
* [Argument](Argument "Argument")

Retrieved from "<https://community.bistudio.com/wiki?title=Parameter&oldid=329120>"

[Category](offline_stub "Special:Categories"):

* [Syntax](offline_stub "Category:Syntax")