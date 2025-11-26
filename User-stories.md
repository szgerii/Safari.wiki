---
title: Felhasználói történetek
---
# Menükezelés

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>kezdeni egy új játékot</td>
</tr>
<tr>
<td rowspan="3">1.</td>
<td>GIVEN</td>
<td>a főmenüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „New Game” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>átkerülök az új játék menübe</td>
</tr>
<tr>
<td rowspan="3">2.</td>
<td>GIVEN</td>
<td>az új játék menüben vagyok, kiválasztottam a nehézséget és elneveztem a parkot</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Start Game” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>megjelenik a játéktér egy kezdőállapotban lévő pályával, a megadott nehézségre állítva</td>
</tr>
<tr>
<td rowspan="3">3.</td>
<td>GIVEN</td>
<td>az új játék menüben vagyok, kiválasztottam a nehézséget, de nem adtam meg nevet a parknak, vagy az már használatban van</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Start Game” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>egy felugró ablakkal jelzi a program a problémát</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>bezárni a játékot</td>
</tr>
<tr>
<td rowspan="3">4.</td>
<td>GIVEN</td>
<td>a főmenüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom az „Exit” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>leáll a program</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>megváltoztatni a program beállításait</td>
</tr>
<tr>
<td rowspan="3">5.</td>
<td>GIVEN</td>
<td>a főmenüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Settings” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>átkerülök a beállítások menübe</td>
</tr>
<tr>
<td rowspan="3">6.</td>
<td>GIVEN</td>
<td>a beállítások menüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Save changes” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>elmentődnek és alkalmazásra kerülnek a módosításaim</td>
</tr>
<tr>
<td rowspan="3">7.</td>
<td>GIVEN</td>
<td>a beállítások menüben vagyok és nincsenek nem elmentett változtatásaim</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Back to Main Menu” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>visszakerülök a főmenübe</td>
</tr>
<tr>
<td rowspan="3">8.</td>
<td>GIVEN</td>
<td>a beállítások menüben vagyok és vannak nem elmentett változtatásaim</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Back to Main Menu” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>egy felugró ablakkal megkérdezi a program, hogy biztosan el akarom-e vetni a módosításaimat, majd válaszomnak megfelelően halad tovább</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>betölteni egy játékot</td>
</tr>
<tr>
<td rowspan="3">9.</td>
<td>GIVEN</td>
<td>a főmenüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Continue Game” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>megjelenik a játéktér és a játék abban az állapotban van, amiben a legutoljára készített mentés pillanatában volt</td>
</tr>
<tr>
<td rowspan="3">10.</td>
<td>GIVEN</td>
<td>a főmenüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Load Game” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>átkerülök a betöltés menübe</td>
</tr>
<tr>
<td rowspan="3">11.</td>
<td>GIVEN</td>
<td>a betöltés menüben vagyok és kiválasztottam egy parkom és egy hozzátartozó mentésem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Load” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>megjelenik a játéktér és a játék abban az állapotban van, amiben az adott mentés készítésekor volt</td>
</tr>
<tr>
<td rowspan="3">12.</td>
<td>GIVEN</td>
<td>a betöltés menüben vagyok és még nem választottam ki egy parkhoz tartozó korábbi mentésem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Load” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>egy felugró üzenettel jelzi a program a hiányosságot</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>elmenteni a játékot</td>
</tr>
<tr>
<td rowspan="3">13.</td>
<td>GIVEN</td>
<td>a szüneteltetési menüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Save” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>a program létrehoz egy új mentési pontot az adott pályához</td>
</tr>
<tr>
<td rowspan="3">14.</td>
<td>GIVEN</td>
<td>a szüneteltetési menüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Save & Back to menu” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>a program létrehoz egy új mentési pontot az adott pályához és visszatér a főmenübe</td>
</tr>
<tr>
<td rowspan="3">15.</td>
<td>GIVEN</td>
<td>a játéktérben vagyok és a játék nincs vesztett állapotban</td>
</tr>
<tr>
<td>WHEN</td>
<td>lenyomom a mentéshez rendelt gyorsbillentyűt</td>
</tr>
<tr>
<td>THEN</td>
<td>a program létrehoz egy új mentési pontot az adott pályához</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>belépni a szüneteltetési menübe</td>
</tr>
<tr>
<td rowspan="3">16.</td>
<td>GIVEN</td>
<td>a játéktéren vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom az Escape billentyűt</td>
</tr>
<tr>
<td>THEN</td>
<td>a játék megáll, felugrik a szüneteltetési menü</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>folytatni a szüneteltetett játékot</td>
</tr>
<tr>
<td rowspan="3">17.</td>
<td>GIVEN</td>
<td>a szüneteltetési menüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Resume” gombot vagy az Escape billentyűt</td>
</tr>
<tr>
<td>THEN</td>
<td>visszakerülök a játéktérbe</td>
</tr>
</table>

# Játékkezelés

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>változtatni, hogy melyik részét látom a pályának</td>
</tr>
<tr>
<td rowspan="3">18.</td>
<td>GIVEN</td>
<td>a játéktérben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom az egyik mozgásra kijelölt gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>a megfelelő irányba elmozdul a mutatott pályarészlet</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>módosítani a játék sebességét</td>
</tr>
<tr>
<td rowspan="3">19.</td>
<td>GIVEN</td>
<td>a játéktérben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a játéksebesség gombok egyikét</td>
</tr>
<tr>
<td>THEN</td>
<td>megváltozik a játék sebessége a kiválasztott értékre</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>szüneteltetni a játékidő múlását</td>
</tr>
<tr>
<td rowspan="3">20.</td>
<td>GIVEN</td>
<td>a játéktérben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomtam a szüneteltetés gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>a játék megáll az aktuális állapotban</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>megnézni egy élőlény (állat, vadőr, orvvadász) tulajdonságait</td>
</tr>
<tr>
<td rowspan="3">21.</td>
<td>GIVEN</td>
<td>a játéktérben vagyok és látom a képernyőn az adott élőlényt</td>
</tr>
<tr>
<td>WHEN</td>
<td>rákattintok az adott élőlényre</td>
</tr>
<tr>
<td>THEN</td>
<td>megjelenik egy menü, amiben látom az állat tulajdonságait</td>
</tr>
</table>

# Vásárlás / építés

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>venni egy állatot</td>
</tr>
<tr>
<td rowspan="3">22.</td>
<td>GIVEN</td>
<td>a bolt megfelelő almenüjében vagyok és van elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomtam az állat ikonját</td>
</tr>
<tr>
<td>THEN</td>
<td>levonódik az állat ára és a parkba bekerül egy új egyed az adott állatból</td>
</tr>
<tr>
<td rowspan="3">23.</td>
<td>GIVEN</td>
<td>a bolt megfelelő almenüjében vagyok és nincs elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomtam az állat ikonját</td>
</tr>
<tr>
<td>THEN</td>
<td>a program jelzi a problémát</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>venni egy növényt vagy egy tavat</td>
</tr>
<tr>
<td rowspan="3">24.</td>
<td>GIVEN</td>
<td>a bolt megfelelő almenüjében vagyok és van elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomtam a növény ikonját</td>
</tr>
<tr>
<td>THEN</td>
<td>levonódik a növény vagy tó ára és le tudok helyezni egy példányt belőle</td>
</tr>
<tr>
<td rowspan="3">25.</td>
<td>GIVEN</td>
<td>a bolt megfelelő almenüjében vagyok és nincs elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomtam a növény ikonját</td>
</tr>
<tr>
<td>THEN</td>
<td>a program jelzi a problémát</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>elhelyezni egy növényt vagy egy tavat</td>
</tr>
<tr>
<td rowspan="3">26.</td>
<td>GIVEN</td>
<td>kifizettem a növény vagy tó árát</td>
</tr>
<tr>
<td>WHEN</td>
<td>kiválasztok egy érvényes helyet</td>
</tr>
<tr>
<td>THEN</td>
<td>a választott helyen megjelenik egy példány az adott növényből vagy a tó</td>
</tr>
<tr>
<td rowspan="3">27.</td>
<td>GIVEN</td>
<td>kifizettem a növény vagy a tó árát</td>
</tr>
<tr>
<td>WHEN</td>
<td>kiválasztok egy érvénytelen helyet</td>
</tr>
<tr>
<td>THEN</td>
<td>a program jelzi a problémát</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>új utat venni</td>
</tr>
<tr>
<td rowspan="3">28.</td>
<td>GIVEN</td>
<td>a bolt menüben vagyok és van elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>kiválasztok az új útszakasznak egy érvényes helyet</td>
</tr>
<tr>
<td>THEN</td>
<td>egy új út jelenik meg a kiválasztott helyen</td>
</tr>
<tr>
<td rowspan="3">29.</td>
<td>GIVEN</td>
<td>a bolt menüben vagyok és nincs elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>kiválasztok az új útszakasznak egy helyet</td>
</tr>
<tr>
<td>THEN</td>
<td>a program jelzi a problémát</td>
</tr>
<tr>
<td rowspan="3">30.</td>
<td>GIVEN</td>
<td>a bolt menüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>kiválasztok az új útszakasznak egy érvénytelen helyet</td>
</tr>
<tr>
<td>THEN</td>
<td>a program jelzi a problémát</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>új dzsipet venni</td>
</tr>
<tr>
<td rowspan="3">31.</td>
<td>GIVEN</td>
<td>a bolt menüben vagyok és van elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomtam a vásárlás gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>egy új dzsip adódik a parkhoz</td>
</tr>
<tr>
<td rowspan="3">32.</td>
<td>GIVEN</td>
<td>a bolt menüben vagyok és nincs elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomtam a vásárlás gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>a program jelzi a problémát</td>
</tr>
</table>

# Szafari menedzsment

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>felvenni egy vadőrt</td>
</tr>
<tr>
<td rowspan="3">33.</td>
<td>GIVEN</td>
<td>az entitás kezelő menüben vagyok és van elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a vadőr felvétele gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>levonódik a vadőr fizetése a hónap hátralévő részére és megjelenik egy új vadőr a parkban</td>
</tr>
<tr>
<td rowspan="3">34.</td>
<td>GIVEN</td>
<td>az entitás kezelő menüben vagyok és nincs elég pénzem</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a vadőr felvétele gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>a program egy felugró ablakkal jelzi a problémát</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>kirúgni egy vadőrt</td>
</tr>
<tr>
<td rowspan="3">35.</td>
<td>GIVEN</td>
<td>az entitás kezelő menüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a vadőrök listában egy tetszőleges vadőr melletti kirúgás gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>eltűnik az adott vadőr a parkból</td>
</tr>
<tr>
<td rowspan="3">36.</td>
<td>GIVEN</td>
<td>egy adott vadőr vezérlő menüjében vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a kirúgás gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>eltűnik az adott vadőr a parkból</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>kijelölni egy vadőr célpontját</td>
</tr>
<tr>
<td rowspan="3">37.</td>
<td>GIVEN</td>
<td>egy adott vadőr tulajdonságait megjelenítő menüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>kiválasztom egy opcióját a „Target” legördülő listának</td>
</tr>
<tr>
<td>THEN</td>
<td>a vadőr célpontja módosul a kijelölt állatfajra</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>kijelölni a vadőrök alapértelmezett célpontját</td>
</tr>
<tr>
<td rowspan="3">38.</td>
<td>GIVEN</td>
<td>az entitás kezelő menüben vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>kiválasztom egy opcióját a „Default Target” legördülő listának</td>
</tr>
<tr>
<td>THEN</td>
<td>azok a vadőrök, akiknek nincs külön megadva célpont, elkezdik a kiválasztott fajt vadászni</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>eladni egy állatot</td>
</tr>
<tr>
<td rowspan="3">39.</td>
<td>GIVEN</td>
<td>az adott állat tulajdonságait megjelenítő menüben vagyok és nem ő az egyetlen állat parkban</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Sell” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>megkapom az állat árát és eltűnik az egyed a parkból</td>
</tr>
<tr>
<td rowspan="3">40.</td>
<td>GIVEN</td>
<td>az entitás kezelő menüben vagyok és nem ő az egyetlen állat a parkban</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom az állatok listájában az adott egyed melletti „Sell” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>megkapom az állat árát és eltűnik az egyed a parkból</td>
</tr>
<tr>
<td rowspan="3">41.</td>
<td>GIVEN</td>
<td>az adott állat tulajdonságait megjelenítő menüben vagyok vagy az entitás kezelő menüben és a kiszemelt egyed az egyetlen állat a parkban</td>
</tr>
<tr>
<td>WHEN</td>
<td>megnyomom a „Sell” gombot</td>
</tr>
<tr>
<td>THEN</td>
<td>a játékban nem változik semmi, a program egy felugró ablakkal jelzi, hogy vesztéshez vezetne ez a cselekvés</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>megnyerni a játékot</td>
</tr>
<tr>
<td rowspan="3">42.</td>
<td>GIVEN</td>
<td>már egy ideje jól teljesít a szafari</td>
</tr>
<tr>
<td>WHEN</td>
<td>elérem a nehézségnek megfelelő küszöbértékeket egy meghatározott intervallumban végig</td>
</tr>
<tr>
<td>THEN</td>
<td>egy felugró ablakkal jelzi a program, hogy nyertem</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>játékos</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>elveszteni a játékot</td>
</tr>
<tr>
<td rowspan="3">43.</td>
<td>GIVEN</td>
<td>elfogyott a tőkém</td>
</tr>
<tr>
<td>WHEN</td>
<td>érkezik egy fizetendő tétel</td>
</tr>
<tr>
<td>THEN</td>
<td>egy felugró ablakkal jelzi a program, hogy csődbe mentem</td>
</tr>
<tr>
<td rowspan="3">44.</td>
<td>GIVEN</td>
<td>egy állat maradt már csak a parkban</td>
</tr>
<tr>
<td>WHEN</td>
<td>azt a maradék egy állatot is elvesztem (halál, kicsempészés, stb.)</td>
</tr>
<tr>
<td>THEN</td>
<td>egy felugró ablakkal jelzi a program, hogy vesztettem</td>
</tr>
</table>

# Élőlények

<table>
<tr>
<td colspan="2">AS A</td>
<td>állat</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>csoportba verődni</td>
</tr>
<tr>
<td rowspan="3">45.</td>
<td>GIVEN</td>
<td>a saját fajtámból van a többi állat és nincs még csoportom</td>
</tr>
<tr>
<td>WHEN</td>
<td>találkozok velük</td>
</tr>
<tr>
<td>THEN</td>
<td>csatlakozok a csoporthoz</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>állat</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>pihenni</td>
</tr>
<tr>
<td rowspan="3">46.</td>
<td>GIVEN</td>
<td>ettem vagy ittam</td>
</tr>
<tr>
<td>WHEN</td>
<td>jól vagyok lakva</td>
</tr>
<tr>
<td>THEN</td>
<td>megállok és pihenek</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>állat</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>vándorolni</td>
</tr>
<tr>
<td rowspan="3">47.</td>
<td>GIVEN</td>
<td>eddig pihentem vagy elértem a vándorlásom célját</td>
</tr>
<tr>
<td>WHEN</td>
<td>lejár a pihenési időm</td>
</tr>
<tr>
<td>THEN</td>
<td>pálya véletlenszerű pontjára vándorlok</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>állat</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>inni</td>
</tr>
<tr>
<td rowspan="3">48.</td>
<td>GIVEN</td>
<td>ivóhelyet keresek, vagy épp haladok egy korábbról ismert felé</td>
</tr>
<tr>
<td>WHEN</td>
<td>eljutok egy ivóhelyhez</td>
</tr>
<tr>
<td>THEN</td>
<td>iszok</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>növényevő állat</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>enni</td>
</tr>
<tr>
<td rowspan="3">49.</td>
<td>GIVEN</td>
<td>élelemforrást keresek, vagy épp haladok egy korábbról ismert felé</td>
</tr>
<tr>
<td>WHEN</td>
<td>eljutok egy élelemforráshoz</td>
</tr>
<tr>
<td>THEN</td>
<td>eszek</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>ragadozó állat</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>enni</td>
</tr>
<tr>
<td rowspan="3">50.</td>
<td>GIVEN</td>
<td>vándorlok</td>
</tr>
<tr>
<td>WHEN</td>
<td>találok egy növényevő állatot</td>
</tr>
<tr>
<td>THEN</td>
<td>levadászom és eszek</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>állat</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>szaporodni</td>
</tr>
<tr>
<td rowspan="3">51.</td>
<td>GIVEN</td>
<td>felnőtt vagyok</td>
</tr>
<tr>
<td>WHEN</td>
<td>találok egy másik egyedet az én fajtámból</td>
</tr>
<tr>
<td>THEN</td>
<td>szaporodok</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="4">AS A</td>
<td colspan="2">turista</td>
</tr>
<tr>
<td colspan="4">I WANT TO</td>
<td colspan="2">elindulni egy dzsippel</td>
</tr>
<tr>
<td colspan="2" rowspan="3">52.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">nappal van és van szabad dzsip a bejáratnál</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">megérkezek a parkba</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">beszállok egy dzsipbe</td>
</tr>
<tr>
<td colspan="2" rowspan="3">53.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">nappal van és nincs szabad dzsip a bejáratnál</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">megérkezek a parkba</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">sorban állok</td>
</tr>
</table>

<table>
<tr>
<td colspan="2" rowspan="3">54.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">a sor és nappal van</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">érkezik a bejárathoz egy szabad dzsip</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">beszállok a dzsipbe</td>
</tr>
<tr>
<td colspan="2" rowspan="3">55.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">sorban állok</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">beesteledik</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">hazamegyek</td>
</tr>
<tr>
<td colspan="2" rowspan="3">56.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">egy dzsipben várakozok</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">megtelik a dzsip</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">elindulunk a dzsippel és fizetek</td>
</tr>
</table>

<table>
<tr>
<td rowspan="3">57.</td>
<td>GIVEN</td>
<td>egy dzsipben várakozok</td>
</tr>
<tr>
<td>WHEN</td>
<td>letelik a maximum várakozási idő</td>
</tr>
<tr>
<td>THEN</td>
<td>elindulunk a dzsippel és fizetek</td>
</tr>
<tr>
<td rowspan="3">58.</td>
<td>GIVEN</td>
<td>egy dzsipben várakozok</td>
</tr>
<tr>
<td>WHEN</td>
<td>beesteledik</td>
</tr>
<tr>
<td>THEN</td>
<td>hazamegyek</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="4">AS A</td>
<td colspan="2">turista</td>
</tr>
<tr>
<td colspan="4">I WANT TO</td>
<td colspan="2">elhagyni a szafarit és értékelést hagyni</td>
</tr>
<tr>
<td colspan="2" rowspan="3">59.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">nem találtam drágának az árat és változatos állatokat láttam</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">elértük a kijáratot</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">pozitív visszajelzést adok és elhagyom a parkot</td>
</tr>
<tr>
<td colspan="2" rowspan="3">60.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">vagy az árakkal, vagy a diverzitással nem vagyok megelégedve</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">elértük a kijáratot</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">közepes visszajelzést adok és elhagyom a parkot</td>
</tr>
</table>

<table>
<tr>
<td rowspan="3">61.</td>
<td>GIVEN</td>
<td>mind az árak, mind a diverzitás csalódást okozott</td>
</tr>
<tr>
<td>WHEN</td>
<td>elértük a kijáratot</td>
</tr>
<tr>
<td>THEN</td>
<td>negatív visszajelzést adok és elhagyom a parkot</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="4">AS A</td>
<td colspan="2">orvvadász</td>
</tr>
<tr>
<td colspan="4">I WANT TO</td>
<td colspan="2">találni egy állatot</td>
</tr>
<tr>
<td colspan="2" rowspan="3">62.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">a parkban vagyok</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">nem látok magam körül állatot</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">véletlenszerűen vándorlok a parkban állatot keresve</td>
</tr>
<tr>
<td colspan="2" rowspan="3">63.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">állatot keresek</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">meglátok egy állatot</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">mostantól az az állat a célpontom, közelítek felé</td>
</tr>
</table>

<table>
<tr>
<td colspan="2">AS A</td>
<td>orvvadász</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>lelőni egy állatot</td>
</tr>
<tr>
<td rowspan="3">64.</td>
<td>GIVEN</td>
<td>állatot lőni van kedvem és már van célpontom</td>
</tr>
<tr>
<td>WHEN</td>
<td>lőtávolságba érek</td>
</tr>
<tr>
<td>THEN</td>
<td>lelövöm és keresek új állatot</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="4">AS A</td>
<td colspan="2">orvvadász</td>
</tr>
<tr>
<td colspan="4">I WANT TO</td>
<td colspan="2">elfogni egy állatot</td>
</tr>
<tr>
<td colspan="2" rowspan="3">65.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">állatot fogni van kedvem, még nincs nálam állat de van célpontom</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">közel érek hozzá</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">foglyul ejtem az állatot és kifelé veszem az irányt</td>
</tr>
<tr>
<td colspan="2" rowspan="3">66.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">van nálam elfogott állat</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">találkozok egy állattal</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">ignorálom, folytatom az utat kifelé</td>
</tr>
</table>

<table>
<tr>
<td rowspan="3">67.</td>
<td>GIVEN</td>
<td>van nálam elfogott állat</td>
</tr>
<tr>
<td>WHEN</td>
<td>kiérek a parkból</td>
</tr>
<tr>
<td>THEN</td>
<td>elhagyom a parkot az állattal (megyek eladni)</td>
</tr>
<tr>
<td rowspan="3">68.</td>
<td>GIVEN</td>
<td>van nálam elfogott állat</td>
</tr>
<tr>
<td>WHEN</td>
<td>lelő engem egy vadőr</td>
</tr>
<tr>
<td>THEN</td>
<td>meghalok, az elfogott állat pedig felszabadul</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="2">AS A</td>
<td>vadőr</td>
</tr>
<tr>
<td colspan="2">I WANT TO</td>
<td>állatot vagy orvvadászt keresni</td>
</tr>
<tr>
<td rowspan="3">69.</td>
<td>GIVEN</td>
<td>a parkban dolgozom és még nincs célpontom</td>
</tr>
<tr>
<td>WHEN</td>
<td>elkezdek dolgozni</td>
</tr>
<tr>
<td>THEN</td>
<td>véletlenszerűen vándorlok a parkban</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="4">AS A</td>
<td colspan="2">vadőr</td>
</tr>
<tr>
<td colspan="4">I WANT TO</td>
<td colspan="2">kilőni egy állatot a kijelölt fajból</td>
</tr>
<tr>
<td colspan="2" rowspan="3">70.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">célpontot keresek és van számomra kijelölt faj</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">meglátok egy állatot ami abba a fajba tartozik</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">mostantól ez az egyed lesz a célpontom, közelítek felé</td>
</tr>
<tr>
<td colspan="2" rowspan="3">71.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">van egy célpontom ami egy állat</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">lőtávon belül érek</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">lelövöm</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="4">AS A</td>
<td colspan="2">vadőr</td>
</tr>
<tr>
<td colspan="4">I WANT TO</td>
<td colspan="2">felfedni és lelőni orvvadászokat</td>
</tr>
<tr>
<td colspan="2" rowspan="3">72.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">célpontot keresek</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">meglátok egy orvvadászt</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">felfedem az orvvadászt; mostantól ő lesz a célpontom és közelítek felé</td>
</tr>
<tr>
<td colspan="2" rowspan="3">73.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">van egy célpontom, ami egy állat</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">meglátok egy orvvadászt</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">felfedem az orvvadászt; mostantól ő lesz a célpontom és közelítek felé</td>
</tr>
</table>

<table>
<tr>
<td rowspan="3">74.</td>
<td>GIVEN</td>
<td>van egy célpontom, ami egy orvvadász</td>
</tr>
<tr>
<td>WHEN</td>
<td>lőtávon belül érek</td>
</tr>
<tr>
<td>THEN</td>
<td>lelövöm az orvvadászt</td>
</tr>
<tr>
<td rowspan="3">75.</td>
<td>GIVEN</td>
<td>van egy célpontom ami egy orvvadász</td>
</tr>
<tr>
<td>WHEN</td>
<td>meglátok egy állatot</td>
</tr>
<tr>
<td>THEN</td>
<td>minden esetben továbbüldözöm az orvvadászt</td>
</tr>
</table>

 

<table>
<tr>
<td colspan="4">AS A</td>
<td colspan="2">vadőr</td>
</tr>
<tr>
<td colspan="4">I WANT TO</td>
<td colspan="2">fizetést kapni</td>
</tr>
<tr>
<td colspan="2" rowspan="3">76.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">a szafariban dolgozom és van az igazgatónak elég tőkéje</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">hónap eleje van</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">elveszem a fizetésemet</td>
</tr>
<tr>
<td colspan="2" rowspan="3">77.</td>
<td colspan="2">GIVEN</td>
<td colspan="2">a szafariban dolgozom és nincs az igazgatónak elég tőkéje</td>
</tr>
<tr>
<td colspan="2">WHEN</td>
<td colspan="2">hónap eleje van</td>
</tr>
<tr>
<td colspan="2">THEN</td>
<td colspan="2">nem kapok fizetést (csődbe megy az igazgató)</td>
</tr>
</table>

