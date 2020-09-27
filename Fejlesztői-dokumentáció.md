# Fejlesztői dokumentáció
## SPECIFIKÁCIÓ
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


