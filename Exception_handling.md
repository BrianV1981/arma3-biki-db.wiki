From Bohemia Interactive Community

Categories: [Scripting Topics](offline_stub "Category:Scripting Topics")[Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

Armed Assault introduced exception handling through the [try](try "try"), [catch](catch "catch") and [throw](throw "throw") scripting commands, allowing scripts to create and react to exceptions.

Standard structure:

<try> // code block that can throw exception
{
<if> (_name [==](a____b) "") <then> { <throw> "no name"; }; // this exits the [try](try "try") block and enters the [catch](catch "catch") block below
<if> (_name [==](a____b) "") <throw> "no name"; // since Arma 3 v1.54
<titleText> [<format> ["Good morning, Captain %1.", _name], "PLAIN DOWN"];
}
<catch> // code block that processes an exception
{
<if> ([_exception](Magic_Variables#exception) [==](a____b) "no name") <then>
{
<hint> "Name was not entered";
<titleText> ["Good morning, anonymous Captain.", "PLAIN DOWN"];
};
};

⚠

Real Virtuality scripting commands do **not** create SQF exceptions by themselves if they encounter an illegal situation,

they throw a ***compilation*** exception that cannot be caught by this try-catch structure explained here.

The following would therefore **not** create a catchable exception:

_divider [=](a___b) 0;
<try> { a [=](a___b) 1 [/](a___b) _divider; } // SQF error happens here already
<catch> { <hint> "illegal operation"; }; // useless

The proper way:

_divider [=](a___b) 0;
<try> { <if> (_divider [==](a____b) 0) <then> { <throw> "div0"; }; a [=](a___b) 1 [/](a___b) _divider; }
<catch> { <hint> "illegal operation"; };

Retrieved from "<https://community.bistudio.com/wiki?title=Exception_handling&oldid=377910>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Topics](offline_stub "Category:Scripting Topics")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")