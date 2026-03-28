From Bohemia Interactive Community

Category: [Syntax](offline_stub "Category:Syntax")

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

Retrieved from "<https://community.bistudio.com/wiki?title=Order_of_Precedence&oldid=376136>"

[Category](offline_stub "Special:Categories"):

* [Syntax](offline_stub "Category:Syntax")