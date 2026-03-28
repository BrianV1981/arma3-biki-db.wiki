From Bohemia Interactive Community

(Redirected from [Scalar](index "Scalar"))  

Category: [Data Types](offline_stub "Category:Data Types")

A number is, depending on scope, either a [single precision floating-point number](https://en.wikipedia.org/wiki/Single-precision_floating-point_format) (when talking about scripting) or a range of numerical types when talking about config context.

## Scripting

In [SQF](SQF_Syntax "SQF Syntax"), there are multiple accepted number formats.
However, all of them will result in the same SCALAR ([typeName](typeName "typeName")) value type **as long as they remain within float range**;

Infinity string representation

| Value | Before [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") | Since [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") |
| --- | --- | --- |
| +Inf | 1.#INF | inf |
| -Inf | -1.#INF | -inf |

The **largest positive** number that can be achieved is 3.4028235e38 and the **largest negative** is -3.4028235e38.
It is possible to generate positive or negative infinity values using either 1e39 or -1e39, both being of "NaN" [typeName](typeName "typeName").

To check if a number is finite one can use the [finite](finite "finite") operator.

ⓘ

Regex to match all numbers in [SQF](SQF_Syntax "SQF Syntax") is (((\$|0x)[0-9a-fA-F]+)|(\.[0-9]+))|(\b[0-9]+(\.[0-9]+|[eE][-+]?[0-9]+)?)\b

⚠

Due to technical limitations, the precision of floating-point numbers is limited. Please refer to [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754) for more info about the technical details.

### Decimal (Base 10)

A decimal number is your normal 0.5 syntax stuff with one extra: You may omit the initial pack of digits.

Some Examples would be:

* 5.197
* 0.47
* 16.0
* .8314
* 12345

A regex catching these kind of numbers could look like this ((\.[0-9]+)|(\b[0-9]+(\.[0-9]+)?))\b

#### Scientific Notation

The [Scientific Notation](https://en.wikipedia.org/wiki/Scientific_notation) is a way of expressing numbers that are too big or too small to be conveniently written in decimal form.

It starts of like a normal decimal and then gets expressed by an E (Not case-sensitive, thus e is also valid) followed by an **optional** + or - sign and ends with a range of digits.

Some examples would be:

* 1.23E4 ⇔ 1.23 ⋅ 104  ⇔ 12300
* 5e-2 ⇔ 5 ⋅ 10-2 ⇔ 0.05

A regex catching these kind of numbers could look like this ([0-9]+.)?[0-9]+[eE][+-]?[0-9]+

### Hexadecimal (Base 16)

In [SQF](SQF_Syntax "SQF Syntax"), [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) (also base 16, or hex) is a positional numeral system with a base of 16.
They start either with 0x or with a single $.

This gets followed by one of the following characters: 0 1 2 3 4 5 6 7 8 9 A B C D E F.  
Note that casing does not matter, thus both 0xa and 0xA are valid.

Some Examples would be:

* 0xa5
* $5C
* $FFFFFF
* 0x123ABC

A regex catching these kind of numbers could look like this ((\$|0x)[0-9a-fA-F]+)\b

## Config

Unlike scripting, configs actually do allow for multiple number types (Integer, [Float](Float "Float"), etc). They are properly stored with their corresponding type in mind.

ⓘ

In a config, a Number can also mean a [Boolean](Boolean "Boolean"): in [Description.ext](Description.ext "Description.ext") for example, `disabledAI = 1;` means [true](true "true").

```
class MyClass
{
	myInt = 1;		// integer
	myFloat = 0.01;	// float
};

// description.ext example
disabledAI = 1;		// boolean: 0 = false, everything else = true (usually 1)
```

## Floating-point Precision

Humans are typically used to performing mathematical calculations on the set of *real numbers* (ℝ). There are no gaps between real numbers, i.e. there is always another real number between two real numbers. However, as mentioned above, every number in scripting is a *floating-point number*. Because any given floating-point number can only consist of a finite amount of bits (a computer's memory is finite after all), any given floating-point format can only represent a finite amount of distinct numbers. Consequently, there are gaps between floating-point numbers.

This induces the following problem: There are real numbers that the computer does not have a binary representation for (and that it therefore can not work with) because there is no representation for these numbers in the specific floating-point format used by the computer. Of course, by extension, this also applies to the [Real Virtuality](Real_Virtuality "Real Virtuality") Engine - there are real numbers that it does not have a representation for.

This issue is dealt with by rounding to the nearest number that can actually be represented as a floating-point number.

| n ∈ ℝ | n in Arma 3 (value of n <toFixed> 20) |
| --- | --- |
| 0 | 0.00000000000000000000 |
| 1 | 1.00000000000000000000 |
| 1.1 | 1.10000002384185790000 |
| 2.5 | 2.50000000000000000000 |
| 2.51 | 2.50999999046325680000 |

Unfortunately, this rounding introduces a new problem in the form of unexpected, seemingly erroneous behaviour: For instance, despite being entirely correct mathematically, the expression 0.3 [+](_) 0.4 [==](a____b) 0.7 surprisingly returns [false](false "false") in Arma 3. In order to understand why this happens, examine the evaluation of the expression step by step:

1. The 0.3 from the source code has to be rounded to 0.30000001192092896
2. The 0.4 from the source code has to be rounded to 0.40000000596046448
3. Now the addition can be performed: 0.30000001192092896 + 0.40000000596046448 = 0.70000004768371582  
   (that is the result with floating-point arithmetic; the result of the same addition in ℝ is 0.70000001788139344)
4. The 0.7 from the source code has to be rounded to 0.69999998807907104
5. Finally, the comparison 0.70000004768371582 [==](a____b) 0.69999998807907104 returns [false](false "false")

To add to the confusion, 0.3 [+](_) 0.4 will actually output 0.7 in the [Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console") or when used with commands like [hint](hint "hint") or [systemChat](systemChat "systemChat") - that is because numbers are rounded yet again when they are converted to [String](String "String") for the output. If this needs to be avoided, the [toFixed](toFixed "toFixed") command can be used to obtain the accurate value of a number.

Floating-point formats are designed so that the density of floating-point numbers is highest around the number zero. Accordingly, there are more floating-point numbers between 0 and 1 than there are between 100,000 and 100,001. As such, the gaps between consecutive floating-point numbers with small absolute values are also small, while the gaps between consecutive floating-point numbers with large absolute values become increasingly larger. For instance, the next larger floating-point number after 87,654,320 is 87,654,328 in Arma 3.

### Consequences

* Fractional floating-point numbers should not be compared for exact equality. Instead, one should check the distance (i.e. absolute difference) between the numbers. Numbers can then be considered equal if the distance between them is smaller than some threshold (e.g. 0.000001). Consequently, expressions like 0.3 [+](_) 0.4 [==](a____b) 0.7 should be replaced with expressions such as _res [=](a___b) 0.3 [+](_) 0.4; <abs> (_res <-> 0.7) [<](a_less_b) 0.000001.  
  Note that this is only necessary if fractional numbers are involved; if only whole numbers are involved, this procedure is not necessary.
* Large numbers can not always be incremented / decremented. For example, 87654320 [+](_) 1 returns 87,654,320 because any real number between 87,654,316 and 87,654,324 has to be rounded to 87,654,320 in Arma 3.

## String Number Formats

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
Some config entries or script parameters support receiving numbers as a string.  
These string formats are Case-Sensitive!

### Time

Specifies a time duration.  
Time also supports decimals like "0.5s".

Supported variants:

```
"5ns" // Nanoseconds
"5us" // Microseconds
"5ms" // Milliseconds
"5s" // Seconds
"5m" // Minutes
"5h" // Hours
"5d" // Days
"5fps" // Duration of one frame at specified frames per second rate (5fps = 1000ms/5 = 200ms = 0.2s)
```

### Data Size

Specifies some amount of data in bytes.
Does not support decimals like "0.5MB", only whole numbers like "500KB" are supported.

Supported variants:

```
"5B" // bytes
"5KB" // Kilobytes
"5MB" // Megabytes
"5GB" // Gigabytes
"5TB" // Terabytes
"5KiB" // Kibibytes
"5MiB" // Mebibytes
"5GiB" // Gibibytes
"5TiB" // Tibibytes
```

### Data Transfer rate

Specifies a data transfer rates in Bytes or Bits per second
Does not support decimals like "0.5Mbps", only whole numbers like "500kbps" are supported.

Supported variants:

```
"5bps" // Bits per second
"5kbps" // Kilobits per second
"5Mbps" // Megabits per second
"5Gbps" // Gigabits per second
"5bit/s" // Bits per second
"5kbit/s" // Kilobits per second
"5Mbit/s" // Megabits per second
"5Gbit/s" // Gigabits per second

"5Kibps" // Kibibits per second
"5Mibps" // Mebibits per second
"5Gibps" // Gibibits per second
"5Kibit/s" // Kibibits per second
"5Mibit/s" // Mebibits per second
"5Gibit/s" // Gibibits per second

"5kB/s" // Kilobytes per second
"5MB/s" // Megabytes per second
"5GB/s" // Gigabytes per second

"5KiB/s" // Kibibytes per second
"5MiB/s" // Mebibytes per second
"5GiB/s" // Gibibytes per second
```

Retrieved from "<https://community.bistudio.com/wiki?title=Number&oldid=373155>"

[Category](offline_stub "Special:Categories"):

* [Data Types](offline_stub "Category:Data Types")