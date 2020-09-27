## LOGIN
Ahhoz, hogy elérjük az alkalmazás kezelőfelületét, kövessük a következő lépéseket:
* nyissunk meg egy webböngészőt
* a böngésző címsorába írjuk be a http://79.172.214.20:56000 címet
* az oldal betöltése után kezdjük meg a bejelentkezési folyamatot

### Bejelentkezés
Ha minden rendben ment, a következő képernyő fogadja a felhasználót:

![user_login](https://github.com/MilanNemet/RasPi/blob/master/user_login.jpg)

Ha nem ez a képernyő fogad bennünket, hanem valamilyen hibaüzenet kapunk, ellenőrizzük az internet kapcsolatot és a hálózati beállításokat. Ha mindent rendben találtunk, és az oldal mégsem tölt be, forduljunk a rendszergazdához.

Adjuk meg a felhasználónevet (milan) és a jelszót (Jedlik123) a megfelelő beviteli mezőkben, majd kattintsunk a bejelentkezés gombra.

### Váró
Sikeres bejelentkezés után, ha a távoli eszköz még nem csatlakozott, a következő képernyő fogad minket:

![user_reception](https://github.com/MilanNemet/RasPi/blob/master/user_reception.jpg)

Itt valóban nincs más tennivaló, mint várni, amíg az eszköz csatlakozik. Ez az oldal 5 másodpercenként frissül, és amint a csatlakozás megtörtént, átirányít a vezérlő panelre.

## VEZÉRLŐ PANEL
Innentől a vezérlő panelen keresztül 100%-os funkcionalitású hozzáférésünk van az eszközhöz, ami a következőket jelenti valós időben:

1.	élő videókapcsolat
2.	távvezérlés a motorok működtetésével
3.	szenzoros monitorozás, kinematikus visszacsatolás

![user_controlpanel](https://github.com/MilanNemet/RasPi/blob/master/user_controlpanel.jpg)

### 1. YouTube stream
Az élő közvetítés követése a videóba kattintva érhető el. (8. ábra / 1. pont)
### 2. Irányítás
Az eszköznek küldhetünk vezérlő parancsokat egérrel és billentyűzettel is. (8. ábra / 2. pont)
Egér esetén a megfelelő gombra kattintva, billentyűzettel pedig a megfelelő nyilak használatával. A vezérlés aktiválásáról az érintett gomb(ok)tól halványkék visszajelzést kapunk. Ha nem szeretnénk folyamatosan nyomva tartani a gombokat, a Toggle kapcsoló megnyomásával átállíthatjuk őket billenő kapcsoló üzemmódba.
### 3. Mozgásállapot monitorozás
A szenzor mindenkori gyorsulás és sebesség értékeiről tájékoztatást kapunk egy virtuális háromdimenziós koordináta rendszerben, ahol az adott tengelyen mért értékek leolvashatók a megfelelő grafikonról. A bal oszlopban láthatók a gyorsulás, a jobban a sebesség értékek, a sorok pedig fentről lefelé sorban az x, y és z tengelyeknek felelnek meg.
### 4. Téma váltás
A helyzetből adódó jobb láthatóság érdekében, a Ctrl+Alt+Shift+B billentyű kombinációval tudunk váltani egy világos és egy sötét téma között a vezérlő panel betöltése után.




