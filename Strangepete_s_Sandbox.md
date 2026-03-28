From Bohemia Interactive Community

< [Strangepete](offline_stub "User:Strangepete")(Redirected from [Strangepete's Sandbox](index "Strangepete's Sandbox"))  

Category: [Sandbox](offline_stub "Category:Sandbox")

ⓘ

Some years later… we have our very own [SQFHighlighter](Extension_SQFHighlighter "Extension:SQFHighlighter") :-) - [Lou Montana](offline_stub "User:Lou Montana") ([talk](User_talk_Lou_Montana "User talk:Lou Montana")) 22:24, 9 July 2023 (CEST)

just learned about <syntaxhighlight> and geSHi Extension: <http://www.mediawiki.org/wiki/Extension:SyntaxHighlight_GeSHi>

i'd like to start working on a SQF highlight for use in the wiki, something lightweight and simple, personally i think the notepad++ syntax highlight for a3 is very clean, with minimal color use - comments, command names, strings...i'm not familiar with geshi, but it doesnt seem too hard to get a basic style formed....

one issue i'd read about, and noticed so far, is that [bracketed](offline_stub "bracketed (page does not exist)")  wiki links don't work, so this would remove any links to commands within code...not something im thrilled about - perhaps theres a way to preprocess the url before the highligher handles it, or maybe geshi allows for inserting or ignoring the appropriate code tags

geshi xml lang

```
<?xml version="1.0" encoding="utf-8" ?>
<Project name="Any Name">
	<Package name="Mission One">
		<Container name="Some Words">
			<Key ID="str_myTag_Yes">
				<Original>yes</Original>
			</Key>
		</Container>
		<Container name="Another Container">
			<Key ID="str_myTag_structured">
				<Original>Some text &amp;lt;t color='%1'&amp;gt;%2&amp;lt;/t&amp;gt;</Original>
			</Key>
		</Container>
	</Package>
</Project>
```

based off submission on mediaWiki: <http://www.mediawiki.org/wiki/Extension_talk:SyntaxHighlight_GeSHi>

some Template ideas (using language 'c'):

[![Best Practice](/wikidata/images/thumb/c/c0/Ico_ok.png/22px-Ico_ok.png)](offline_stub "Best Practice")

Good Practice:

```
//str_myTag_teamKillers:	<English>&amp;lt;t color='#dd1111'&amp;gt;Team Killing is NOT Tolerated&amp;lt;/t&amp;gt;&amp;lt;/ br&amp;gt; and will result in a Permanent Ban!</English>

// Server
if ( [[isServer]] ) then {
	["str_myTag_teamKillers","TAG_fnc_localHint"] [[call]] [[BIS_fnc_MP]];
};
```

[![Bad Practice](/wikidata/images/thumb/f/f6/Ico_none.png/22px-Ico_none.png)](offline_stub "Bad Practice")

Bad Practice:

```
//str_myTag_teamKillers:	<English>&amp;lt;t color='#dd1111'&amp;gt;Team Killing is NOT Tolerated&amp;lt;/t&amp;gt;&amp;lt;/ br&amp;gt; and will result in a Permanent Ban!</English>

// Server
if ( [[isServer]] ) then {
	["str_myTag_teamKillers","TAG_fnc_localHint"] [[call]] [[BIS_fnc_MP]];
};
```

I think i prefer this:

[![Best Practice](/wikidata/images/thumb/c/c0/Ico_ok.png/22px-Ico_ok.png)](offline_stub "Best Practice")

Good Practice:

```
//str_myTag_teamKillers:	<English>&amp;lt;t color='#dd1111'&amp;gt;Team Killing is NOT Tolerated&amp;lt;/t&amp;gt;&amp;lt;/ br&amp;gt; and will result in a Permanent Ban!</English>

// Server
if ( [[isServer]] ) then {
	["str_myTag_teamKillers","TAG_fnc_localHint"] [[call]] [[BIS_fnc_MP]];
};
```

[![Bad Practice](/wikidata/images/thumb/f/f6/Ico_none.png/22px-Ico_none.png)](offline_stub "Bad Practice")

Bad Practice:

```
//str_myTag_teamKillers:	<English>&amp;lt;t color='#dd1111'&amp;gt;Team Killing is NOT Tolerated&amp;lt;/t&amp;gt;&amp;lt;/ br&amp;gt; and will result in a Permanent Ban!</English>

// Server
if ( [[isServer]] ) then {
	["str_myTag_teamKillers","TAG_fnc_localHint"] [[call]] [[BIS_fnc_MP]];
};
```

[![Best Practice](/wikidata/images/thumb/c/c0/Ico_ok.png/22px-Ico_ok.png)](offline_stub "Best Practice")

Best Practice:

```
// some code
doThings;
```

Maybe an explanation why, or a reference

```
// or more code
```

[![Bad Practice](/wikidata/images/thumb/f/ff/Stop_hand.png/25px-Stop_hand.png)](offline_stub "Bad Practice")

**Catastrophically Stupid:**

```
stupidCode;
```

Example 2:
`Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.`

Retrieved from "<https://community.bistudio.com/wiki?title=User:Strangepete/Sandbox&oldid=343690>"

[Category](offline_stub "Special:Categories"):

* [Sandbox](offline_stub "Category:Sandbox")