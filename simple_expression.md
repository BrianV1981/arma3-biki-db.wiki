From Bohemia Interactive Community

(Redirected from [simple expression](index "simple expression"))  

Categories: [ArmA: Armed Assault: Editing](offline_stub "Category:ArmA: Armed Assault: Editing")[Arma 2: Editing](offline_stub "Category:Arma 2: Editing")[Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

ⓘ

Simple expressions are not as flexible as normal scripts, but they are compiled for a very efficient execution.

## Available Operators

|  |  |
| --- | --- |
| randomGen a | random value from 0 to *a* (randomGen 5) |
| randomGen expr | random value from 0 to expression value (randomGen daylight) |
| *a* factor [*x*,*y*] | factor is the same as interpolate only output range is fixed and capped to 0...1 (or 1...0 if input range is reversed) if *x*<*y* then *a*<*x*: 0, *a*>*y*: 1 if *x*>*y* then *a*>*x*: 0, *a*<*y*: 1 |
| *a* interpolate [*xFrom*,*xTo*,*resFrom*,*resTo*] | Introduced in Arma 2 1.05. interpolate result based on input value. Equivalent to x factor [xFrom,xTo] * (resTo-resFrom) + resFrom |
| *a* min *b* | see [min](min "min") |
| *a* max *b* | see [max](max "max") |
| *a* - *b* | see [a-b](a_-_b "a - b") |
| *a* + *b* | see [a+b](a_plus_b "a plus b") |
| *a* * *b* | see [a*b](a___b "a * b") |
| *a* / *b* | see [a/b](a___b "a / b") (for A3, not sure if others) |
| abs *a* | see [abs](abs "abs") (introduced in Arma 3 patch 1.68) |
| x envelope [a,b,c,d] | trapezoid envelope with output <0;1> (substitution for "(v factor(a,b))*(v factor(d,c))" (Since Arma 3 1.67)    envelope graph |
| *a* > *b* | see [a > b](a_greater_b "a greater b"). Returns 1 and 0 rather than true and false. |
| *a* < *b* | see [a < b](a_less_b "a less b"). Returns 1 and 0 rather than true and false. |
| *a* >= *b* | see [a >= b](a_greater__b "a greater= b"). Returns 1 and 0 rather than true and false. |
| *a* <= *b* | see [a <= b](a_less__b "a less= b"). Returns 1 and 0 rather than true and false. |

Description: *a*,*b* can be any simple expression. *x*,*y* can be a constant expression only (i.e. expression with a type [Number](Number "Number")).

Since Arma 3 1.67 the following operators are also available (v ... controller value):

* abs(v) - absolute value
* sqr(v) - square value
* sqrt(v) - square root value
* pow(v, a) - power

## SQF Equivalent of factor

SQF_fnc_factor [=](a___b)
{
<private> _fnc_interpolateCommon [=](a___b)
{
<params> ["_c", "_cMin", "_cMax", "_vMin", "_vMax"];
<if> (_c [<](a_less_b) _cMin) <exitWith> { _vMin };
<if> (_c [>](a_greater_b) _cMax) <exitWith> { _vMax };
(_c <-> _cMin) [*](a___b) (1 [/](a___b) (_cMax <-> _cMin)) [*](a___b) (_vMax <-> _vMin) [+](_) _vMin
};
<params> ["_c", "_cMin", "_cMax"];
<if> (_cMin [<](a_less_b) _cMax) <then>
{
[_c, _cMin, _cMax, 0, 1] <call> _fnc_interpolateCommon
}
<else>
{
[_c, _cMax, _cMin, 1, 0] <call> _fnc_interpolateCommon
};
};

Example:

[0.2, 0.1, 0.7] <call> SQF_fnc_factor; // 0.166667

## SQF Equivalent of interpolate

SQF_fnc_interpolate [=](a___b)
{
<private> _fnc_interpolateCommon [=](a___b)
{
<params> ["_c", "_cMin", "_cMax", "_vMin", "_vMax"];
<if> (_c [<](a_less_b) _cMin) <exitWith> { _vMin };
<if> (_c [>](a_greater_b) _cMax) <exitWith> { _vMax };
(_c <-> _cMin) [*](a___b) (1 [/](a___b) (_cMax <-> _cMin)) [*](a___b) (_vMax <-> _vMin) [+](_) _vMin
};
<params> ["_c", "_cMin", "_cMax", "_vMin", "_vMax"];
<if> (_cMin [<](a_less_b) _cMax) <then>
{
[_c, _cMin, _cMax, _vMin, _vMax] <call> _fnc_interpolateCommon
}
<else>
{
[_c, _cMax, _cMin, _vMax, _vMin] <call> _fnc_interpolateCommon
};
};

Example:

[0.2, 0.1, 0.7, 0, 100] <call> SQF_fnc_interpolate; // 16.6667

## SQF Equivalent of envelope

SQF_fnc_envelope [=](a___b)
{
<private> _fnc_interpolateCommon [=](a___b)
{
<params> ["_c", "_cMin", "_cMax", "_vMin", "_vMax"];
<if> (_c [<](a_less_b) _cMin) <exitWith> { _vMin };
<if> (_c [>](a_greater_b) _cMax) <exitWith> { _vMax };
(_c <-> _cMin) [*](a___b) (1 [/](a___b) (_cMax <-> _cMin)) [*](a___b) (_vMax <-> _vMin) [+](_) _vMin
};
<params> ["_x", "_a", "_b", "_c", "_d"];
<private> _ret [=](a___b) 0;
<if> ([_x](Magic_Variables#x) [>](a_greater_b) _a [&&](a____b) [_x](Magic_Variables#x) [<](a_less_b) _d) <then>
{
<private> _v [=](a___b) [[_x](Magic_Variables#x), _a, _b, 0, 1] <call> _fnc_interpolateCommon;
<if> (_v [>](a_greater_b) 0) <then> { _ret [=](a___b) _v [*](a___b) ([[_x](Magic_Variables#x), _c, _d, 1, 0] <call> _fnc_interpolateCommon) };
};
_ret
};

Example:

[0.5, 0.1, 0.3, 0.7, 0.9] <call> SQF_fnc_envelope; // 1

## Simple Expressions - How do they work?

**The following is an example taken from the [Eden Editor: Entity Context Menu](Eden_Editor__Entity_Context_Menu "Eden Editor: Entity Context Menu").**

**Example:**

```
conditionShow = "hoverObjectCanFly * (1 - hoverObjectFlying)";
```

Entry will only show if the object you are hovering over can fly and the object isn't flying.

**Let's take a closer look at the example.**

hoverObjectCanFly and hoverObjectFlying are two boolean values, which can either be [true](true "true") (1) or [false](false "false") (0).

If hoverObjectCanFly is [true](true "true") (1) and hoverObjectFlying is [false](false "false") (0) the resulting equation looks like this:

```
1 * (1-0) = x
1 * 1 = x
x = 1
```

The result will be [true](true "true") (1), therefore the entry will be shown.

Retrieved from "<https://community.bistudio.com/wiki?title=Simple_Expression&oldid=352181>"

[Categories](offline_stub "Special:Categories"):

* [ArmA: Armed Assault: Editing](offline_stub "Category:ArmA: Armed Assault: Editing")
* [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")
* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")