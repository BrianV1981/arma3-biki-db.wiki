From Bohemia Interactive Community

(Redirected from [expression](index "expression"))  

Category: [Syntax](offline_stub "Category:Syntax")

An **expression** is a piece of code that returns a value.

## Expression Types

An expression can be:

* [variable](Variables "Variables")
* [operation](Operators "Operators")
* [scripting command](offline_stub "Category:Scripting Commands")
* [control structure](Control_Structures "Control Structures")

### Variable

An expression can be a simple [variable](Variables "Variables") ([identifier](identifier "identifier")):

**Examples:**

_myVariable
globalVariable

### Operation

An expression can be an [operation](Operators "Operators") including its [operands](Operand "Operand").

**Examples:**

5 [*](a___b) 6
a [%](a___b) 2
b [*](a___b) c

### Scripting Command

An expression can be a scripting command returning a value including its [arguments](Argument "Argument").

**Examples:**

<count> myArray
<position> unit1

### Control Structure

An expression can be a [control structure](Control_Structures "Control Structures") returning a value.

**Examples:**

; returns myValueA or myValueB
<if> (myCondition) <then> { myValueA } <else> { myValueB }

Retrieved from "<https://community.bistudio.com/wiki?title=Expression&oldid=337051>"

[Category](offline_stub "Special:Categories"):

* [Syntax](offline_stub "Category:Syntax")