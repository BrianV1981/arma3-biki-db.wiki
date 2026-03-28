From Bohemia Interactive Community

Categories: [Real Virtuality File Formats](offline_stub "Category:Real Virtuality File Formats")[Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")[Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50") same-file support  
[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00") full support

The `array[] += {}` syntax allows to add items to an existing array inherited from the direct parent.

⚠

* This syntax has limitations in inheritance - see [Limitations](#Limitations).
* This syntax should **not** be used in [Description.ext](Description.ext "Description.ext") - only in modded [config.cpp](Config.cpp_bin_File_Format "Config.cpp/bin File Format").

## Usage

```
class A
{
	array[] = { any, thing };
};

class B : A
{
	array += { more, Bstuff };
};

class C : A // inherits from A, -not- B
{
	array += { other, Cstuff };
};
```

## Limitations

Only **direct inheritance** of an explicitly-stated array works. The following cases do **not** work:

|  |  |
| --- | --- |
| ``` class A { array[] = { any, thing }; }; class B : A {}; class C : B // inherits from B which inherits from A (without changes) { 	array[] += { wont, work }; // result: array[] = { wont, work }; }; ``` | ``` class A { array[] = { any, thing }; }; class B : A { array[] += { more, stuff }; }; class C : B // inherits from B which inherits from A (with += changes) { 	array[] += { wont, work }; // result: array[] = { wont, work }; }; ``` |

Retrieved from "<https://community.bistudio.com/wiki?title=Array%2B%3D&oldid=373440>"

[Categories](offline_stub "Special:Categories"):

* [Real Virtuality File Formats](offline_stub "Category:Real Virtuality File Formats")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")