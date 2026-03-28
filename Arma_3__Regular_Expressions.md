From Bohemia Interactive Community

Categories: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

A **Regular Expression** (or regex/regexp) is an advanced text search format involving specific codes.

ⓘ

* For a detailed explanation of what a Regular Expression (Regex) is, please visit [the Wikipedia page](https://en.wikipedia.org/wiki/Regular_expression) about it.
* The following pages allow to test regular expressions:
  + <https://regexr.com/>
  + <https://regex101.com/>

## Quick Guide

* a means "the a character"
* . means "any character"
* .? means "any character zero or one time"
* .+ means "any character from one to infinity times"
* .* means "any character zero to infinity times"
* .{3,5} means "any (identical) character that is present three to five times"
* [a c] is a **group** and means "a character that is **either** a **or** c **or** space"
* [a-z] is a **range** and means "any character between a and z" (**not** between A and Z in the event of a case-sensitive search!)
* [a-zA-Z0-9] is a **range** and means "any character between a and z **or** A and Z **or** 0 and 9"
* [^a-z] is a **negative range** and means "any character **not** between a and z"
* Arma [0-9] means anything from "Arma 0" to "Arma 9" (going through 1, 2, 3, 4 etc)

ⓘ

To match a specific character that is used in regex syntax, escape it with \, e.g I\.\.\. don't know\?

## Commands

See [Command Group: Strings - Regular Expression](offline_stub "Category:Command Group: Strings - Regular Expression").

## Flags

In order to adjust the behaviour of the regex commands, certain flags can be set when using them.
Flags are specified at the end of the pattern and start with /. Flags need to be lowercase.
If there are any non-flag characters in the flags they will be ignored and considered part of the pattern itself.

ⓘ

If no flags are specified, the default flags are set to g and i.
It is valid to specify / to indicate no flags, first match only, case sensitive - see [Examples](#Examples).

| Flag | Name | Description |
| --- | --- | --- |
| g | Global | Only relevant for [regexReplace](regexReplace "regexReplace") and [regexFind](regexFind "regexFind"). ***Missing*** the global flag sets format_first_only flag [(source)](https://en.cppreference.com/w/cpp/regex/match_flag_type) and:   * **only replaces the first occurrence** with [regexReplace](regexReplace "regexReplace") * **only returns the first element** with [regexFind](regexFind "regexFind") |
| i | Case-insensitive | N/A |
| n | noSubs | «  « When performing matches, all marked sub-expressions (expr) are treated as non-marking sub-expressions (?:expr). No matches are stored in the supplied std::regex_match structure and mark_count() is zero » – c++ reference ([source](https://en.cppreference.com/w/cpp/regex/syntax_option_type)) |
| o | Optimise | Optimise pattern, pattern creation is slower, but will execute more efficiently [(source)](https://en.cppreference.com/w/cpp/regex/syntax_option_type) |

## Examples

"1, 42, and 10e10" <regexFind> ["[0-9]"]; // matches "1", "4", "2", "1", "0" "1" and "0"

"1, 42, and 10e10" <regexFind> ["[0-9]+"]; // matches "1", "42", "10" and "10", avoiding commas and spaces

"Hello there!" <regexMatch> "There"; // matches - default flags g and i are active
"Hello there!" <regexMatch> "There/"; // no flags are set - as "There" is different from "there" and search is case-sensitive, so the match fails
"Hello there!" <regexMatch> "There/i"; // matches - only the i flag is active

"I like garlic, onions and cheese" <regexFind> ["([^ ]+)(?:,| and) "]; // matches "garlic" and "onions"

"Existing Arma: Arma 0, ArmA, ArmA 1, Arma 1, Arma 2, Arma 3, Arma 4, Arma 5, Arma 2035" <regexFind> ["(Arma [0-3])[^0-9]/g"]; // matches "Arma 0", "Arma 1", "Arma 2", "Arma 3"

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Regular_Expressions&oldid=378124>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")