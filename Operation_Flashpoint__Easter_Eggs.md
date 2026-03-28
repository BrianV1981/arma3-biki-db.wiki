From Bohemia Interactive Community

Categories: [Operation Flashpoint](offline_stub "Category:Operation Flashpoint")[Easter Eggs](offline_stub "Category:Easter Eggs")

In Operation Flashpoint and Operation Flashpoint: Resistance there are quite a few [Easter Eggs](offline_stub "Category:Easter Eggs") to be found.

## Christmas Trees

[![](/wikidata/images/thumb/6/6a/EveronEj53.jpg/150px-EveronEj53.jpg)](offline_stub)

Christmas Tree Easter Egg

The most popular Easter egg in **Operation Flashpoint** are the Christmas trees. When your computer clock changes to December 25th the small spruce trees in OFP light up like Christmas trees with nice presents and decorations. See code below for a config.cpp to access this model.

```
class CfgPatches
{
	class TAG_xmastree
	{
		units[] = { "xmastree" };
		weapons[] = {};
		requiredVersion = 1.07;
	};
};

class CfgVehicles
{
	class All {};
	class AllVehicles : All {};
	class Land : AllVehicles {};
	class Static : Land {};
	class xmastree : Static
	{
		scope = 2; // public - what makes it available in the editor
		hideUnitInfo = 1;
		cost = 0;
		vehicleClass = "Support";
		setdammage = 0;
		mapSize = 1;
		displayName = "Christmas Tree";
		model = pa_sx; // the Easter Egg model
	};
};
```

## Lenin photo in guardpost

[![](/wikidata/images/thumb/d/d2/MaldenFi17.jpg/150px-MaldenFi17.jpg)](offline_stub)

Lenin Easter Egg

In the guardpost building you can see through a small opening, a photo of [Lenin](https://en.wikipedia.org/wiki/Vladimir_Lenin) on the wall.

## Poster of Stalin

[![](/wikidata/images/thumb/b/be/Stalin.jpg/150px-Stalin.jpg)](offline_stub)

Stalin Easter Egg

In the barracks buildings found on [Kolgujev](Kolgujev "Kolgujev"), in the hallway you can see posters hanging and one of them is a picture of [Stalin](https://en.wikipedia.org/wiki/Josef_Stalin).

## Static Artillery

[![](/wikidata/images/thumb/b/ba/arty.jpg/150px-arty.jpg)](offline_stub)

Artillery Easter Egg

Perhaps this object is just decoration or did **BI** plan to have it in OFP but was not able to finish it in time? We will never know. You can view the site at grid HE77 on [Everon](Everon "Everon").

## Man with Briefcase?

[![](/wikidata/images/thumb/e/e3/Bistudio_egg.jpeg/150px-Bistudio_egg.jpeg)](offline_stub)

Special BIS page

[Maruk](offline_stub "User:Maruk") hinted to the community about a **Man** with *Briefcase* in their site? What kind of secret is hidden behind this?
*Maruks post* (dead link)

## Hummer with names above wheels

Above the wheels of the Hummer you can see **"DnA"**, **"Sith"**, **"AnG"** & **"rUiZ"**(?) written on it. These are the names of some of the developers for BI.

## Mysterious Stonehenge

[![](/wikidata/images/thumb/1/14/ofp.egg.stonehenge.jpg/150px-ofp.egg.stonehenge.jpg)](offline_stub)

Malden Stonehenge

[Nogova](Nogova "Nogova") and [Malden](Malden "Malden") each have their own, what appear to be Stonehenges, how did they get there?
(Nogova: BB14 & BB15 / Malden: EF20)

## Nogova Gas Station

This one is quite scary, you can see an evil smiling face on the poster between the pumps, with some czech text on it (english translation of that text is: "You'll be blissful only with us."). Name of the gas company is also parody to real czech company, [Benzina](http://www.benzina.cz/html/). The evil smiling face is actually a [BI](BI "BI") employee, Viktor Bocan.

## Elevator Shaft Text

[![](/wikidata/images/thumb/a/a1/OFP-R_Easter_Egg_Nogova_elevator_shaft_1.jpg/150px-OFP-R_Easter_Egg_Nogova_elevator_shaft_1.jpg)](offline_stub)

Graffiti

As you reach to top of the highest apartment building you can see something written on the wall in the elevator shaft.

Retrieved from "<https://community.bistudio.com/wiki?title=Operation_Flashpoint:_Easter_Eggs&oldid=352253>"

[Categories](offline_stub "Special:Categories"):

* [Operation Flashpoint](offline_stub "Category:Operation Flashpoint")
* [Easter Eggs](offline_stub "Category:Easter Eggs")