From Bohemia Interactive Community

(Redirected from [sqs syntax](index "sqs syntax"))  

Category: [Syntax](offline_stub "Category:Syntax")

SQS Syntax (where SQS stands for Status Quo Script) was the main [syntax](Syntax "Syntax") in [Operation Flashpoint](offline_stub "Category:Operation Flashpoint") and is still available (although considered obsolete) in later titles. It can only be used for [scripts](Script_File "Script File"), but not for [functions](Function "Function"), in the [Mission Editor](Mission_Editor "Mission Editor") or in addon config files. The newer script syntax is [SQF Syntax](SQF_Syntax "SQF Syntax").

## Rules

Binding rules:

* [Statements](Statement "Statement") are separated by **line breaks**, **semicolons** (;) and **commas** (,) - this means that a statement *can not* span over multiple lines (e.g a [switch](switch "switch") usage must be all inlined).
* A [code block](Code "Code") (defined by curled braces { }) is considered a single statement, thus may not span over multiple lines either.

### Example

```
STATEMENT 1
STATEMENT 2; STATEMENT 3, STATEMENT 4

BLOCK { STATEMENT 5; STATEMENT 6 }
```

## Comments

A line beginning with a **semicolon** (;) is considered a comment and ignored by the game engine.

### Example

; this is my comment

## Language Constructs

The control structures listed in the article [Control Structures](Control_Structures "Control Structures") may also be used in SQS syntax. Note that they must be written **within a single line** due to the above rules.

Example

<if> (_value [==](a____b) 1) <then> { <hint> "Value is 1" } <else> { <hint> "Value is not 1" }

There exist also special structures limited to SQS syntax, listed below.

### Tilde

The tilde (~) symbol tells the script to wait X amount of seconds (see [sleep](sleep "sleep") in SQF):

<hint> "3..."
[~](SQS_Syntax#Tilde)1
<hint> "2..."
[~](SQS_Syntax#Tilde)1
<hint> "1..."
[~](SQS_Syntax#Tilde)1
<hint> "GO!"

### Label

Labels may be defined in the code by beginning a line with #, followed by the label's name (without spaces).
The [goto](goto "goto") command can then be used at any point of the [script](Script_File "Script File") to jump to this label (and potentially create a loop).

[#](SQS_Syntax#Label)Label1
[~](SQS_Syntax#Tilde)1
<hint> <format> ["a second has passed. time: %1", <round> <time>]
<goto> "Label1"

### Conditional

A [Boolean](Boolean "Boolean") condition can be used in order to run code that is executed *only* when said condition is [true](true "true"). Note that there is no such equivalent for "[else](else "else")".
A conditional line must start with ?, followed by the condition and :, followed by one or more commands. Multiple commands are separated by commas (,) or semicolons (;).
The conditional statement, like other statements, ends with the end of the line.

[?](SQS_Syntax#Conditional) <alive> target [:](SQS_Syntax#Conditional) <hint> "target is alive, let's destroy it"; target <setDammage> 1

### @

Much like the [waitUntil](waitUntil "waitUntil") statement in [SQF Syntax](SQF_Syntax "SQF Syntax"), @ will evaluate a certain condition, and the script will pause until @ returns [true](true "true").

[@](SQS_Syntax#@)<not> <alive> target

## Notes

Due to the line-based nature of SQS scripts, it is not possible to create multiline string constants in them.
To overcome this limitation multiline text can be stored in a separate text file and loaded using [loadFile](loadFile "loadFile") or [preprocessFile](preprocessFile "preprocessFile") (the second uses C-like preprocessor with // or /* */ comments and #define macros).

## Limitations

In [Operation Flashpoint](offline_stub "Category:Operation Flashpoint"), if a single line of a sqs file is longer than 4096 characters, the game will return an error and will not execute the line.

## See also

* [SQF Syntax](SQF_Syntax "SQF Syntax")
* [Script File](Script_File "Script File")
* [Statement](Statement "Statement")
* [Block](Block "Block")

Retrieved from "<https://community.bistudio.com/wiki?title=SQS_Syntax&oldid=330355>"

[Category](offline_stub "Special:Categories"):

* [Syntax](offline_stub "Category:Syntax")