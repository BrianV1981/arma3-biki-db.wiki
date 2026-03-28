From Bohemia Interactive Community

Category: [Syntax](offline_stub "Category:Syntax")

[SQF Syntax](SQF_Syntax "SQF Syntax") has been introduced in Operation Flashpoint: Resistance v1.85 and is the Arma series' main scripting language until Arma 3.
The main differences with [SQS Syntax](SQS_Syntax "SQS Syntax") are:

* **[execVM](execVM "execVM")** is used (instead of [exec](exec "exec") for SQS)
* Every command has to end with a semicolon (;)
* the following commands disappeared:
  + [goto](goto "goto")/[#label](SQS_Syntax#Label "SQS Syntax") (Note, [#](a_hash_b "a hash b") is a command in itself in Arma 3)
  + [exit](exit "exit") - a partial SQF equivalent can be found in [exitWith](exitWith "exitWith")
* Line returns do not impact code
* SQF can return a variable, where SQS cannot

## Conversion Examples

| SQS | SQF |
| --- | --- |
| Comment | |
| ; This is a comment    ; This is a ; multiline ; comment  <comment> "this is a comment";  "this is a comment"; | // This is single-line comment  /* This is a multiline comment */  <comment> "this is a comment";  "this is a comment"; |
| Conditional Wait | |
| [@](SQS_Syntax#@)CONDITION  [@](SQS_Syntax#@) <not> <alive> <player> | <waitUntil> { CONDITION };  <waitUntil> { <not> <alive> <player> }; |
| Delay | |
| [~](SQS_Syntax#Tilde)DELAY  [~](SQS_Syntax#Tilde)5 | <sleep> DELAY;  <sleep> 5; |
| Conditional Command | |
| [?](SQS_Syntax#Conditional) CONDITION [:](SQS_Syntax#Conditional) COMMAND  [?](SQS_Syntax#Conditional) <alive> <player> [:](SQS_Syntax#Conditional) <player> <setDammage> 1 | <if> (CONDITION) <then> { COMMAND };  <if> (<alive> <player>) <then> { <player> <setDammage> 1 }; |
| Multi-Conditional Command | |
| [?](SQS_Syntax#Conditional) CONDITION [:](SQS_Syntax#Conditional) <goto> "SKIP" COMMAND_2 <goto> "END" [#](SQS_Syntax#Label)SKIP COMMAND_1 [#](SQS_Syntax#Label)END | <if> (CONDITION) <then> { COMMAND_1 } <else> { COMMAND_2 }; |
| Cycle | |
| [#](SQS_Syntax#Label)loop COMMAND [~](SQS_Syntax#Tilde)DELAY [?](SQS_Syntax#Conditional) CONDITION [:](SQS_Syntax#Conditional) <goto> "LOOP" | <while> { CONDITION } <do> { COMMAND; <sleep> DELAY; }; |
| Cycle With Step | |
| _i [=](a___b) 0 [#](SQS_Syntax#Label)LOOP COMMAND _i [=](a___b) _i [+](_) 1; [?](SQS_Syntax#Conditional) _i [<](a_less_b) COUNT [:](SQS_Syntax#Conditional) <goto> "LOOP" | <for> "_i" <from> 0 <to> COUNT -1 <do> { COMMAND; }; |
| Structured Conditional Command | |
| [?](SQS_Syntax#Conditional) VARIABLE [==](a____b) VALUE_1[:](SQS_Syntax#Conditional) <goto> "SKIP_1" [?](SQS_Syntax#Conditional) VARIABLE [==](a____b) VALUE_2[:](SQS_Syntax#Conditional) <goto> "SKIP_2" DEFAULT_COMMAND <goto> "END" [#](SQS_Syntax#Label)SKIP_1 COMMAND_1 <goto> "END" [#](SQS_Syntax#Label)SKIP_2 COMMAND_2 [#](SQS_Syntax#Label)END | <switch> (VARIABLE) <do> { <case> VALUE_1[:](a___b) { COMMAND_1 }; <case> VALUE_2[:](a___b) { COMMAND_2 }; <default> { DEFAULT_COMMAND }; }; |
| Exiting | |
| [?](SQS_Syntax#Conditional) CONDITION [:](SQS_Syntax#Conditional) COMMAND_2 [?](SQS_Syntax#Conditional) CONDITION [:](SQS_Syntax#Conditional) <exit> COMMAND_1 | <if> (CONDITION) <exitWith> { COMMAND_2; }; COMMAND_1; |

## See Also

* [SQF Syntax](SQF_Syntax "SQF Syntax")
* [SQS Syntax](SQS_Syntax "SQS Syntax")
* [Introduction to Arma Scripting](Introduction_to_Arma_Scripting "Introduction to Arma Scripting")

Retrieved from "<https://community.bistudio.com/wiki?title=SQS_to_SQF_conversion&oldid=377918>"

[Category](offline_stub "Special:Categories"):

* [Syntax](offline_stub "Category:Syntax")