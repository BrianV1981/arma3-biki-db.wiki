From Bohemia Interactive Community

(Redirected from [PreProcessor Errors](index "PreProcessor Errors"))  

Categories: [Stubs](offline_stub "Category:Stubs")[Scripting Topics](offline_stub "Category:Scripting Topics")

The PreProcessor and the Config Parser allow to use macros in configs.
The purpose of macros is to re-use the same definition in scripts and configs multiple times.
It also gives a centralised place to correct errors in this definition.
Know that edge cases may arise - see the collection of test-cases linked at the end of this page.

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

In Arma 3, preprocessor commands are **case-sensitive!**

## Parsing

See [Config Parser](#Config_Parser) below:

* **[Config.cpp](Config.cpp "Config.cpp")** - parsed when PBO is binarised.
  + [localize](localize "localize") cannot be used in macros, as it would hardcode string of current language instead of creating reference.
* **[Description.ext](Description.ext "Description.ext")** - parsed when mission is loaded or previewed in missions list.
* **[SQF](SQF_Syntax "SQF Syntax") script** - parsed when [preprocessFile](preprocessFile "preprocessFile"), [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers"), [compileScript](compileScript "compileScript") or [execVM](execVM "execVM") is used.

## Macros

### Strings

In both Configs and SQF scripts, there are two ways to define strings: either using single quotes ('text') or double quotes ("text").
While they are both identical, they are **treated differently** by the preprocessor.
The **single quote** string contents are **parsed** by the preprocessor, while the **double quote** ones are **ignored**.

#define ARG world
<systemChat> 'hello ARG'; // prints: hello world (i.e. ARG was replaced by the preprocessor with world)
<systemChat> "hello ARG"; // prints: hello ARG

⚠

While it is possible in config to define a string without quotes (the preprocessor will act as if the value were wrapped with single quotes), this practice is heavily discouraged.

```
title = "$STR_TranslationKey";	// good
title = $STR_TranslationKey;	// tolerated but incorrect
```

### Comments

A comment is a line within code that is not actually processed by the game engine. They are used to make code more readable or to add notes for future reference.
The preprocessor removes all comments from the file before it is processed. Therefore, comments are never actually "seen" by the game engine.

⚠

Sometimes a problematic string can fail to purge these comment outs during preprocessing!

<private> _a [=](a___b) '"';
// this is just a comment, but failed to remove upon the preprocess so will return an error. Caused by that string

```
// this is a single-line comment

/*
	this is a
	multi-line
	comment
*/

myValue = something; // only this part of the line is commented out

myArray = { "apple"/*, "banana"*/, "pear" }; // a portion in the middle of this line is commented out
```

### #define

Using the #define instruction, it is possible to define a keyword and assign a definition to it.
The keyword may contain any letter, digit or underscore in arbitrary order, as long as it does not start with a digit (RegEx: [a-zA-Z_][0-9a-zA-Z_]*).
As an example:

```
#define true 1
```

The above means that whenever *true* is used in a config, the parser will replace this with the value *1*.

The define-statement does swallow all spaces in between the macro-keyword and any non-space-character in the body (Note that tabs are not spaces! They don't get removed)

```
#define MACRO test
MACRO // preprocesses to test (without any spaces)

#define MACRO	test // There's a tab between MACRO and test
MACRO // preprocesses to "	test" (without quotes - they are only used to show that the tab character didn't get removed)
```

The space between the macro-keyword and the body is also fully optional (though very useful to tell the preprocessor where the macro name ends and where the body begins):

```
#define MACRO#test
MACRO // preprocesses to "test"
```

#### Arguments

Arguments can be added to more complex macros, by including them between brackets after the keyword. For the name of the arguments the same rule as for the macro-keyword (see above) apply.

```
#define CAR(NAME) displayName = NAME;
```

If *CAR("Mini")* is used, it will be replaced with *displayName = "Mini";*. Multiple arguments can also be used:

```
#define BLASTOFF(UNIT,RATE) UNIT setVelocity [0,0,RATE];
```

Macro arguments may be composed of any characters, as long as they do not contain a comma (because commas are used as argument-delimiters).
If quotes are being used, they have to be balanced.
The same applies to single-quotes; this is because String detection is working in macro arguments - therefore commas can even get passed in as a macro argument as long as they are part of a String (This only works with Strings wrapped in double-quotes though).
Note however that although the macro gets resolved properly, the comma gets removed from the String (probably a bug).

```
#define MACRO(arg) arg
MACRO("Some, content") // preprocesses to "Some content" (note the missing comma)
```

Quote escaping is also not supported in this context (neither with double- nor with single-quotes)

```
#define MACRO(arg) arg
MACRO("Some ""content""") // preprocesses to "Some ""content"""
```

Passing arrays with more than one element [el1,el2,...] as arguments into macros as well as any argument containing commas (e.g "some, sentence") will need a small workaround:

```
#define HINTARG(ARG) hint ("Passed argument: " + str ARG)
```

Incorrect usage:

```
HINTARG([1,2,3,4,5,6,7,8,9,0]); // ERROR, won't even compile
```

Correct usage:

```
#define array1 [1,2,3,4,5,6,7,8,9,0]
HINTARG(array1); // SUCCESS
```

The argument replacement is performed before the expansion of the macro body. That means one doesn't have to worry about name-conflicts between argument-names of the current macro and already defined macros:

```
#define ONE foo
#define TWO(ONE) ONE
TWO(bar) // will preprocess to bar
```

#### Replacing parts of words

By default, only whole words can be replaced by arguments. If only a part of the word should be replaced, use the ## instruction.
This is necessary when either the start or the end of the argument connects to another character that is not a ; (semi-colon) or   (space).

```
class NAME##_Button_Slider: RscText \
{ \
	model = \OFP2\Structures\Various\##FOLDER##\##FOLDER; \
```

It is also possible to use the single *#* to convert an argument to a string.

```
statement = (this animate [#SEL, 0]); \
```

#### Multi-line

For longer definitions, one can stretch the macro across multiple lines. To create a multi-line definition, each line except the last one should end with a *\* character:

```
#define DRAWBUTTON(NAME)\
	__EXEC(idcNav = idcNav + 4) \
	// ...
```

ⓘ

The backslash must be the last character in a line when defining a multi-line macro. Any character (including spaces) after the backslash will cause issues.

### #undef

Undefine (delete) a macro previously set by the use of #define.

```
#undef NAME
```

### #if

**Description:** Checks condition and processes content if condition returns 1. Skips content if it returns 0

```
#if __GAME_VER_MAJ__ != 2
// Do something...
#endif
```

#### Comparison Operators

The following operations are supported:

* <
* >
* <=
* >=
* ==
* !=

**Example:**

```
#if __GAME_VER_MAJ__ != 2
// Do something...
#endif
```

### #ifdef

A simple if-then construction to check whether a certain set of definitions has already been made:

```
#ifdef NAME
	// config that will be used if NAME is defined
#endif
```

IFDEFs *cannot* be nested. The preprocessor will generate errors for all inner definitions if the outer definition doesn't exist.

### #ifndef

Same as #ifdef, but checks for absence of definition instead.

```
#ifndef NAME
	// config that will be used if NAME is -not- defined
#endif
```

### #else

Provides alternative code to #if, #ifdef, #ifndef checks.

```
#ifndef NAME
	// config that will be used if NAME is -not- defined
#else
	// config that will be used if NAME -is- defined
#endif
```

### #endif

This ends a conditional block as shown in the descriptions of #ifdef and #ifndef above.

### #include

Copies the code from a target file and pastes it where #include directive is.

```
#include "file.hpp"
#include <file.txt> // Brackets are equivalent to quotation marks and may be used in their place.
```

Source directory is:

* For any file without starting the include path with \ - the file's current directory
* When starting with \ - the internal filesystem root (see [Addon Prefix](Arma_3__Creating_an_Addon#Addon_Prefix "Arma 3: Creating an Addon")) or the Game's working directory (only with [-filePatching](Arma_3__Startup_Parameters "Arma 3: Startup Parameters") enabled)

A path beginning can be defined as follow:

* drive (only with [-filePatching](Arma_3__Startup_Parameters "Arma 3: Startup Parameters") enabled):

  ```
  #include "D:\file.txt"
  ```
* PBO with [PBOPREFIX](PBOPREFIX "PBOPREFIX"):

  ```
   #include "\myMod\myAddon\file.txt"
  ```
* PBO (keep in mind that in this case, if the PBO's file name will be changed, all '#include' referencing it will need to be updated):

  ```
  #include"\myMod\myAddon\file.txt" // Arma 3\@myMod\addons\myAddon.pbo\file.txt;
  ```

To move to parent directory use '..' (two dots) (Supported since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")):

```
#include "..\file.sqf"
```

Preprocessor does not support the use of macros for pre-defined file names.

```
#define path "codestrip.txt"
#include path // this will cause an error
```

### #

'#' (single hash) operator wraps the text with quotation marks.

```
#define STRINGIFY(s) #s
#define FOO 123
test1 = STRINGIFY(123); //test1 = "123";
test2 = STRINGIFY(FOO); //test2 = "123";
```

This operator does only work on keywords following the rules for macro-names (see #define-section).
If one wants to stringify anything else (like e.g. a number), one has to use a stringify-macro that takes an argument and stringifies that (as in the example above).

```
#define MACRO Test #123
MACRO // preprocesses to Test 123 - note that there are not any quotes inserted
```

### ##

'##' (double hash) operator concatenates what's before the ## with what's after it.

```
#define GLUE(g1,g2) g1##g2
#define FOO 123
#define BAR 456
test1 = GLUE(123,456); //test1 = 123456;
test2 = GLUE(FOO,BAR); //test2 = 123456;
```

### __LINE__

This keyword gets replaced with the line number in the file where it is found. For example, if __LINE__ is found on the 10th line of a file, the word __LINE__ will be replaced with the number 10.

### __FILE__

This keyword gets replaced with the CURRENT file being processed.
e.g

```
"userconfig\file1.sqf"
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### __FILE_NAME__

This keyword gets replaced with the **name** of the current file being processed.
e.g

```
"file1.sqf"
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### __FILE_SHORT__

This keyword gets replaced with the **name** of the current file being processed, without extension.
e.g

```
"file1"
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __has_include

**Description:** Checks if given file exists. Returns 1 if it does, 0 if it does not exist.

⚠

* The file path must start with the backslash \ otherwise it would fail silently (returns 0 so does nothing unless you put something in #else)!
* If you wanted to make an addon that can change its config dynamically depending on mods that loaded along, **do not** binarize the *config.cpp*!

ⓘ

To validate that the file exists in your game, you can use [fileExists](fileExists "fileExists") command to check.

<fileExists> "\a3\data_f\config.bin"; // returns true
<fileExists> "\z\ace\addons\main\script_component.hpp"; // returns true if ACE is loaded, false otherwise

```
#if __has_include("\z\ace\addons\main\script_component.hpp")
// file exists! Do something with it
#else
// file does not exist
#endif
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __DATE_ARR__

**Description:** Is replaced for current date in format [array](Array "Array").

```
__DATE_ARR__ // 2020,10,28,15,17,42
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __DATE_STR__

**Description:** Is replaced for current date in format [string](String "String").

```
__DATE_STR__ // "2020/10/28, 15:17:42"
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __DATE_STR_ISO8601__

**Description:** Is replaced for current date in format [string](String "String"). The date is presented in ISO8601 standard.

```
__DATE_STR_ISO8601__ // "2020-10-28T14:17:42Z"
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __TIME__

**Description:** Is replaced for current time.

```
__TIME__ // 15:17:42
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __TIME_UTC__

**Description:** Is replaced for UTC time.

```
__TIME_UTC__ // 14:17:42
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.16") [2.16](offline_stub "Category:Introduced with Arma 3 version 2.16")

### __DAY__

**Description:** Is replaced for UTC day.

```
__DAY__ // 20
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.16") [2.16](offline_stub "Category:Introduced with Arma 3 version 2.16")

### __MONTH__

**Description:** Is replaced for UTC month.

```
__MONTH__ // 11
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.16") [2.16](offline_stub "Category:Introduced with Arma 3 version 2.16")

### __YEAR__

**Description:** Is replaced for UTC year.

```
__YEAR__ // 2023
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __COUNTER__

**Description:** Counts 1 up everytime it is defined.

```
__COUNTER__ // 0
__COUNTER__ // 1
__COUNTER__ // 2
__COUNTER__ // 3
__COUNTER_RESET__
__COUNTER__ // 0
__COUNTER__ // 1
__COUNTER__ // 2
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### __TIMESTAMP_UTC__

**Description:** Is replaced to the current timestamp in UNIX timestamp.

```
__TIMESTAMP_UTC__ // 1622639059
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __COUNTER_RESET__

**Description:** Resets counter. See example above.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __RAND_INTN__

**Description:** Gets replaced by a random N bit integer. N can be 8, 16, 32 or 64, e.g:

```
__RAND_INT8__
__RAND_INT16__
__RAND_INT32__
__RAND_INT64__
```

```
__RAND_INT8__ // e.g -102
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __RAND_UINTN__

**Description:** Gets replaced by a random *unsigned* N bit integer. N can be 8, 16, 32 or 64, e.g:

```
__RAND_UINT8__
__RAND_UINT16__
__RAND_UINT32__
__RAND_UINT64__
```

```
__RAND_UINT8__ // 108
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __GAME_VER__

**Description:** Gets replaced by the game version.

```
__GAME_VER__ // 02.00.146790
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __GAME_VER_MAJ__

**Description:** Gets replaced by the *major* game version.

```
__GAME_VER_MAJ__ // 02
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __GAME_VER_MIN__

**Description:** Gets replaced by the *minor* game version.

```
__GAME_VER_MIN__ // 00
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __GAME_BUILD__

**Description:** Gets replaced by the build number.

```
__GAME_BUILD__ // 146790
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

### __A3_DIAG__

**Description:** Gets replaced by 1 on diag, undefined otherwise.

```
__GAME_BUILD__ // 1
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __ARMA__

**Description:**

*This article is a [Stub](offline_stub "Category:Stubs"). You can help BI Community Wiki by [expanding it](https://community.bistudio.com/wiki?title=PreProcessor_Commands&action=edit).*

```
__ARMA__ // 1
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __ARMA3__

**Description:**

*This article is a [Stub](offline_stub "Category:Stubs"). You can help BI Community Wiki by [expanding it](https://community.bistudio.com/wiki?title=PreProcessor_Commands&action=edit).*

```
__ARMA3__ // 1
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### __A3_DEBUG__

**Description:** This macro is only set when the [-debug parameter](Arma_3__Startup_Parameters "Arma 3: Startup Parameters") was provided. It can be used to switch mods or scripts to debug mode dynamically.

```
__A3_DEBUG__ // 1 (if -debug was enabled)
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.15") [2.15](offline_stub "Category:Introduced with Arma 3 version 2.15 (page does not exist)")

### __A3_EXPERIMENTAL__

**Description:** This macro is only set in experimental game builds ([Development branch](Arma_3__Steam_Branches "Arma 3: Steam Branches") or [Profiling branch](Arma_3__Steam_Branches "Arma 3: Steam Branches"))

```
__A3_EXPERIMENTAL__ // 1 (if on dev or profiling branch)
```

can be combined with game build to check for bugfixes added to profiling branch (in case a stable branch hotfix is released with a higher buildnumber but that doesn't include the fix)

```
#if __GAME_VER_MIN__ >= 16 //#TODO remove this workaround when 2.16 is released
#define BUG_FIXED
#endif

#if __GAME_BUILD__ > 151035 // Builds newer than this
#if __A3_EXPERIMENTAL__ // But on experimental only
#define BUG_FIXED
#endif
#endif

#ifdef BUG_FIXED
use the thing
#else
don't use the thing and have some workaround
#endif
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.15") [2.15](offline_stub "Category:Introduced with Arma 3 version 2.15 (page does not exist)")

### __A3_PROFILING__

**Description:** This macro is only set when Profiling commands are available ([Development branch](Arma_3__Steam_Branches "Arma 3: Steam Branches") diag binary or in [Profiling branch](Arma_3__Steam_Branches "Arma 3: Steam Branches") profiling binary)

```
#if __A3_PROFILING__
diag_captureFrame 1;
#endif
```

## Config Parser

⚠

* __EXEC and __EVAL **cannot** be used in preprocessor [Macros](#Macros), e.g **[#if](##if)**!

ⓘ

* __EXEC and __EVAL can be used in configs (such as [config.cpp](config.cpp "config.cpp"), [Description.ext](Description.ext "Description.ext"), [RVMat](Rvmat_File_Format "Rvmat File Format") etc) but are not suitable for [SQF](SQF_Syntax "SQF Syntax") or [SQS](SQS_Syntax "SQS Syntax") scripts.
* As they use [parsingNamespace](parsingNamespace "parsingNamespace"), both global and local variables set in __EXEC are available in __EVAL.
* [parsingNamespace](parsingNamespace "parsingNamespace") can then be accessed through scripting; see the [__EXEC](#EXEC) example below.

### __EXEC

This **Config Parser** macro allows to assign values to internal variables or just execute arbitrary code.
The code inside __EXEC macros runs in [parsingNamespace](parsingNamespace "parsingNamespace") and variables defined in it will also be created in [parsingNamespace](parsingNamespace "parsingNamespace"). The variables can then be used to create more complex macros:

```
__EXEC(cat = 5 + 1;)
__EXEC(lev = cat - 2;)
```

_cat [=](a___b) <parsingNamespace> <getVariable> "cat"; // 6
_lev [=](a___b) <parsingNamespace> <getVariable> "lev"; // 4

⚠

__EXEC does not like round brackets () inside expressions. If grouping is needed, perhaps values could be calculated inside the brackets separately and assigned to local variables:

```
__EXEC(a = (1+2);) // ERROR
```

```
__EXEC(_expr = 1+2;)
__EXEC(a = _expr;) // OK
```

### __EVAL

With this **Config Parser** macro expressions can be evaluated, including previously assigned internal variables. Unlike __EXEC, __EVAL supports multiple parentheses:

```
w = __EVAL(safeZoneW - (5 * ((1 / (getResolution select 2)) * 1.25 * 4)));
```

* __EVAL macros **must** be assigned to a config property and the expression **must** be terminated with ;.
* __EVAL can only return [Number](Number "Number") or [String](String "String"). Any other type is represented as [String](String "String"), even [Boolean](Boolean "Boolean") type (which would result in either "true" or "false").

ⓘ

if code is needed in the expression, use [compile](compile "compile") [String](String "String") instead. Like so:

```
result = __EVAL(call compile "123");
```

that is because __EVAL is incapable of dealing with curly brackets {}

## Errors

### Error 2

Problem
:   Preprocessor failed error 2.

How to fix
:   Add quotation marks in the title, or the file path. (*e.g.* #include "soGood.sqf").

### Error 6

Problem
:   Preprocessor failed on file X - error 6.

Known reasons
:   "The problem is using #ifdef #ifdef #endif #endif, a.k.a nested #ifdef. This doesn't work in Arma. It's only possible to use #ifdef and #endif once and not nested."
:   #endif without preceding #ifdef or #ifndef

### Error 7

Problem
:   Preprocessor failed on file X - error 7.

Known reasons
:   The preprocessor encountered an unknown directive. Read, as a typo most has likely found a way into the file (something like #in*lc*ude or #defi*en*). Double-check all preprocessor directives in that file.

## External links

* [Operation Flashpoint - Preprocessor Guide (Wayback Machine)](https://ofp-faguss.com/files/ofp_preprocessor_explained.pdf)
* [Collection of preprocessor test-cases](https://github.com/Krzmbrzl/ArmaPreprocessorTestCases)

Retrieved from "<https://community.bistudio.com/wiki?title=PreProcessor_Commands&oldid=377919#Errors>"

[Categories](offline_stub "Special:Categories"):

* [Stubs](offline_stub "Category:Stubs")
* [Scripting Topics](offline_stub "Category:Scripting Topics")