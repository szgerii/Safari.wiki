
| Hét | Kommunikáció   | Motiváció   | Munkamegosztás   | Elkészültség    | Hiányzó |
|-----|----------------|------------ |----------------  |---------------- |-------- |
| 1.  | -              | -           | -                | -               | -       |
| 2.  | 4              | 5           | 5                | 30%             | -       |
| 3.  | 5              | 5           | 5                | 70%             | -       |
| 4.  | -              | -           | 5                | 100%            | -       |
| 5.  | 4              | 5           | 5                | 30%             | -       |
| 6.  | 4              | 5           | 5                | 60%             | -       |
| 7.  | 5              | 5           | 5                | 100%            | -       |
| 8.  | 5              | 5           | 5                | 30%             | -       |
| 9.  | 5              | 5           | 5                | 50%             | -       |
| 10. | 5              | 5           | 5                | 70%             | Sz. Geri|
| 11. |  -             |  -          | -                | -               | -       |
| 12. | 5              | 5           | 5                | 90%             |  -      |
| 13. | 5              | 5           | 5                | 70%             |  Andris |
| 14. |  -             |  -          | 5                | 100%            |  -      |    

Első Retrospektív:

**Alkalmazott technika:** Start, Stop, Continue
**Elégedettség az alkalmazott technikával:** 4/5 a csapattagok az elején kicsit nehezen mondták el az őszinte véleményüket, de aztán hamar feloldódtak, mivel látták, hogy ezeket csak azért beszéljük meg, hogy tudjunk rajta javítani, és semmi baj nincs azzal, ha valamit először nem tökéletesen csináltak.
**Következtetések:** 
- Mi megy jól:
    - csapatmunka
    - egységes feladatmegosztás
    - jól elosztott időbeosztás, a sprinteken nagyjából hasonló feladatmennyiséget kellett megcsinálni
    - git egyszerű használata
    - Sz. Geri a funkcionális specifikációt megcsinálta hamar, arra könnyű volt építeni és mindenki abból ki tudott indulni
    - megvolt minden határidőre, mindenki időre megcsinálta a feladatait, nem kellett senkit sem "kergetni"
- Min kell változtatni:
    - sprint feladatok témája (nem volt nagy kedvenc a dokumentáció készítés, tervezés, de ez magától megoldódik, mivel mostmár a megvalósítás fázis következik)
    - a bemutató elkészítése feladat nem lett betervezve az utolsó sprintbe, emiatt azt "plussz" feladatként kellett megcsinálni
    - diagrammok kinézetét utólag kellett változtatni, hogy egységes legyen
- Hogyan fogunk változtatni:
    - figyelünk, hogy a bemutatóra való felkészülést is betervezzük a sprintbe
    - aki először elkészít egy diagrammot, az beküldi egy közös csoportba, hogy a többiek tudják követni a kinézetet, struktúrát stb.

Második Retrospektív:

**Alkalmazott technika:** Start, Stop, Continue
**Elégedettség az alkalmazott technikával:** 5/5 a csapattagok mostmár sokkal oldottabban beszélgetnek, őszintén elmondják a véleményüket.
**Következtetések:**
- Mi megy jól:
    - jó volt hogy látszott az eredménye a munkának (nem csak dokumentáció)
    - mindenki azt a szálat viszi tovább amit az elején elvállalt --> következetesség
    - jól elosztottak voltak a feladatok --> nem voltak blockerek, nagy várakozások
    - tervezett volt hogy most többet dolgozzanak ne később kelljen
    - élőben történő egyeztetések
    - sokkal nagyobb a sikerélmény mert látszik az eredmény
    - bemutatóhoz + fejlesztéshez az IDEben cmd ablak használata --> megegyszerűsítette a fejlesztést és a bemutatást + látványos is

- Min kell változtatni:
    - megugrott kicsit a feladatok száma az utolsó hétre
    - elsőre kicsit lassú volt pár függvény

- Hogyan fogunk változtatni:
    - sprint feladatainak megtervezésére még nagyobb odafigyelést fordítunk, egyes feladatokat jobban meghatározzuk, hogy látszódjon mit takar, mennyi idő, hogy könnyebb legyen bebecsülni
    - csapatmunkával, utánajárással sikerült felgyorsítani a futást

Harmadik Retrospektív:

**Alkalmazott technika:** Start, Stop, Continue
**Elégedettség az alkalmazott technikával:** 5/5 a csapattagok őszintén elmondják a véleményüket
**Következtetések:**
- Mi ment jól:
    - mindenki odatette magát végig
    - bőven volt idő tesztelni
    - bugok javítására is maradt idő
    - volt idő felkészülni a bemztatóra is

- Min kell változtatni:
   - kellett olyan javítás a rendszerbe, amit kicsit több tervezéssel már korábban el lehetett volna kapni
   - szofttech utolsó mérföldkő későre van rakva --> sok zhra is kell tanulni emellett
   - kicsit monoton volt a feladatkör (amivel az elején foglalkozott mindenki, azzal is haladt tovább a félévben végig)
   - kis, alacsony prioritású feladatok track-je elmaradt

- Hogyan tudtunk rajta változtatni:
   - sok, későbbi funkciót is érintő rendszerek kezdeti alapos megtervezése
   - kicsit szerteágazóban kell feladatokat választani, hogy ne unjon meg az ember egy témát
   - ticketbe bele kell írni hogy ha maradt még bug (+ nem szabad lezárni), és ha valaki kijavította a hibát, ő zárja le + beleírja az issueba, hogy megcsinálta

Összességében a csapattagok jól érezték magukat a projektfeladat készítése közben a félévben, nem volt nagy hajtás,  követni tudták a feladatokat, jó volt a csapatdinamika, és látták értelmét a scrumos csapatmegbeszéléseknek, ugyanis az segített neki a feladatok tervezésében és az időmenedzsmentben.

Első Tervezés:
következő mérföldkőig tervezett feladatok:
+ pálya alapok
    - játéktér, feltöltve pár objektummal
    - játéktérben zoomolás, mozgás
+ szimuláció alapok:
    - idő múlásának modellezése
    - idő múlásának sebességének állítása
    - idő múlását lehet szüneteltetni/folytatni
+ menük:
    - főmenü
    - új játék menü
    - beállítások menü
    - szünet menü
    - felugró menü ablakok
+ objektumok:
    - néhény objektumfajta lehelyezhető és törölhető
+ útvonalak:
    - a lehelyezhető utak által alkotott hálózatból kiválasztható egy véletlenszerű útvonal
+ napszakok:
    - idő múlásának megfelelően váltakoznak a napszakok
    - éjszaka csak a meghatározott pályarészek láthatók
   
Második Tervezés:
 következő mérföldkőig tervezett feladatok
+ építés, vásárlás működésének finomítása
+ vadőrök, túristák, jeepek viselkedésének befejezése
+ tesztek futtatása, dokumentáció
+ diagrammok frissítése
+ loading screen készítése
+ győzelem és veszítés implementálása

Harmadik Tervezés:
következő mérföldkőig tervezett feladatok:
+ kijavítani és tesztelni a perzisztenciát
+ beállítások mentése
+ dokumentáció frissítése
+ szimuláció befejezése és kisebb bugfixek
+ állatokhoz, orvadászokhoz tesztek írása


Heti jegyzőkönyv: 

2. hét \
Nagyon jól haladt az első héten a csapat, szépen elosztották a munkát egymás között, eddig teljesen kiegyensúlyozottnak tűnik a munkamegosztás.
A csapattal már sikerült egyeztetni azt is hogy mit terveznek elvégezni a következő hétig.

3. hét \
Nagyon szépen dolgoznak, jó a kommunikáció, egyenlően veszik ki a részüket a csapatmunkából. Megbeszéltünk pár praktikát és elvárást a bemutatóval kapcsolatban.

4. hét - Bemutató \
Ami jól ment:
* Power Point bemutatót készítettek, és összeszedetten elő tudták adni amivel foglalkoztak.
* Érthető volt, struktúrált, szépen összeszedték.
* Leírták ki melyik részt mondja a bemutatóból.
* Az első mérföldkő feladataival időre készen lettek.

Amin változtatni kéne:
* Sietve kellett előadni, bár ez nem a csapat hibájából adódott, kevés idő maradt a bemutatójukra.

5. hét - Elmaradt gyakorlat \
A csapattal megbeszéltük, hogy ki mivel fog foglalkozni a következő hétre, szépen el vannak osztva a feladatok, giten vezetik issuek-ban, 
hogy ki mivel foglalkozik.

6. hét \
A csapat szépen halad, giten vezetik a dolgaikat.

7. hét - Bemutató + Retro 
* Ami jól ment:
   * Érthető, struktúrált bemutató
   * Jól látszott ki mit csinált
   * Több mint 30%-át már be tudták mutatni a programnak
   * Szépen belefértek az időbe
   * Ügyesen összefoglalták a munkájukat
   * Issuek-at részletesen vezetik

* Amin változtatni kéne:
   * Nincs

8. hét \
A csapat ügyesen kevés feladatot tervezett a zh hétre, így nincsenek semmivel elmaradva
Motiváltak,együttműködőek, szívesen részt vettek külön megbeszélésen is 

9. hét \
Szépen elosztják a munkát egymás között, mindenki azzal foglalkozik, amit bevállalt.

10. hét \
Az issuek vezetve vannak gitlabon, mindegyikhez rendeltünk felelőst, nehogy valami kimaradjon. Ügyesen beosztották a munkát, a tavaszi szünetre sem maradt hatalmas adag munka.

11. hét - Tavaszi szünet 

12. hét - Bemutató \
Elkészültek a 90%-ával a munkának, szépen be is mutatták, ügyes előadást tartottak.

13. hét \
Jól állnak nagyon, a jó tervezésnek köszönhetően nem kell rohanni az utolsó bemutató előtt sem.

14. hét - Bemutató \
Ügyesen bemutatták a projektet, a teljes képre fókuszáltak, a termékgazdának megmutatták melyik funkciókat vállalták el, és azok hogy lettek megvalósítva.