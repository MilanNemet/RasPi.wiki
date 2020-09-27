# SPECIFIKÁCIÓ
Mi ez az egész?

Munkám eredménye egy olyan paraméterezhető alkalmazás, ami több önálló rendszert és technológiát fog össze, hogy vékony kliens segítségével bárhonnan elérhetővé tegyen egy vezérelhető és szenzorjai által monitorozható eszközt. Mindezt ráadásul: 
* valós időben
* platformtól függetlenül
* telepítés nélkül
* egy megadott URL címen található szimpla weboldal felkeresésével

Pontosan mit is érhetünk el ezzel? Mire jó? Mire való?
Ez már csak tőlünk függ. Mit szeretnénk? Mire van szükségünk? 
Lehet ez egy komolyabb távirányítós „robot”, akár mint játék, amit tetszőleges, internet képes eszközünkről szeretnénk vezérelni, közelről s távolról egyaránt. Mindezt pusztán önmagunk és mások szórakoztatása kedvéért.
Az is lehet, hogy az otthonunkat szeretnénk bármikor a nap 24 órájában távolról megfigyelni, a kamerát forgatni, odébb vinni, esetleg fogadni megbízható vendégeinket, családtagjainkat. Mindezt akár akkor is, amikor épp nem tartózkodunk otthon, vagy tudjuk, hogy el kell mennünk valahova, de ennek ellenére nyugodtan megígérhetjük a futárnak, hogy be fogja tudni tenni az előszobánkba a rendelt csomagot, vagy a legjobb barátunknak, barátnőnknek, hogy beengedjük a lakásba, ha átjönne a legutóbb kölcsön adott könyveiért. 
Másfelől az is lehet, hogy az otthonunk helyett a cégünknél szeretnénk megvalósítani hasonló forgatókönyveket, esetleg egy termelési folyamatot szeretnénk néha távolról felügyelni, alkalmasint beavatkozni olyan egyedi szituációkban, amikre egy klasszikus automatizálási-, szabályozási megoldás nem lenne képes. 
Tovább eszkalálva a lehetséges felhasználási eseteket, például egy városüzemeltetés számára elképzelhető, hogy egy liftet vagy mozgólépcsőt szeretnének monitorozni, és ahogy az a terhelés hatására lassul, vagy csak szemmel láthatóan túlzsúfolttá kezd válni, aktiválni a további redundáns rendszereket. Ezt a döntést nem is feltétlenül kell embernek meghozni, egy dedikált központi egység vezérelhetné egy város összes mozgólépcső tartalékát. Lévén, hogy nem lokálisan, hanem centralizáltan oldódna meg a szabályozás, olyan tényezők is bekerülhetnének a működési logikába, mint költséglimit vagy energiafelhasználás. Például: mekkora költségkeretet biztosít a város maximálisan a mozgólépcsők egyidejű üzemeltetésére, vagy: az elektromos hálózat hány aktív mozgólépcsőt bír maximálisan kiszolgálni egyidejűleg.
Az előző felhasználási esetektől eltérően, meg is fordítható a működési logika. Bizonyos események hatására, mondjuk veszélyes járványok idején, amikor még az Egészségügyi Világszervezet is pandémiát hirdet, és önkéntes karantén mellett döntünk, jól jöhet egy eszköz, amit tudunk magunk helyett delegálni bizonyos feladatok elvégzésére.

Mire van szükség a fent felsoroltakhoz?
1. Kell legalább egy aktor, mely lehet ember és gép is, és a monitozorást és/vagy beavatkozást végzi. 
1. Kell legalább egy eszköz a megfelelő szenzorokkal és aktuátorokkal, ami ezáltal monitorozhatóvá és beavatkozhatóvá válik. 
1. Kell egy szerver, ami ebben a csillag topológiában ellátja a központi csomópont szerepét, és megágyaz a königsbergi hidaknak a végpontok között.
1. Kell internet, vagy egy legalább akkora infrastruktúra, amin az összes végpont megtalálható. Ez a hálózat alkotja a hidakat az eszközök és a központi szerver között.
1. Végül kellenek a megfelelő kommunikációs protokollok. Ezeknek a segítségével az üzenetek elérik a szervert, ami azt a megfelelő helyre továbbítja, és amiket a végpontok megfelelően tudnak értelmezni. Ide sorolhatjuk a szabványos interfészeket, valamint az üzenetek, mint objektumok szerializációját is.


# PROJEKT FELÉPÍTÉSE
A most következő alfejezetekben fogjuk mindenre kiterjedően, a forráskód szintjéig lebontva megvizsgálni a teljes rendszer működését, külső függőségeit és a komponensek egyéni szerepét, alkalmazott funkcióit, amikről eddig csak nagyobb vonalakban esett szó. A teljes rendszer felfogható egy MVC tervezési mintához nagyon hasonló modellként, ahol a böngészőablak tartalma, a HTML alkotja View-t, a rajta keresztül hívható JavaScript függvények alkotják a Controller-t, és a Model nem más, mint a távoli eszköz és a rajta „tárolt eljárások”, amikkel manipulálhatók és lekérdezhetők a fizikai paraméterei.
## Kliens – Böngésző
A kliens, vagy ügyfél, jelen esetben a felhasználó és a vele közvetlen kapcsolatba kerülő rendszerkomponens. Ez biztosítja a grafikus felületet az alkalmazás használatához a felhasználó számára. Ahogy korábban is említésre került, vékonykliensről lévén szó, vagyis a megfelelő URL ismeretében, böngészőn keresztül érhető el és a legalapvetőbb webes technológiákat hívja segítségül, melyek a későbbiekben kerülnek részletes ismertetésre. Működése egyszerű: a felhasználónak a böngésző – grafikus felhasználói felületén, és a vezérlő panelen keresztül – szolgáltatásokat nyújt, amihez a felette elhelyezkedő réteg szolgáltatásait veszi igénybe, a webszerverét.
## Webszerver
A webszerver, mint kiszolgáló önálló komponens, szolgáltatásokat nyújt a kliens számára HTTP-s kérés-válasz üzenetpárok formájában. Biztosít egy autentikációs felületet, és magát a vezérlő panelt. Mindkettő innen töltődik le a kliens böngészőjébe. Ezeket bizonyos fokig PHP szkript generálja.
Ezen felül szolgáltatást nyújt minden résztvevő végpontnak a rendszerüzenetek feldolgozásán és továbbításán keresztül. Az eddigi réteges szerkezet szerinti analógián továbbmenve, ez a szolgáltatás jól elkülöníthető egy önálló alrétegbe, mind logikai, mind működési szempontok alapján, és még az üzenetek típusa, vagyis protokoll szerint is.
A projekt szempontjából elhanyagolható ugyan, de említésre érdemes, hogy az itt használt keretrendszerek egyikének felépítéséből kifolyólag, minimális adatbáziskezelést is végez. Tárolni kell ugyanis a felhasználónév-jelszó párokat a belépéshez, ehhez kapcsolódóan a felhasználói csoportok típusait, illetve biztonsági szempontból tárolásra kerül minden sikertelen bejelentkezés, de minden létrejött munkamenet (session) is. Ezekre a komplett rendszer ugyan nem támaszkodik, nem használja, mégis elvárható minimum minden publikusan elérhető webszervertől.
## Alkalmazásszerver – Raspberry Pi
Szolgáltatásokat nyújt a kliensnek, amihez a webszerver szolgáltatásait veszi igénybe. 
A webszerver közreműködésével:
* üzeneteket fogad a klienstől, amik feldolgozása során elvégzi a megfelelő motorvezérlést a működési logika mentén
* szenzoros méréseket végez előre beállított optimális mintavételezési gyakorisággal, melyeket további feldolgozást követően elküld a kliensnek
## Interfészek – Kommunikáció
Általános megközelítésben, minthogy minden végpont interneten keresztül létesít kapcsolatot a szerverrel, ezt az alkalmazási rétegnél indulva, WebSocket protokoll használatával kezdeményezik a felek. Ez a már jól ismert, azonos rétegbeli HTTP protokollon keresztül felépülő kapcsolatot, egy valós idejű stream-et, azaz adatfolyamot biztosít az eszközök számára. Az alsóbb rétegbeli kommunikációs interfészek és protokollok nagy részét ez már teljesen elfedi előttünk. Amit még érdemes megemlíteni, hogy jellemzően az IEEE 802.3 vagy az IEEE 802.11 szabványok valamelyik implementációjának, nem feltétlenül kizárólagos segítségével fog megvalósulni a fizikai kapcsolat a helyi hálózaton az internet felé.
Speciális megközelítésben, az alkalmazáson belül egy egyedi, de egyszerű protokoll szabályozza az üzenetek formai és tartalmi követelményeit, amit a JSON „de facto” szabványos formátum segítségével szerializálnak a végpontok a szerver és egymás között. A kliens esetén az alkalmazáson belüli kommunikáció eseménykezeléssel valósul meg HTML objektumok és JavaScript segítségével. Az alkalmazásszerver esetén C# osztályok közötti függvényhívásokkal, illetve egy esetben a C# és az általa futtatott Python szkript folyamatok közötti kommunikációja UDP protokollon keresztül történik a szállítási rétegben, szintén JSON formátumban.
## KLIENS BÖNGÉSZŐ
Nézzük meg részletesebben a kliens oldal, vagyis a vékonykliens legfőbb funkcióit az alkalmazott technológiák és osztályok felelősségein és kollaborációján keresztül.
### DOM példányok manipulációja – eseménykezelés
A HTML leíró nyelv segítségével definiált objektumok alkotják a grafikus felhasználói felületet, a bejelentkező képernyőn át a vezérlőpanelig. Ezek közvetlenül a felhasználóval vannak interakcióban. Mögöttes funkcióikat egy alsóbb rétegben interpretált JavaScript kód biztosítja. 
Az autentikációs felületen lévő form példány és a benne található input példányok juttatják el a szerverhez a bejelentkezési adatainkat, a megfelelő HTTP metódus segítségével.
A vezérlő panelen található iframe példány segítségével ágyazódik be azon a YouTube csatornán található videó, amelyre az alkalmazásszerver streameli a kamera képét. A button példányok valósítják meg azokat az eseményeket, amelyekre a kívánt funkcionalitást biztosító JavaScript függvények feliratkoznak. A table példánynak kizárólag konténer funkciója van, viszont a benne található objektumok közül érdemes kiemelni a canvas objektum példányokat, egész pontosan hatot. Ezek fogják ugyanis a grafikus kimenetét képezni a hálózatról beérkező, szenzoros mérések adatainak, melynek grafikus renderelését a Chart.js nevezetű JavaScript keretrendszer biztosítja. Így nagyobb vonalakban fel is épült a teljes vezérlőpanel.
### WebSocket implementáció
Szerencsére a JavaScript rendelkezik beépített osztállyal a WebSocket kapcsolatok kezelésére. Ezt kell példányosítani a konstruktornak átadott URI sztring felhasználásával, minden különböző kapcsolatra egyet-egyet. Ebben a rendszerkomponensben összesen egyet, mivel egyetlen szerveren egyetlen folyamat fogja várni a bejövő kapcsolatunkat, több párhuzamos kapcsolatot ebben a projektben nem létesítünk a kliens oldalról.
A WebSocket osztály példányosítása a következőképpen néz ki:
`const mySocket = new WebSocket('ws://79.172.214.20:8866');`

Innentől a mySocket példány használatával küldhetünk és fogadhatunk üzeneteket, illetve ezen objektumon is alkalmazom a megfelelő eseménykezelést.
`mySocket.addEventListener('open', function (event)`  
`    console.log("Connection successful: " + mySocket.url);`  
`    mySocket.send(JSON.stringify(msgGreeting));`  
`});`

Itt az látható, hogy ha sikeresen felépült, vagyis létrejött a kapcsolat, akkor ezen esemény hatására tájékoztató üzenetet ír ki a vékonykliens a böngésző konzolba, és feldolgozásra küld egy üdvözlő üzenet-konstanst, kizárólagosan a szervernek. Ennek tartalmából fogja tudni a szerver, hogy a kapcsolatot ez esetben nem harmadik fél – vagyis külső illetéktelen személy – kezdeményezte.

`mySocket.addEventListener('message', function (event) {`  
`    console.log(event.data);`  
`    var reveived = JSON.parse(event.data);`  
`    if(reveived.Type === "control"){`  
`        updateChartsByMutating(allCharts, JSON.parse(reveived.Value));`  
`    }`  
`});`

Az utolsó mySocket esemény, amit kezelni kell, az az, amikor üzenet érkezik a szervertől. Ebben az esetben is kiíródik a konzolba, hogy mi az eredeti üzenet, de ezen a ponton már tudjuk, hogy egy JSON lesz az. Ez nagyban megkönnyíti a hibakeresést futás időben, illetve tájékoztatást nyújt általa a szerver, a rajta végbemenő, felhasználót érintő folyamatokról. A JSON üzenetet deszerializáljuk egy változóba, és miután megvizsgáltuk, hogy vezérlés típusú a tartalma, a tárolt értéke alapján, frissítjük a canvas HTML objektumokat. Itt viszont van benne egy kisebb csavar! Mivel a szenzoros mérés eredménye, az elejétől fogva egy lebegőpontos számokból álló tömb, a JSON üzenetek érték mezője viszont konzekvensen – a generikus felhasználást is segítendő – egy sztring, így adja magát, hogy ezt a tömböt is JSON formátumra kell szerializálni az egyik oldalon, majd duplán deszerializálni a másikon. Ennek a rugalmas, transzparens struktúrának is köszönheti a módszer a népszerűségét.

`function sendWsMessage(obj) {`  
`    mySocket.send(JSON.stringify(obj));`  
`}`  

Üzenetküldés esetén – az erre dedikált függvényben – a paraméterként átadott objektum is átesik a JSON szerializáción a küldés előtt.

## WEBSZERVER
A nyilvános szerverek legalapvetőbb tulajdonsága, hogy egy publikus fix IP címmel rendelkeznek. Ez a webszerver egy – a Magyar Hosting Kft. által üzemeltett – gazdaságos VPS-en fut, melynek számos előnye közül néhány a legfontosabbak közül: 
* szabadon választható operációs rendszer és hardver konfiguráció
* SSH hozzáférés
* root jogosultság
* skálázhatóság: rugalmasan bővíthető szoftver és hardver

Esetünkben a konkrét konfiguráció a következő:
* Virtuális gép hardver: 
    * 1GB RAM
    * 1 CPU mag
    * 3,3-4,0 GHz Xeon
    * 30GB SSD
    * 1 IP cím
    * 1Gbps internet
* Operációs rendszer: Ubuntu 18.04 LTS Bionic Beaver – x86/x64
* Webszerver: Nginx 1.17.9 ("engine X"/ˌɛndʒɪnˈɛks/EN-jin-EKS)
A szerveroldali logika a PHP 7.2 verziójával, és a CodeIgniter 3.1.11 nyílt forráskódú keretrendszer segítségével valósul meg. A WebSocket szerver szintén PHP, valamint – a függőségek miatt – a C nyelven írt és a PHP alá befordított Libevent könyvtár felhasználásával működő, terminálból indított, közvetlenül az operációs rendszeren futó folyamat.
### Login – Autentikáció
Sokakkal együtt, a CodeIgniter is az MVC tervezési minta mentén valósította meg keretrendszerét. Ebből kifolyólag, a teljes webes felületet, egy controller segítségével érhetjük el. A routolási szabályok értelmében, az URL-ben egy adott kontroller egy adott függvényére, alapesetben konstruktorára hivatkozunk „controller/függvény” módon. A beállított alapútvonal, és a controllerekben definiált átirányítások miatt, ezek használata az URL-ben mellőzhető, legtöbb esetben eleve elérhetetlen. A felhasználónak elegendő a szerver helyét ismernie, IP (vagy domain) cím alapján.
