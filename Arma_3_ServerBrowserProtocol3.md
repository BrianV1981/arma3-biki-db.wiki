From Bohemia Interactive Community

(Redirected from [Arma 3 ServerBrowserProtocol3](index "Arma 3 ServerBrowserProtocol3"))  

Category: [Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")

[STEAMWORKSquery](Arma_3__STEAMWORKSquery "Arma 3: STEAMWORKSquery") Server Browser Protocol

[![WMSBPv3 02.png](/wikidata/images/c/c7/WMSBPv3_02.png)](offline_stub)

### DLC Flags

Bytes 4 and 5 are used for flags:

| DLC | Flag |
| --- | --- |
| [Arma 3 Karts](Arma_3_Karts "Arma 3 Karts") | 0x0001 |
| [Arma 3 Marksmen](Arma_3_Marksmen "Arma 3 Marksmen") | 0x0002 |
| [Arma 3 Helicopters](Arma_3_Helicopters "Arma 3 Helicopters") | 0x0004 |
| [Arma 3 Zeus](Arma_3_Zeus "Arma 3 Zeus") | 0x0008 |
| [Arma 3 Apex](Arma_3_Apex "Arma 3 Apex") | 0x0010 |
| [Arma 3 Jets](Arma_3_Jets "Arma 3 Jets") | 0x0020 |
| [Arma 3 Laws of War](Arma_3_Laws_of_War "Arma 3 Laws of War") | 0x0040 |
| *Argo* | *0x0080* |
| [Arma 3 Tac-Ops Mission Pack](Arma_3_Tac-Ops_Mission_Pack "Arma 3 Tac-Ops Mission Pack") | 0x0100 |
| [Arma 3 Tanks](Arma_3_Tanks "Arma 3 Tanks") | 0x0200 |
| [Arma 3 Contact](Arma_3_Contact "Arma 3 Contact") | 0x0400 |
| Enoch | 0x0800 |

### Data Types

| Field | Format |
| --- | --- |
| Version | int |
| Difficulty | short |
| AI Level | short |
| Mods count | unsigned char |
| Mods Steam ID length | unsigned char |
| Mods Steam ID | unsigned long |
| Name length | unsigned char |

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_ServerBrowserProtocol3&oldid=377220>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")