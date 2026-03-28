From Bohemia Interactive Community

Category: [Arrays](offline_stub "Category:Arrays")

Color is [a format](offline_stub "Category:Arrays") of an [Array](Array "Array"),
namely an [Array](Array "Array") of [Numbers](Number "Number") in format [r, g, b] or [r, g, b, a], values ranging from 0 to 1.

* **r** is the intensity of **r**ed,
* **g** is the intensity of **g**reen,
* **b** is the intensity of **b**lue
* **a**, if present, is **a**lpha (opacity). An alpha value of 0 means totally transparent and a value of 1 means totally opaque.

ⓘ

In config, the color array respects the RGBA format, only it is encapsulated by curly braces:

```
myColor[] = { 1, 1, 1, 1 };
```

## Examples

| Colour | [SQF](SQF_Syntax "SQF Syntax") Array | HTML | Render |
| --- | --- | --- | --- |
| Mauve purple | [0.3, 0.3, 0.5, 1] | ``` #4D4D80 ``` |  |
| White | [1, 1, 1, 1] | ``` #FFFFFF ``` |  |
| Camo green | [0, 0.2, 0, 1] | ``` #003300 ``` |  |
| Rust orange | [0.73, 0.24, 011, 1] | ``` #BA3D1C ``` |  |

Retrieved from "<https://community.bistudio.com/wiki?title=Color&oldid=376825>"

[Category](offline_stub "Special:Categories"):

* [Arrays](offline_stub "Category:Arrays")