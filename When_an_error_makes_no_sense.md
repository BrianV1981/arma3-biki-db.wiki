From Bohemia Interactive Community

Category: [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")

Sometimes, the displayed error will not appear to be correct. The error parser will point you to a line of code which is correct, yet it will tell you that some strange error exists at that point.

In this case, the problem usually lies **beneath** that point in the code.
Usually the source of the error is actually a **missing parenthesis, bracket, curly brace, etc.**
Usually the error message says that it encountered a string where it expected code.

**Compatibility:**

This only applies to [SQF Syntax](SQF_Syntax "SQF Syntax") scripts, not [SQS](SQS_Syntax "SQS Syntax") scripts.

**Example:**

<for> "_i" <from> 0 <to> 1 <do>
{
_str [=](a___b) <format> ["mystring", _i;
};

In this example, the error will be shown to originate just to the left of the word "do".
However, the error is actually caused by a line in the code beneath the do statement
(such an error would be difficult to spot if it were many more lines down in the code).

Retrieved from "<https://community.bistudio.com/wiki?title=When_an_error_makes_no_sense&oldid=376119>"

[Category](offline_stub "Special:Categories"):

* [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")