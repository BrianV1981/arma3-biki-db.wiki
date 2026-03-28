From Bohemia Interactive Community

Category: [Magic Types](offline_stub "Category:Magic Types")

A [variable](Variables "Variables") of type **Void** is an **undefined variable**.

## Undefining Variables

[nil](nil "nil") can be used to undefine variables.

myVar [=](a___b) 1;
// ...
myVar [=](a___b) <nil>;
// myVar is undefined

## String Representation

The [String](String "String") representation of an undefined variable depends on its [inferred type](#Type_Inference):

| [Data Type](Data_Types "Data Types") | [String](String "String") |
| --- | --- |
| [Anything](Anything "Anything") | [scalar bool array string 0xfcffffef](scalar_bool_array_string_0xfcffffef "scalar bool array string 0xfcffffef") (OFP)  [scalar bool array string 0xe0ffffef](scalar_bool_array_string_0xe0ffffef "scalar bool array string 0xe0ffffef") (ArmA) |
| [Nothing](Nothing "Nothing") | scalar bool array string nothing 0xfcffffef |
| [Number](Number "Number") | scalar |
| [Boolean](Boolean "Boolean") | bool |
| [Array](Array "Array") | array |

## Comparisons

No comparison with any variables will work.

**Example:**

// error
<if> (undefinedVar [==](a____b) definedVar) <then> { /* ... */ };

// error
<if> (undefinedVar [==](a____b) undefinedVar) <then> { /* ... */ };

## Detect an Undefined Variable

The [isNil](isNil "isNil") command, introduced in Armed Assault, allows to detect if a variable exists or not:

HelloThere [=](a___b) 42;
<isNil> "HelloThere"; // false
HelloThere [=](a___b) <nil>;
<isNil> "HelloThere"; // true

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")

### isNil Workaround 1

[SQS Syntax](SQS_Syntax "SQS Syntax"):

_nil [=](a___b) <format> ["%1", _undefinedVariable]
[?](SQS_Syntax#Conditional) (<format> ["%1", variableToTest] [==](a____b) _nil) [:](SQS_Syntax#Conditional) <hint> "variableToTest is nil"

[SQF Syntax](SQF_Syntax "SQF Syntax"):

_nil [=](a___b) <format> ["%1", _undefinedVariable];
<if> (<format> ["%1", variableToTest] [==](a____b) _nil) <then> { <hint> "variableToTest is nil" };

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")

### isNil Workaround 2

🕖

This information is **obsolete** as of Armed Assault. Reason: Armed Assault introduced [isNil](isNil "isNil"), and Arma 2 forbade undefined variables usage in script - see [ArmA: Editing - Forward Compatibility](ArmA__Editing#Forward_Compatibility "ArmA: Editing").

The alternative way to check if a variable is undefined before [isNil](isNil "isNil") existence is that it silently fails any expression evaluations on it:

defined [=](a___b) <false>;
<if> (var [==](a____b) var) <then>
{
defined [=](a___b) <true>;
};
<if> (var [!=](a____b) var) <then>
{
defined [=](a___b) <true>;
};
<if> ([!](__a)defined) <then>
{
// we know var is undefined here
};

## Type Inference

Suppose the variable **a** is undefined, and we set the variable **b** like so:

b [=](a___b) a [+](_) [];

The inferred type of b is now array - since b was the product result of an array [add](_ "+") operation with a definite array ([]) and an unknown type (a)

**b**'s string representation will now be "array", and b wil be considered an undefined array.

Retrieved from "<https://community.bistudio.com/wiki?title=Void&oldid=330443>"

[Category](offline_stub "Special:Categories"):

* [Magic Types](offline_stub "Category:Magic Types")