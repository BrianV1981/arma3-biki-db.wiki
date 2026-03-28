From Bohemia Interactive Community

(Redirected from [Arma 2 OA: Combined Operations Lite](index "Arma 2 OA: Combined Operations Lite"))  

Category: [Arma 2: Operation Arrowhead](offline_stub "Category:Arma 2: Operation Arrowhead")

[![bi symbol white.png](/wikidata/images/thumb/3/3c/bi_symbol_white.png/28px-bi_symbol_white.png)](Bohemia_Interactive "Bohemia Interactive")

This is an **unofficial guide** provided by community members and not done by Bohemia Interactive.  
CO Lite is still **experimental** as more feedback from people testing with the various distributions is needed.

Combined Operations (**A2:CO**) is the combination of [Operation Arrowhead](Arma_2__Operation_Arrowhead "Arma 2: Operation Arrowhead") (A2:OA) and [Arma 2](offline_stub "Category:Arma 2") (A2).
It extends it with additional content like new worlds ([Chernarus](Chernarus "Chernarus") and [Utes](Utes "Utes")) and various factions and their assets ([USMC](USMC "USMC"), [Russian Armed Forces](Russian_Armed_Forces "Russian Armed Forces"), [Chernarussian Defence Forces](Chernarussian_Defence_Forces "Chernarussian Defence Forces"), [Chernarussian Movement of the Red Star](Chernarussian_Movement_of_the_Red_Star "Chernarussian Movement of the Red Star"), [National Party](National_Party "National Party")).

**Combined Operations Lite** (also referred as **CO Lite** or **CO:L**) is the combination of OA with [Arma 2 Free](Arma_2__Free_Public_Beta "Arma 2: Free Public Beta") (A2:F). It is called *Lite* as Arma 2 Free has lower quality textures and sound files.

⚠

CO Lite allows A2:OA only owners to join A2:CO servers and therefore **unifies the multiplayer scene**.

Even for CO Full owners it might be worth considering to use. See the next section.

## Pros and cons

|  |  |
| --- | --- |
| Pros  * **More FPS**: up 5-15% for both average maximum and average minimum (see [PvPscene Benchmark Suite](http://www.editgrid.com/user/kju/PvPscene_Benchmark_Suite)) due to A2:F low resolution textures * Less texture switching due to A2:F low resolution textures * **Faster loading times** due to smaller pbo files. * **Ability to play on A2:CO servers** for people that only own A2:OA. | Cons  * Low quality textures * Lower quality sounds (though it seems hard to hear a difference) * A2:F v1.11 does not contain the addon/PBO fixes of standard A2 v1.11 |

## How to

* Bohemia Interactive Forums: [ARMA 2 Free - For Combined Ops Lite](http://forums.bistudio.com/showthread.php?t=129082)

### Basic version

1. **Get** [Arma 2 Free](Arma_2__Free_Public_Beta "Arma 2: Free Public Beta")
   1. **Download** the [ARMA2Free_setup.zip](http://www.arma2.com/free) file
   2. **Extract** the zip file to see the ARMA2Free_setup.exe
   3. **Install** the game
   4. **Get** the CD key
      1. Visit the [activation site](http://free.arma2.com/activation)
      2. Log into Steam / your Google/facebook/Live ID account
      3. As alternative [create an openID account](https://www.myopenid.com/signup) at <https://www.myopenid.com> and use the full openID URL to log in
   5. **Activate** Arma 2 Free with the CD key
2. **Combine** A2:OA and A2:F with the modline:

```
"-mod=c:\location\of\Arma 2 Free;..."
```

⚠

* You need provide the full link to the Arma 2 Free folder
* You need to enclose the parameter in quotes, if it contains spaces in the path.

CO Lite:

```
arma2oa.exe "-mod=c:\location\of\Arma 2 Free;Expansion"
```

With beta patch:

```
Expansion\beta\arma2oa.exe "-mod=c:\location\of\Arma 2 Free;Expansion;Expansion\beta;Expansion\beta\Expansion"
```

### Advanced version

#### Visual glitch fix

There is a small visual annoyance in the main menu created by A2:F.
This can be remedied by loading the misc_fix.pbo of A2 in a modfolder.

⚠

If you do not own A2, you could ask a friend to send you the said file and its bisign files.

* Go to .\Arma2\addons
* Select and copy the three files
  + misc_fix.pbo
  + misc_fix.pbo.bi.bisign
  + misc_fix.pbo.bi2.bisign
* To a new modfolder inside your OA game folder, like .\OA\@A2F\addons
* And add the modfolder to your modline:

```
arma2oa.exe "-mod=c:\location\of\Arma 2 Free;@A2F;Expansion;..."
```

#### Selective A2F pbo loading

⚠

This only applies for CO Full owners that want to combine A2:F to CO Lite for better performance.

Rather to use all A2:F pbos to replace the A2 pbos, you can also load only a subset of the A2:F pbos.

For example you may want to use only the vegetation and buildings pbos.

To accomplish this you copy the desired pbos and their respective bisign files to a new modfolder and load this modfolder instead of the A2:F game folder:

```
arma2oa.exe "-mod=@A2F_Subset;Expansion;..."
```

## Get CO Full

If you want to upgrade your CO Lite setup to CO Full your best option is to [buy Arma 2 on Steam](https://store.steampowered.com/app/33900/Arma_2/).

[![BuyA2co-dvdbox.png](/wikidata/images/f/f5/BuyA2co-dvdbox.png)](offline_stub)

Or [buy Combined Operations](https://store.steampowered.com/sub/4639/) itself and make your Operation Arrowhead copy a gift to a friend to convert more people to the series. :)

## Support

In case of issues, head to the BI forum and this thread:
<http://forums.bistudio.com/showthread.php?t=129154>

## Links

* [Arma 2](offline_stub "Category:Arma 2")
* [Arma 2 Free](Arma_2__Free_Public_Beta "Arma 2: Free Public Beta")
* [Arma 2: Operation Arrowhead](Arma_2__Operation_Arrowhead "Arma 2: Operation Arrowhead")
* [Arma 2 Package Combinations](Arma_2_Package_Combinations "Arma 2 Package Combinations")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Operation_Arrowhead:_Combined_Operations_Lite&oldid=353521>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Operation Arrowhead](offline_stub "Category:Arma 2: Operation Arrowhead")