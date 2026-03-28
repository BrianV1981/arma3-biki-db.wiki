From Bohemia Interactive Community

Category: [Syntax](offline_stub "Category:Syntax")

**Control Structures** are [statements](Statement "Statement") which are used to control execution flow in the scripts. They are sequences of scripting code which help to control complex procedures. You can use control structures to define code which is only executed under certain conditions or repeated for a couple of times.

***Note for advanced readers:** in the [Virtual Reality](Virtual_Reality "Virtual Reality") scripting language control structures are normal scripting commands, with no special handling compared to other commands. This is different from most imperative programming languages (like C), where control statements are implemented in the core language grammar. The "controlling" done by them is implemented by accepting [code](Code "Code") as an argument. The complex control structures like "[while](while "while") ... [do](do "do") ..." are implemented using helper types, like [While Type](While_Type "While Type").*

## Requirements

To fully understand this article you should read the following articles:

* [Introduction to Arma Scripting](Introduction_to_Arma_Scripting "Introduction to Arma Scripting")
* [Variables](Variables "Variables")
* [Operators](Operators "Operators")

## Conditional Structures

**Conditional structures** help to define code which is only executed under certain circumstances. Often you will write code that depends on the game state, on other code or other conditions.

### [if](if "if")-Statement

The if-statement defines code that is only executed **if** a certain condition is met. The syntax of it looks like that:

```
if (CONDITION) then // The round braces are optional
{
	STATEMENT;
	...
};
```

* CONDITION is a [Boolean](Boolean "Boolean") [statement](Statement "Statement") or [variable](Variables "Variables") which returns either true or false. The code nested in the following [block](Block "Block") is only executed if the condition is true, else ignored.
* STATEMENT is a custom sequence of [statements](Statement "Statement"). That may be commands, assignments, control structures etc.

**Example:**

<if> (_temperature [<](a_less_b) 0) <then>
{
<hint> "Snow!";
};

In this example, first the value of _temperature is checked:

* If the value is 0 or greater than 0, the nested code is ignored.
* If the value is less than 0, the command hint "Snow!"; is executed.

#### Alternative Code ([else](else "else"))

You can also define *alternative* code that is executed, when the condition is *not* true.

```
if (CONDITION) then
{
	STATEMENT1;
	...
}
else
{
	STATEMENT2;
	...
};
```

Another way of specifying an alternative code is done by feeding a 2-dimensional [Array](Array "Array") of [Code](Code "Code") into the [then](then "then") like this (but this alternative is CPU-heavier):

```
if (CONDITION) then [{STATEMENT1; ...}, {STATEMENT2; ...}];
```

In fact the above syntax with the Array is the only possible syntax as [else](else "else") does nothing else than taking the code to its left and the one to its right and packs them both into an [Array](Array "Array") of [Code](Code "Code") which is then fed into the [then](then "then") operator. But using [else](else "else") is just as fine and in most cases better in case of readability of your code.  
Here you have a second sequence of [statements](Statement "Statement") executed when CONDITION is false.

#### Conditional assignments

if..then structures can also be used to assign conditional values to variables:

_living [=](a___b) <if> (<alive> <player>) <then> { <true> } <else> { <false> };

#### SQS syntax (deprecated)

⚠

[SQS Syntax](SQS_Syntax "SQS Syntax") is deprecated; [SQF Syntax](SQF_Syntax "SQF Syntax") should be used instead.

Within [SQS Syntax](SQS_Syntax "SQS Syntax") the use of [goto](goto "goto") labels is a way to execute more than one statement within if...then structures.

```
if (CONDITION) then { goto "label" }
... some other statements
#label
  statement1
  statement2
  statement3
```

**Example 1: (without [else](else "else"))**

<if> (_temperature [<](a_less_b) 0) <then> { <goto> "Snow" }
; ... some other statements
[#](SQS_Syntax#Label)Snow
<hint> "Snow!"
<echo> "There is snow!"
variable [=](a___b) <text> "Hey. Snow outside."

**Example 2: (with [else](else "else"))**

<if> (_temperature [<](a_less_b) 0) <then> { <goto> "Snow" } <else> { <goto> "Sunshine" }
; ... some other statements
<goto> "Continue"
[#](SQS_Syntax#Label)Snow
<hint> "Snow!"
<echo> "There is snow!"
variable [=](a___b) <text> "Hey. Snow outside."
<goto> "Continue"
[#](SQS_Syntax#Label)Sunshine
<hint> "No Snow but sunshine!"
<echo> "There is no snow!"
variable [=](a___b) <text> "Hey. No snow outside."
<goto> "Continue"
[#](SQS_Syntax#Label)Continue
; ...

#### Nested [if](if "if")-Statements

Since the if-statement is itself a [statement](Statement "Statement"), you can also create **nested if-statements**.

**Example:**

<if> (<alive> <player>) <then>
{
<if> (<someAmmo> <player>) <then>
{
<hint> "The player is alive and has ammo!";
}
<else>
{
<hint> "The player is out of ammo!";
};
}
<else>
{
<hint> "The player is dead!";
};

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

### [switch](switch "switch")-Statement

In some cases you may want to check a [variable](Variables "Variables") for several values and execute different code depending on the value.
With the above knowledge you could just write a sequence of if-statements.

<if> (_color [==](a____b) "blue") <then>
{
<hint> "What a nice color";
}
<else>
{
<if> (_color [==](a____b) "red") <then>
{
<hint> "Don't you get aggressive?";
}
};

The more values you want to compare, the longer gets this sequence. That is why the simplified switch-statement was introduced.

The switch-statement compares a variable against different values:

```
switch (VARIABLE) do
{
	case VALUE1:
	{
		STATEMENT;
		...
	};
	case VALUE2:
	{
		STATEMENT;
		...
	};
	...
};
```

The structure compares VARIABLE against all given values (VALUE1, VALUE2, ...). If any of the values matches, the corresponding block of statements is executed.

**Example:**

[<switch> (_color) <do>
{
<case> "blue"[:](a___b)
{
<hint> "What a nice color";
};
<case> "red"[:](a___b)
{
<hint> "Don't you get aggressive?";
};
};

#### [default](default "default")-Block

In some cases you may want to define alternative code that is executed, when none of the values matches. You can write this code in a default-Block.

```
switch (VARIABLE) do
{
	case VALUE1:
	{
		STATEMENT;
		...
	};
	case VALUE2:
	{
		STATEMENT;
		...
	};
	...
	default // No colon behind default
	{
		STATEMENT;
		...
	};
};
```

#### Variable Assignments

Switch can be used to assign different values to a variable:

<private> _color [=](a___b) <switch> (<side> <player>) <do>
{
<case> <west>[:](a___b) { "ColorGreen" };
<case> <east>[:](a___b) { "ColorRed" };
};

## Loops

**Loops** are used to execute the same [code block](Block "Block") for a specific or unspecific number of times.

### [while](while "while")-Loop

This loop repeats the same code block as long as a given [Boolean](Boolean "Boolean") condition is true.

```
while {CONDITION} do // Note the curly braces
{
	STATEMENT;
	...
};
```

**Description:**

1. CONDITION is evaluated. If it is true, go on to 2., else skip the block and go on with the code following the loop.
2. Execution of all nested [statements](Statement "Statement"). Go back to 1.

If CONDITION is false from the beginning on, the statements within the block of the loop will never be executed.

Because the test of the while expression takes place before each execution of the loop, a while loop executes zero or more times.

**Example:**

<private> _counter [=](a___b) 0;
<while> { _counter [<](a_less_b) 10 } <do>
{
_counter [=](a___b) _counter [+](_) 1;
};

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

### [for](for "for")-Loop

The for-loop repeats the same code block for a specific number of times.

```
for [{BEGIN}, {CONDITION}, {STEP}] do
{
	STATEMENT;
	...
};
```

* BEGIN is a number of [statements](Statement "Statement") executed *before* the loop starts
* CONDITION is a [Boolean](Boolean "Boolean") condition evaluated *before* each loop
* STEP is a number of statements executed *after* each loop

The loop processes as follows:

1. BEGIN is executed
2. CONDITION is evaluated. If it is true, go on to 3., else skip the block and go on with the code following the loop.
3. The statements in the code block are executed
4. STEP is executed, go on to 2.

If CONDITION is false from the beginning on, the code block will never be executed.

**Example:**

<for> [{ _i [=](a___b) 0 }, { _i [<](a_less_b) 10 }, { _i [=](a___b) _i [+](_) 1 }] <do> // a loop repeating 10 times
{
<player> <globalChat> <format> ["%1", _i];
};

will display "0" then "1" then "2" then "3" then "4" then "5" then "6" then "7" then "8" then "9".

**Description:**

1. The variable _i is set to 0
2. The condition _i < 10 is evaluated, which is true until _i surpasses 9.
3. The code player globalChat _i; is executed
4. The variable _i is incremented by 1, back to step 2.

#### [for](for "for")-[from](from "from")-[to](to "to")-Loop

There exists an alternate syntax of the for-loop, which simplifies the last example a bit.

```
for "VARNAME" from STARTVALUE to ENDVALUE do
{
	STATEMENT;
	...
};
```

* VARNAME is any name given to the variable used to count the loop
* STARTVALUE is a [Number](Number "Number") value given to the counter variable before the loop starts
* ENDVALUE is a [Number](Number "Number") value until which the counter is incremented

⚠

Note: Unless using a custom [step](step "step") as seen below, ENDVALUE must be greater than STARTVALUE for the loop to execute

The loop processes as follows:

1. A variable with the name VARNAME is initialized with STARTVALUE
2. If VARNAME does not exceed ENDVALUE, the code block will be executed.
3. The variable VARNAME is incremented by 1
4. Go back to step 2

The following example is semantically equal to the last example.

**Example:**

<for> "_i" <from> 0 <to> 9 <do> // a loop repeating 10 times
{
<player> <globalChat> <format> ["%1", _i];
};

**Description:**

1. _i is set to 0
2. player globalChat 0 is executed
3. _i is incremented by 1 => _i is now 1
4. Back to step 2

#### [for](for "for")-[from](from "from")-[to](to "to")-Loop with custom [step](step "step")

The default step to increment the variable in for-from-to-Loops is 1. You can set a custom step though using this syntax:

```
for "VARNAME" from STARTVALUE to ENDVALUE step STEP do
{
	STATEMENT;
	...
};
```

* STEP is a [Number](Number "Number") which defines the step by which the variable is incremented every loop

⚠

Note: Utilizing this method, you can perform loops where VARNAME decrements by using a negative [step](step "step") value combined with a STARTVALUE that is greater than ENDVALUE

The rest is equal to the above section.

**Example:**

<for> "_i" <from> 0 <to> 9 <step> 2 <do> // a loop repeating 5 times
{
<player> <globalChat> <format> ["%1", _i];
};

**Description:**

1. _i is set to 0
2. player globalChat 0 is executed
3. _i is incremented by 2 => _i is now 2
4. Back to step 2

### [forEach](forEach "forEach")-Loop

You will often use the forEach-loop to increment over [arrays](Array "Array").
It repeats the same code block for every item in an array.

```
{
	STATEMENT;
	...
} forEach ARRAY;
```

The code block is executed exactly ([count](count "count") ARRAY) times.

You may use the [magic variable](Magic_Variables "Magic Variables") _x within the code block, which always references to the current item of the array.
Magic variable _foreachindex contains current index of the _x element in ARRAY.

**Example:**

<private> _array [=](a___b) [unit1, unit2, unit3];
{
[_x](Magic_Variables#x) <setDamage> 1;
}
<forEach> _array;

**Description:**

1. In the first loop, the statement unit1 setDamage 1; is executed
2. In the second loop, the statement unit2 setDamage 1; is executed
3. In the third loop, the statement unit3 setDamage 1; is executed

⚠

Each iteration will be executed within one frame, even if it consists of multiple instructions. So be aware of large and/or complex code blocks!

## Return Values

Control structures always return the **last [expression](expression "expression") evaluated** within the structure.

**Example:**

<if> (myCondition) <then> { myValueA; } <else> { myValueB; }; // returns myValueA or myValueB

## See Also

* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")
* [Statement](Statement "Statement")
* [Expression](Expression "Expression")

Retrieved from "<https://community.bistudio.com/wiki?title=Control_Structures&oldid=363911>"

[Category](offline_stub "Special:Categories"):

* [Syntax](offline_stub "Category:Syntax")