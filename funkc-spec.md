---
title: Funkcionális specifikáció
---
# Választott részfeladatok

* 2.5D grafika (0.5 komplexitás)
* Orvvadászok (0.5 komplexitás)
* Vadőrök (0.5 komplexitás)
* Napszakok (0.5 komplexitás)
* Perzisztencia (0.5 komplexitás)

# Alapfeladatok (2.5 komplexitás)

## Alapok

* Játéktér felülnézeti megjelenítése
* Kamerairányítás
* Játéksebességek (óra, nap, hét)
* Szafarinak kijelölt terület a játékvilágban (egy bejárattal és kijárattal)
* Főmenü
  * Új játék (paraméter megadásokkal)
  * Mentés / betöltés
  * Beállítások
  * Kilépés

## Növények, vizes területek

* Rácson helyezkednek el
* Kezdetben elszórtan jelennek meg a szafariban
* Bővíthető / rombolható játékos által
* Lehetnek:
  * Bokrok (élelemforrás)
  * Fák (élelemforrás)
  * Fű (élelemforrás)
  * Tó (vízforrás)

## Állatok

* Alaplogika:
  * Vándorolnak valamilyen heurisztika alapján (lehet véletlenszerű)
    * Tudnak felfedezni élelemforrásokat és vízforrásokat
  * Megéheznek / megszomjaznak:
    * Ha ismernek korábbról élelem/vízforrást, akkor odamennek
    * Ha nem ismernek, akkor vándorolnak tovább, amíg nem találnak (vagy éhen/szomjan halnak)
  * Evés után pihennek (pár óra)
  * Újra elkezdenek vándorolni
* Ivás: tetszőleges vízforrásból
* Táplálkozás:
  * Növényevő állatok: növényi élelemforrások
  * Ragadozó állatok: növényevő állatok
* Csoportok:
  * Igyekeznek a saját fajtájukkal egy csoportban maradni
  * Együtt vándorolnak
  * Csoporton belül a felnőtt egyedek tudnak szaporodni
* Öregszenek
  * Korral nő az étel igény
  * Korlátozott ideig élnek
* Eladhatóak a játékos által
* Mozgásuk a pályán folyamatos

## Utak

* Bejárat és kijárat között lehet építeni útvonalakat
  * Turistalátogatáshoz legalább egy szükséges
* Lebonthatóak

## Dzsipek

* Kapacitás: max. 4 fő
* Állítható bérlési díj
* Bejárattól kijáratig úton:
  * Véletlen választott útvonalon utaznak
  * Turistákat szállítanak (bevétel emberenként)
* Kijárattól bejáratig úton:
  * Utasok nélkül utaznak
* Mozgásuk a pályán folyamatos
* Játékosnak kell vásárolnia

## Turisták

* Fő bevételi forrás
* Elégedettségük függ:
  * Állatok mennyiségétől
  * Állatfajok változatosságától
* Mennyiségük függ:
  * Dzsip bérlési díjtól
  * Elégedettségtől

## Tőke

* Bevételi források:
  * Dzsip bérlés
  * Állat eladás
* Vadőrt alkalmazhatnak belőle
* Fejlesztéseket vehetnek belőle (következő pont)

## Vásárlás / építés

* Vásárolhatóak:
  * Növények (min. 3 fajta)
  * Állatok (min. 2-2 növényevő és ragadozó)
  * Tavak
  * Utak
  * Dzsip
  * Helymeghatározó chip (állatokra)
* Ezek egy része utána elhelyezhető a parkon belül
  * Rácson
* Másik részük csak megjelenik a parkban (állatok, dzsipek)

## Játékmenet

* Új játék indítás
  * Park elnevezése (egyedi, mentéshez használt)
  * Nehézség kiválasztása (3 fokozat)
* Játék szüneteltethető
  * Szüneteltetési menübe lépés vagy
  * Játékidő múlásának szüneteltetése
* Vesztés
  * Csőd
  * Állat nélkül marad a szafari
* Nyerés
  * Nehézségi szinttől függ
  * 3-6-12 hónapig kell a következőket egy küszöbérték felett tartani:
    * Látogatók száma
    * Növényevő állatok száma
    * Ragadozó állatok száma
    * Tőke
  * A küszöbértékek is nehézségenként változnak

# Részfeladatok (komplexitás: 2.5)

## 2.5D grafika

* Objektumok nyúljanak túl a saját „cellájukon”
* Pl. egy fa takarja ki a játékvilágban mögötte elhaladó élőlényt

## Orvvadászok

* Szafari területén tartókodnak orvvadászok
* Két tevékenység:
  * Állatállomány irtása
  * Állatok foglyul ejtése és kicsempészése a szafari területéről
* Vizuálisan csak akkor jelennek meg, ha turisták vagy vadőrök vannak a közelben

## Vadőrök

* Lehet alkalmazni vadőröket
* Havi fizetéssel rendelkeznek
  * Alkalmazáskor kapnak a hónap maradék részére fizetést (arányosan számolva havi fizetésből)
* Egy kiválasztott ragadozót irtanak
  * Lehet megadni alapértelmezett célpontot nekik
* Vizuálisan felfedik a közel lévő orvvadászokat
* Automatikusan lelövik a talált orvvadászokat
* Ki lehet őket rúgni

## Napszakok

* Legyen váltakozó nappal/éjjel körforgás
* Turisták csak nappal látogathatják a parkot
* Éjjel
  * Azok a területek láthatók csak, amik szűk környezetében növény/tó/út található
  * Állatok csak akkor látszanak, ha vadőr közelében vannak
  * Orvvadászok, vadőrök aktívak maradnak
* Helymeghatározó chip
  * Állatonként vásárolható
  * Felfedi az adott egyedet éjjel

## Perzisztencia

* A játékállapot elmenthető és betölthető
* Mozgásban lévő élőlények és objektumok onnan folytassák az útjukat, ahol mentéskor tartottak
* Mentési rendszer:
  * Pályánként vannak csoportosítva a mentések
  * Egy pályához tartozhat N mentés
  * Betöltésnél a játékos ki tudja választani melyik pályát szeretné betölteni és annak az utolsó N mentése közül melyik állapotot