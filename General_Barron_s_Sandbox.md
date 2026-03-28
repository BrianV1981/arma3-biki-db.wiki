From Bohemia Interactive Community

< [General Barron](offline_stub "User:General Barron")(Redirected from [General Barron's Sandbox](index "General Barron's Sandbox"))  

Category: [Sandbox](offline_stub "Category:Sandbox")

This is your 'Sandbox'.

It is your personal place to experiment with wiki code, keep notes, and to store unfinished articles you are working on.

Feel free to change, replace, or delete whatever is in here.

Please keep in mind to follow the rules you can find in the  [Guidelines](Bohemia_Interactive_Community_Guidelines "Bohemia Interactive Community:Guidelines"), especially to sign your comments with --~~~~, and to write in English only.

---

Below are some basic commands that you should know before posting on the wiki.

*The table of content you see at the just below this is automatically created from the section headers (lines surrounded by equal signs).*

## Formatting

:   **bold**

    :   *italic*

        :   Indentation (one position per colon)

## Links

### Internal Links (pages on this wiki)

[Operation Flashpoint: Easter Eggs](Operation_Flashpoint__Easter_Eggs "Operation Flashpoint: Easter Eggs") (use full title for normal pages)

[Easter Eggs](Operation_Flashpoint__Easter_Eggs "Operation Flashpoint: Easter Eggs") (to name a link use [URL | name])

[Armed Assault](offline_stub "Category:ArmA: Armed Assault") (put colon in first column for category pages)

### External Links (to other sites)

<http://en.wikipedia.org/wiki/Wikipedia:How_to_edit_a_page>

[More wikitext examples](http://meta.wikimedia.org/wiki/Help:Wikitext_examples) (to name a link use [URL space name])

---

---

Notes on preprocessor directives in .sqf files (WIP for wiki page):

Linky: <http://www.cplusplus.com/doc/tutorial/preprocessor.html>

NOTE: all preprocessor directives are run BEFORE the script is run. So you can't expect it to read the value of variables, for example. Preprocessing basically just does find, replace, and paste operations in your code.

---

Macro definitions (#define, #undef): these work as described. Note that the two special operators (# and #) work as well.

---

When including defines in defines, the # operator works after expanding all defines. For example:

1. define fn_myfunc compile preprocessfile 'myfile.sqf'
2. define addquotes(x) #x

addquotes(call fn_myfunc)
result is: "call compile preprocessfile 'myfile.sqf'"

Multi-line notes:

To spread a define across mult lines, add \ at the end of each line (save the last). Example:

1. define whatever \

```
   dosomething; \
   dosomething else
```

Comments:

Comments work at the end of single line defines, but not multi-line defines. Example:

1. define something "whatever" //comment

(this works)

1. define something \ //comment

"whatever"
(this doesn't work!!!)

Nested defines:

Defines can be nested in each other, and they are all expanded. You can't seem to put a multi-line define inside of a multi-line define, nor can you pass a multi-line define in as a parameter of a macro.

---

Conditional inclusions (#ifdef, #ifndef, #if, #endif, #else and #elif)

---

1. ifdef, #ifndef, #endif all work in configs, and I would assume in scripts as well. I haven't verified #else #elif or #if.

---

Line control (#line)
Error directive (#error)
Pragma directive (#pragma)

---

Doesn't seem to work? At least not in scripts.

In scripts, using any unknown # directive seems to cause the entire file to be returned as empty when preprocessed. Ex: placing #asdf or #error, etc, in a script will make it turn into {} when preprocessed. When combined with #ifdef and #ifndef operators, this could be a useful feature.

Need to verify what happens in configs with this!

---

Source file inclusion (#include)

---

This obviously works, and is very useful. For example, you can make a common header file for all your scripts. In this header you can #define constants, rather than having to use variables to store them. Also very useful for #defining a descriptive name for numbers such as IDCs and array indexes.

I'm not sure about the difference between "" and <> includes. Normally I use "".

Note that the path (at least with "") is relative to the directory of the file where you issue the #include.

HOWEVER, if you put a \ slash at the beginning, the path will instead be relative to your vbs2.exe / arma.exe. In this way you can include files that are directly in your install directory.

You can also #include stuff that is in addon / pbo files in this way. In this case, the path should be the path to the file when it is in your P: drive (i.e. before the pbo is packed), minus the P:. Example: "\vbs2\customer\vehicles\myvehicle\data\scripts\myscript.sqf"

---

Predefined macro names

---

__LINE__ and __FILE__ both WORK when used in .sqf! Very cool!

The others don't work though. I need to check to see if these work in configs.

Configs have the __EXEC and __EVAL macros predefined. These macros allow the use of variables and simple scripting expressions within configs (string concatenation, while loops, math operations, etc). See other wiki for documentation on these. These macros do NOT work in scripts! These macros work even if the config isn't cfgConverted.

Retrieved from "<https://community.bistudio.com/wiki?title=User:General_Barron/Sandbox&oldid=290489>"

[Category](offline_stub "Special:Categories"):

* [Sandbox](offline_stub "Category:Sandbox")