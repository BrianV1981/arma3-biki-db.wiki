From Bohemia Interactive Community

Category: [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")

This page provides some insights into what it means to try and write code in a positive way, with the least negation as possible.

## Overview

Code negation is (usually) using [not](not "not") (in [SQF](SQF_Syntax "SQF Syntax")/[SQS](SQS_Syntax "SQS Syntax")) or ! (in both [SQF](SQF_Syntax "SQF Syntax")/[SQS](SQS_Syntax "SQS Syntax") and [Enforce](DayZ_Enforce_Script_Syntax "DayZ:Enforce Script Syntax") [Script](offline_stub "Category:Arma Reforger/Modding/Scripting/Guidelines")); all in all, it is about searching for the opposite of what one wants. Examples:

| SQF | Enforce Script |
| --- | --- |
| <if> (<not> <alive> <player>) <then> { <hint> "you are dead"; } <else> { <hint> "you are alive"; }; | if (value < minValue) { Print("Value is invalid"); } else { Print("Value is valid"); } |

Research[[1]](#cite_note-1)
has[[2]](#cite_note-2)
shown[[3]](#cite_note-3)
that **negation** in general (not just in code but also in reading, teaching etc) makes processing sentences more difficult for the human brain, making its message less impactful
(although not in all cases[[4]](#cite_note-4)).

## Examples

| Do | Don't |
| --- | --- |
| // this is called [Early Return](https://dev.to/arikaturika/one-concept-a-day-early-return-pattern-in-javascript-3pol) / [Bouncer](https://szymonkrajewski.pl/why-should-you-return-early/) pattern <if> (<isNull> _control1) <exitWith> {}; <if> (<isNull> _control2) <exitWith> {}; <if> (<isNull> _control3) <exitWith> {}; // do something | <if> (<not> <isNull> _control1) <then> { <if> (<not> <isNull> _control2) <then> { <if> (<not> <isNull> _control3) <then> { // finally do something // <- this is called Hadouken code style as per // the [shape](https://www.reddit.com/r/ProgrammerHumor/comments/27yykv/indent_hadouken/) drawn by the brackets }; }; }; |
| // whenever possible without rewriting everything // or doubling the methods, of course if (unit.IsAlive() && unit.IsInjured()) DoHealThing();    // alternatively if (unit.IsDead()) DoDeathThing(); else if (unit.IsPerfectHealth()) DoPerfectThing(); else // injured DoHealThing(); | // sometimes, only negative methods are available if (!unit.IsPerfectHealth() && !unit.IsDead()) DoHealThing(); |

## Counter Examples

As most if not all rules of development, this rule is a rule of thumb that is **not** to be enforced at all cost.

| Don't | Do |
| --- | --- |
| <if> (<isNull> _control) <then> { } <else> { <systemChat> "the control exists"; }; // or, even more convoluted and less performance-friendly <if> (<str> _control <find> "NULL" [==](a____b) -1) <then> { <systemChat> "the control exists"; }; | <if> (<not> <isNull> _control) <then> // neater { <systemChat> "the control exists"; }; |
| if (m_aElements.Count() > 0) Print("There are elements!"); // note that in some cases, storing the count in a variable // saves further calculations in below code | if (!m_aElements.IsEmpty()) Print("There are elements!"); |

## See Also

* [Code Optimisation](Code_Optimisation "Code Optimisation")
* [Mission Optimisation](Mission_Optimisation "Mission Optimisation")
* [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting")

1. [↑](#cite_ref-1) <https://www.researchgate.net/publication/10733819_Effects_of_Negation_and_Situational_Presence_on_the_Accessibility_of_Text_Information>
2. [↑](#cite_ref-2) <https://www.researchgate.net/publication/221438570_Some_Issues_on_Detecting_Negation_from_Text>
3. [↑](#cite_ref-3) <https://medium.com/@Cuadraman/why-to-stop-writting-negavite-code-af5ffb17195>
4. [↑](#cite_ref-4) <https://www.psychologicalscience.org/news/releases/true-or-false-how-our-brain-processes-negative-statements.html>

Retrieved from "<https://community.bistudio.com/wiki?title=Code_Positivity&oldid=376868>"

[Category](offline_stub "Special:Categories"):

* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")