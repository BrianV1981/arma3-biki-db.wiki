From Bohemia Interactive Community

Category: [Syntax](offline_stub "Category:Syntax")

**Operators** are the base commands each programming language is built on. They provide ability to perform basic mathematical and logical operations.

## Requirements

To understand this article, you should read the following articles:

* [Variables](Variables "Variables")

## Terms

Operand
:   An [operand](Operand "Operand") is any value given to an operator.

Expression
:   An expression is basically any code that returns a value. Read [expression](Expression "Expression") for more information.

Unary Operator
:   An unary operator is an operator that requires only one operand.
:   Unary operation:
:   `operator expression`

Binary Operator
:   A binary operator is an operator that requires two operands.
:   Binary operation:
:   `expression operator expression`

## Operators

### Assignment Operators

Assignment operators are used to assign values to a [variable](Variables "Variables"). OFP's scripting language provides only one assignment operator.

**Assignment:**

```
identifier = expression
```

**Example 1:**

a [=](a___b) b

You might think that this operator compares a and b, but that is not the case. = simply sets the left value to be the right one. Other assignment operators like +=, -= that can be found in other programming languages do not exist in [SQF](SQF_Syntax "SQF Syntax")/[SQS](SQS_Syntax "SQS Syntax").

**Example 2:**

a [=](a___b) b [*](a___b) c

### Arithmetic Operators

Remember arithmetic operations from school? These work just the same way.
All operands of arithmetic operations must be [Numbers](Number "Number"). Arithmetic operations always return a [Number](Number "Number").

Unary arithmetic operators (in order of precedence)

| Operator | Name | Example |
| --- | --- | --- |
| - | Negation | <->a |
| + | Duplication | [+](_)a |
| ( | Bracket | (expression) |

Binary arithmetic operators

| Operator | Name | Example |
| --- | --- | --- |
| + | Addition | a [+](_) b |
| - | Subtraction | a <-> b |
| * | Multiplication | a [*](a___b) b |
| / | Division | a [/](a___b) b |
| % | Modulo | a [%](a___b) b |
| mod | Modulo | a <mod> b |
| ^ | Raise to the power of | a [^](a___b) b |

ⓘ

See also [Math Commands](offline_stub "Category:Command Group: Math").

### Logical Operators

Logical operators evaluate [Boolean](Boolean "Boolean") values. All operands of logical operations are [Booleans](Boolean "Boolean").
A logical operation always returns a [Boolean](Boolean "Boolean").

Unary logical operators

| Operator | Name | Example |
| --- | --- | --- |
| ! | Not | [!](__a)a |
| not | Not | <not> a |

The Not-operator always returns the inverse [Boolean](Boolean "Boolean") value. If a [Boolean](Boolean "Boolean") a is true, !a returns false and vice versa.

Binary logical operators

| Operator | Name | Example |
| --- | --- | --- |
| && | And | a [&&](a____b) b |
| and | And | a <and> b |
| || | Or | a [||](a_or_b) b |
| or | Or | a <or> b |

* And only returns true if *both* operands are true
* Or returns true if *one or both* operands are true

There is no Xor, Nor and Nand operator. Those can be simulated using the basic operators though:

Combined logical operators

| Name | Combination |
| --- | --- |
| Xor | ((a [||](a_or_b) b) [&&](a____b) [!](__a)(a [&&](a____b) b)) |
| Nor | [!](__a)(a [||](a_or_b) b) |
| Nand | [!](__a)(a [&&](a____b) b) |

* Xor returns true if *exactly one* of both values is true
* Nor returns true if *none* of both values is true
* Nand returns true if *not both* values are true at the same time

### Comparison Operators

Comparison operators compare two values. Operands of comparisons may be of type [Number](Number "Number"), [Side](Side "Side"), [String](String "String"), [Object](Object "Object"), [Group](Group "Group"), [Structured Text](Structured_Text "Structured Text"), [Config](Config "Config"), [Display](Display "Display") or [Control](Control "Control") for == and !=, and [Number](Number "Number") for < > >= <=.
Comparisons always return a [Boolean](Boolean "Boolean"): true if the comparison matches, false if not.

Comparison operators

| Operator | Name | Example |
| --- | --- | --- |
| == | Equal | a [==](a____b) b |
| != | Not equal | a [!=](a____b) b |
| < | Less than | a [<](a_less_b) b |
| > | Greater than | a [>](a_greater_b) b |
| <= | Less or equal | a [<=](a_less__b) b |
| >= | Greater or equal | a [>=](a_greater__b) b |

ⓘ

| invalid before Arma 3 v2.00 | valid in all versions |
| --- | --- |
| a [==](a____b) <true> | a |
| a [==](a____b) <false> | [!](__a)a |

You could not compare [Boolean](Boolean "Boolean") values with [==](a____b "a == b") before **Arma 3 v2.00** (in Arma 3 before that, use [isEqualTo](isEqualTo "isEqualTo")).  
Comparing a [Boolean](Boolean "Boolean") value with [true](true "true") is the same as the value itself.  
Comparing a [Boolean](Boolean "Boolean") value with [false](false "false") is the same as the *inverse* value.

### Array Operators

The scripting language offers own operators to deal with arrays. All operands, of course, have to be of type [Array](Array "Array").
The return value of an array operation is an [Array](Array "Array").

Unary array operators

| Operator | Name | Example |
| --- | --- | --- |
| + | Copy | [+](_)myArray |

Normally arrays are assigned *by reference*. That means, if you assign array a to array b and change a afterwards, also b is changed. Use the copy operator to avoid this otherwise useful feature.

**Example 1:**

_arrayA [=](a___b) [1,2];
_arrayB [=](a___b) _arrayA;
_arrayA <set> [0,5];
// _arrayA => [5,2]
// _arrayB => [5,2]

**Example 2:**

_arrayA [=](a___b) [1,2];
_arrayB [=](a___b) [+](_)_arrayA;
_arrayA <set> [0,5];
// _arrayA => [5,2]
// _arrayB => [1,2]

Binary array operators

| Operator | Name | Example |
| --- | --- | --- |
| + | Concatenation | myArray1 [+](_) myArray2 |
| - | Removal | myArray1 <-> myArray2 |

* + adds the second operand on the end of the first operand
* - removes all elements of the second operand from the first operand

**Example 1:**

_arrayA [=](a___b) [1,2];
_arrayB [=](a___b) [3,2,4];
_arrayC [=](a___b) _arrayA [+](_) _arrayB;
// _arrayC => [1,2,3,2,4]

**Example 2:**

_arrayA [=](a___b) [1,2,3,2,4];
_arrayB [=](a___b) [2,3];
_arrayC [=](a___b) _arrayA <-> _arrayB;
// _arrayC => [1,4]

### String Operators

The scripting language offers one single string operator to concatenate strings. Both operands must be [Strings](String "String").
The return value of a string operation is a [String](String "String").

Binary string operators

| Operator | Name | Example |
| --- | --- | --- |
| + | Concatenation | myString1 [+](_) myString2 |

* + adds the second operand on the end of the first operand

**Example:**

_stringA [=](a___b) "Hello ";
_stringB [=](a___b) "World!";
_stringC [=](a___b) _stringA [+](_) _stringB;
// _stringC => "Hello World!"

### Config Operators

Config operators

| Operator | Name | Example |
| --- | --- | --- |
| += | Append Array | ``` myProperty[] += {element_1, element_2}; ``` |

**Example:**

```
class B_Soldier_F;
class MySoldier: B_Soldier_F
{
	RespawnItems[] += {"FirstAidKit"}; //Adds additional FAK
};

/*
	Original RespawnItems[] array in config viewer:
	RespawnItems[] = {"FirstAidKit"};

	Modified RespawnItems[] array in config viewer:
	RespawnItems[] = {"FirstAidKit","FirstAidKit"};
*/
```

## Order of Precedence

Order of operations, also called operator precedence, is a set of rules specifying which procedures should be performed first in a mathematical expression.

### Precedence Overview

ⓘ

* Highest precedence means highest priority
* Associativity is (then) done from left to right, for example 3 [+](_) 5 [+](_) 8 will be processed as ((3 [+](_) 5) [+](_) 8)

| Precedence | Type of Operator | Examples |
| --- | --- | --- |
| 11 | Nular operators (commands with no arguments):   * commandName | * [Variables](Variables "Variables") * Values * () / [] / {} / "" / '' -enclosed expressions |
| 10 | Unary operators (commands with 1 argument):   * commandName a | * [+a](_ "+") * [-a](- "-") * [+array](_ "+") * [! b](__a "! a") * [not b](not "not") |
| 9 | Hash-select operator | * [array # index](a_hash_b "a hash b") |
| 8 | Power operator | * [a ^ b](a___b "a ^ b") |
| 7 | * [Number](Number "Number") multiplication, division and remainder * [atan2](atan2 "atan2") * [Config](Config "Config") access ([/](a___b "a / b")) | * [a * b](a___b "a * b") * [a / b](a___b "a / b") * [a % b](a___b "a % b") * [a mod b](mod "mod") * [a / b](a___b "a / b") * [a atan2 b](atan2 "atan2") |
| 6 | * [Number](Number "Number") addition and subtraction * [Array](Array "Array") addition and subtraction * [String](String "String") addition * [min](min "min") and [max](max "max") commands | * [a + b](_ "+") * [a - b](- "-") * [arr1 + arr2](_ "+") * [arr1 - arr2](- "-") * [str1 + str2](_ "+") * [a min b](min "min") * [a max b](max "max") |
| 5 | * [else](else "else") ([if](if "if")-[then](then "then")-[else](else "else") structure) | N/A |
| 4 | Binary operators (commands with 2 arguments):   * a commandName b | * [setDir](setDir "setDir") * [switch colon (:)](a___b "a : b") |
| 3 | * [==](a____b "a == b") and [!=](a____b "a != b") comparisons * [Number](Number "Number") comparisons * [Config](Config "Config") access ([>>](config_greater_greater_name "config greater greater name")) | * [a == b](a____b "a == b") * [a != b](a____b "a != b") * [a > b](a_greater_b "a greater b") * [a < b](a_less_b "a less b") * [a >= b](a_greater__b "a greater= b") * [a <= b](a_less__b "a less= b")   * [config >> name](config_greater_greater_name "config greater greater name") |
| 2 | Logical [and](and "and") operator | * [&&](a____b "a && b") * [and](and "and") |
| 1 | Logical [or](or "or") operator | * [||](a_or_b "a or b") * [or](or "or") |

### Examples

| Input | Process | Comment |
| --- | --- | --- |
| 1 [+](_) 2 [*](a___b) 3 | 1 [+](_) (2 [*](a___b) 3) | result equals 7, and not 9 (see also [PEMDAS](https://en.wikipedia.org/wiki/Order_of_operations)) |
| <sleep> 10 [+](_) <random> 20 | (<sleep> 10) [+](_) <random> 20 | <sleep> 10 will return [Nothing](Nothing "Nothing"), then [+](_) <random> 20 will be calculated but not used.  <sleep> (10 [+](_) <random> 20) should be used instead |

## See Also

* [SQF Syntax](SQF_Syntax "SQF Syntax")
* [SQS Syntax](SQS_Syntax "SQS Syntax")

Retrieved from "<https://community.bistudio.com/wiki?title=Operators&oldid=363637>"

[Category](offline_stub "Special:Categories"):

* [Syntax](offline_stub "Category:Syntax")