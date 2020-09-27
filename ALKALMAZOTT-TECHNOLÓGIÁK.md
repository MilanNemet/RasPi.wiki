## HARDVER
Minden a projekt során alkalmazott eszköz, informatikai kvázi darabjegyzék.

### Raspberry Pi 4 – Mikroszámítógép
A Raspberry Pi egy bankkártya méretű, egyetlen áramköri lapra integrált BCM2835 alapú egykártyás számítógép, amelyet az Egyesült Királyságban fejlesztettek oktatási célokra. Amellett, hogy nagyon költséghatékony, legfrissebb modellje a Raspberry Pi 4 Model B – amely 2019. június 24-én jelent meg – egy 1,5 GHz-es, 64 bites, négymagos ARM A72 processzorral, integrált WiFi-vel és Bluetooth 5-tel, USB 3 csatlakozóval és 4K-s dupla HDMI monitor csatlakozóval rendelkezik. Ezek ideálissá teszik, hogy egy az enyémhez hasonló, internetről elérhető távoli alkalmazást futtasson, ami képes kihasználni e több magos rendszer nyújtotta előnyöket. A GPIO pinek között megtalálható a hardveres impulzusszélesség-moduláció, csak úgy, mint az I2C és az SPI interfész. Mindkettő kimondottan jól jön szenzorokkal való kommunikáció során.

### Adafruit LIS3DH – Accelerometer
A LIS3DH egy nagyon népszerű, kis fogyasztású, háromtengelyes gyorsulásmérő. Olcsó, de szinte minden „extra” benne van, amire szükségünk lehet egy ilyen eszköz használata során.
* háromtengelyes érzékelés, 10 bites pontosság
* ±2g/±4g/±8g/±16g választható méréshatár, mely fordítottan arányos a precizitással
* I2C és SPI interfész kompatibilis
* opcionális megszakítás kimenet
* koppintás és szabadesés érzékelés

### Adafruit TB6612 – Motor Driver
Beépített Dupla H-Híd, 1.2 Amperes terhelhetőségig. Ez a motor driver képezi sok nagyobb motorvezérlő alapját és képes egyidejűleg meghajtani két DC motort is. Mivel az elektromos motorok – főleg indulásnál – nagy áramot vesznek fel, ezért veszélyes lenne őket közvetlenül mikroszámítógépre vagy mikrokontrollerre kapcsolni. Több, mint valószínű, hogy a motor károsítaná ez eszközt. Többek közt azért is használunk motor drivereket, hogy ezt elkerüljük.

### RaspiCam – Full HD kamera modul
A Raspberry PI Alapítvány által kifejlesztett kamera modul, speciálisan a Raspberry PI számítógéphez. A modul maga egy igen kisméretű 5MP felbontású integrált lapka. Méretei: 25mm x 20mm x 9mm. Tömege mindössze 3 gramm. Rendkívül jól használható minden olyan projektben, ahol a felbontáson kívül a méret és a tömeg is fontos.

A kamera közvetlenül csatlakozik a Raspberry PI-hez egy rövid szalagkábel segítségével. A modul a Raspberry PI-n található - direkt a kamera modulnak kialakított - CSI interfészre csatlakozik. A CSI busz extrém sebességű adatátvitelt biztosít a kamera és a processzor (BCM2835) között, a kamera pixel-adatainak továbbításához.

A kamera szenzor 5 megapixeles natív felbontásra képes, fix fókuszú lencsével az alaplapon. Támogatja a fullHD videó rögzítést H264 formátumban. Videó képességei: 1080p - 30 kép/mp, 720p - 60 kép/mp, 480p - 90 kép/mp, és direkt támogatással rendelkezik a hivatalos Raspbian operációs rendszeren.

## OPERÁCIÓS RENDSZER
Volt róla szó, hogy a vékonykliens böngészőben fut, ezért is nevezhetjük platformfüggetlennek. Másfelől a távoli alkalmazásról ez már nem teljesen mondható el. A .NET Core keretrendszer lehetőséget biztosít rá, hogy a forráskódunk hordozható legyen, de maga a lefordított program már nem lesz az. Az IoT alkalmazásomnak és a webszervereknek is a jellemző környezete egy tőről fakad.

### Általános (HAL, memória kezelés, ütemezés)
Pontosan miről is van szó?
Minden alkalmazás, valamilyen operációs rendszer szolgáltatásait veszi igénybe, ez a működésének az alapfeltétele. Ez a szolgáltatás tömören összefoglalva a számítógép hardveréhez való hozzáférés. Ez jellemzően az adott operációs rendszerben egy API-n keresztül valósul meg, és nem is közvetlen hozzáférést nyújt a hardverhez, hanem több rétegen keresztül érjük csak el valamilyen kliens-szerver működés következtében. Ezen keresztül fogja elvégezni az operációs rendszer többek közt a memória és a processzor idő allokációját az alkalmazások között, jó előre meghatározott szabályok és algoritmusok alapján.

### Unix – Linux
A fentiekre egy lehetséges megoldást nyújt a Linux kernel, amit fejlesztője eredetileg azért készített, hogy kipróbálja a 386-os processzorok védett módjában rejlő lehetőségeket. Kezdetben ez egy nagyon primitív rendszermag volt, egy végzős egyetemista tákolmánya, de a nyílt forráskódnak köszönhetően mostanra talán a legelterjedtebb operációs rendszernek mondhatjuk, tekintve, hogy erre épül az összes Android telefon rendszere, de a szerverfarmok nagy része is Linux alapú rendszereket futtat. A Linux egy Unix szerű operációs rendszer, jól megfigyelhetőek rajta régi Unix vonások, főként CLI módban alkalmazva.

### Debian/Raspbian
Másfelől miről is beszélünk, amikor a Linuxot emlegetjük?
Egy operációs rendszer, nem csak a rendszermagból áll. A Linux kernelt megvalósító minden disztribúcióra is szoktak Linuxként hivatkozni, de ezek már hozzáadott extra modulokat is tartalmaznak, elég csak a GUI-re gondolni. Ezekből számtalan változat elérhető már, és a legtöbb ingyen. Legismertebb az Ubuntu, de manapság már nagy népszerűségnek örvend a CentOS, Fedora, Mate, Mint,  RedHat stb.

Egy ilyen disztribúció a Debian is, aminek elkészítették kifejezetten Raspberry Pi-re szánt pehely súlyú változatát, mely frappánsan a Raspbian nevet kapta. Ez egyben a hivatalos operációs rendszere is az eszköznek, közvetlenül a gyártó ajánlásával.

## SOFTWARE
Néhány alkalmazott technológia a teljesség igénye nélkül, csak a jelentősebbekre szorítkozva.

### Bash – Shell
A bash egy unix rendszerhéj, a legtöbb Linux rendszeren, valamint az OS X rendszereken a bash az alapértelmezett rendszerhéj. A bash-t a GNU GPL licenc alatt publikálták, tehát szabad szoftver. Az alkalmazásszerveren egy bash szkript fut le bootolás közben a háttérben, ez indítja el a távoli alkalmazást, és a kamera streaminget is, minden bekapcsolás alkalmával.

### Python – CircuitPython
A Python egy általános célú, nagyon magas szintű programozási nyelv, melyet Guido van Rossum holland programozó kezdett el fejleszteni 1989 végén, majd hozott nyilvánosságra 1991-ben. A nyelv tervezési filozófiája az olvashatóságot és a programozói munka megkönnyítését helyezi előtérbe a futási sebességgel szemben. Az erre épülő CircuitPython egy olyan könyvtár, amelynek célja az olcsó mikrokontrollereken történő kísérletezés és kódolás megkönnyítése, valamint a gyártó saját fejlesztésű eszközeinek közvetlen elérése és könnyű kezelése.

### C# .NET
A C# a Microsoft által a .NET keretrendszer részeként kifejlesztett jól strukturált, általános célú, erősen típusos, objektumorientált programozási nyelv. A nyelv alapjául a C++ és a Java szolgált. Tökéletes összhangban van a szintén Microsoft által gondozott „Visual Studio” integrált fejlesztői környezettel, ami a fejlesztést hatékonnyá és gördülékennyé teszi. Ráadásként a hibakeresés és teljesítményanalízis széles tárházát biztosítja.

### PHP – CodeIgniter, Libevent 
A PHP egy általános szerveroldali szkriptnyelv dinamikus weblapok készítésére. Az első szkriptnyelvek egyike, amely külső fájl használata helyett HTML oldalba ágyazható.

Az erre épülő CodeIgniter egy nyílt forráskódú, gyors alkalmazásfejlesztés elvű webes keretrendszer, dinamikus webhelyek PHP-vel történő felépítéséhez.
A Libevent olyan API, amely mechanizmust biztosít egy callback függvény meghívására, amikor egy adott esemény bekövetkezik egy fájl leíróján, vagy egy megadott időkorlát lejárta után. Ezenkívül kiválthatják az eseményt szignálok vagy rendszeres időtúllépések is.

### HTML – CSS – JavaScript – Chart.js
A HTML egy leíró nyelv, melyet weboldalak készítéséhez fejlesztettek ki, és mára már internetes szabvánnyá vált a W3C támogatásával. Az aktuális változata az 5, mely az SGML általános jelölőnyelv egy konkrét alkalmazása.

A CSS a számítástechnikában egy stílusleíró nyelv, mely a HTML vagy XHTML típusú strukturált dokumentumok megjelenését írja le. Ezenkívül használható bármilyen XML alapú dokumentum stílusának leírására is. A CSS specifikációját is a W3C Konzorcium felügyeli.

A JavaScript programozási nyelv egy objektumorientált, prototípus alapú szkriptnyelv, amelyet weboldalakon elterjedten használnak. Az ebben írt kódokat a böngészők interpretálják futásidőben.

A Chart.js egy ingyenes, nyílt forráskódú JavaScript könyvtár az adatok megjelenítéséhez, amely 8 diagramtípust támogat: oszlop, vonal, terület, kör, buborék, pókháló, polár és pont. A második legnépszerűbb JS grafikonrajzoló könyvtár a GitHubon, ráadásul MIT licenc alatt érhető el.

### JSON
A JSON (JavaScript Object Notation) egy kis méretű, szöveg alapú szabvány, jellemzően hálózati adatcserére. Ember számára is jól olvasható, és az XML-nél kevésbé redundáns megoldás. A JavaScript szkriptnyelvből alakult ki egyszerű adatstruktúrák és asszociatív tömbök reprezentálására. A JavaScripttel való kapcsolata ellenére nyelvfüggetlen, több nyelvhez is van értelmezője.

## PROTOKOLLOK
Sokszor említésre kerülnek a szakdolgozatban különböző protokollok. Az informatikában a protokoll egy egyezmény, de jure vagy de facto szabvány, amely leírja, hogy a hálózat résztvevői miképp tudnak egymással kommunikálni. Ez többnyire a kapcsolat felvételét, kommunikációt, adat továbbítást és végül kapcsolatbontást jelent.

### WebSocket
A WebSocket internetes technológia, ami kétirányú, duplex kommunikációs csatornák kiépítését teszi lehetővé egyetlen TCP protokollon keresztül. Kifejlesztésének fő motivációja volt, hogy a webböngészőben futó alkalmazás képes legyen a szerverrel való kétirányú kommunikációra a Comet barkácsmegoldásai nélkül, bizonyos esetekben a szükségtelen fejlécforgalom akár 500:1 - 1000:1 arányú, és a késleltetés 3:1 arányú csökkentésével. A WebSocket technológiát megelőzően nem volt lehetséges komplexebb, a szerverrel valós idejű kommunikációt igénylő webes alkalmazást – pl. csevegő alkalmazások, játékok, levelezőkliensek – a HTTP-kapcsolat nem rendeltetésszerű használata nélkül megvalósítani.

### UDP
A User Datagram Protocol (UDP) az internet egyik alapprotokollja. Feladata datagram alapú szolgáltatás biztosítása, azaz rövid, gyors üzenetek küldése. Jellemzően akkor használják, amikor a gyorsaság fontosabb a megbízhatóságnál, mert az UDP nem garantálja a csomag megérkezését.

### RTMP
Egy valós idejű üzenetküldési protokoll, amit streaming szolgáltatók használnak hang és videó átvitelre. Mi is ezt használjuk, amikor élő adatfolyamot indítunk saját YouTube csatornánkra.
