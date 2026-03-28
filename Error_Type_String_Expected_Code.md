From Bohemia Interactive Community

Category: [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")

This error occurs when there is a syntax error contained inside a block of code that makes up part of another statement.
The error will be identified as being part of the original statement, not on the specific line where it actually occurs.
For instance, if there is a syntax error inside an [if](if "if") statement's "[then](then "then")" or "[else](else "else")" block, the error will be identified in front of the "[then](then "then")"/"[else](else "else")" keyword.

**Compatibility:**

Version Unknown

**Example:**

<if> (_USD [+](_) _EUR [==](a____b) 0) <then>
{
<hint> "Your wallet is empty.";
}
<else> // the missing semicolon error below is reported to be *before* this [else](else "else") keyword
{
_output [=](a___b) "Your wallet contains:";
<if> (_USD [>](a_greater_b) 0) <then>
{
_output [=](a___b) _output [+](_) <format>["\n- %1 USD", _USD];
} // <-- missing semicolon
<if> (_EUR [>](a_greater_b) 0) <then>
{
_output [=](a___b) _output [+](_) <format>["\n- %1 EUR", _EUR];
} // <-- missing semicolon
<hint> _output;
};

The missing semicolons on the if statements within the else block will be reported being before the "else" command as "Type String, Expected Code".

**See Also:**

* [When an error makes no sense](When_an_error_makes_no_sense "When an error makes no sense")
* [Error Type Something Expected Nothing](Error_Type_Something_Expected_Nothing "Error Type Something Expected Nothing")

Retrieved from "<https://community.bistudio.com/wiki?title=Error_Type_String_Expected_Code&oldid=377941>"

[Category](offline_stub "Special:Categories"):

* [Common Scripting Errors](offline_stub "Category:Common Scripting Errors")