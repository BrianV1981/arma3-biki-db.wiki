From Bohemia Interactive Community

Category: [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")

This error occurs when the type of data an operator is expecting does not match.

**Compatibility:**

Version **1.96**

**Example:**

_myString [=](a___b) "The meaning of life is " [+](_) 42; // error
_myString [=](a___b) "The meaning of life is " [+](_) <str> 42; // OK
_myString [=](a___b) "The meaning of life is " [+](_) <format> ["%1", 42]; // OK - OFP

Retrieved from "<https://community.bistudio.com/wiki?title=Error_Generic_Error_in_Expression&oldid=363360>"

[Category](offline_stub "Special:Categories"):

* [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")