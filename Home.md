Insten hozott a TVWord alkalmazás oldalán!

# Mi is a TVWord?
A TVWord egy kis alkalmazás, amivel nyilvános kijelzőkre lehet kitenni egyszerű tartalmakat távolról, így tájékoztató információt adva látogatóknak egy nyilvános helyen. A tartalmak, és a kijelzők weben keresztül menedzselhetőek, így elég a TV-t egyszer beállítani, és utána új fotók, vagy szövegek fizikai hozzáférés nélkül is beállíthatóak, időzíthetőek.

# Koncepció
Alapvetően két dolgot lehet beállítani a rendszerben:
* eszközöket (Display): itt jelennek meg az üzenetek. Az eszközök egyszerű felhasználóként vannak definiálva, így amikor egy internetre kötött (pl Raspberry Pi támogatással) TV-n megnyitjuk az oldalt, be kell írni az eszköz azonosítóját és jelszavát, és így lehet a tartalmokhoz hozzáférni. 
* kampányok: ezek adják a tartalmat. Egy kampány lehet **szöveges kampány** vagy **képes kampány**. A szöveges kampánynál megadott háttér és betűszínnel egy fix szöveg jelenik meg. A képes kampány esetén egy képet lehet feltölteni, ami teljes képernyőre méretezve jelenik meg a képernyőn. A kampányok rendszeres időközönként váltják egymást egy azon eszközön. A kampányok eszközhöz rendeltek és érvényességi idővel rendelkeznek, így különböző készülékeken, és különböző időpontokban más-más tartalom jeleníthető meg. 
Az eszközöket és kampányokat admin felhasználók menedzselik. 
# Hogyan kell használni?

## Képernyők futtatása

### Belépés
A telepített szerver címét behívva, megjelenik a login képernyő első indításnál. Ilyenkor be kell írni az eszköz azonosítóját és jelszavát, amit az admin felhasználók tudnak létrehozni és módosítani. Az eszköz azonosítótól fog függni, hogy milyen tartalmak jelennek meg az eszközön. 
Célszerű kiválasztani a "felhasználó megjegyzését ebben az ablakban" opciót, amivel az eszköz belépve marad, így a következő alkalommal belépés nélkül betöltődnek a tartalmak.

Megjegyzés: Akár több eszközre is be lehet jelentkezni ugyanazzal az eszköz azonosítóval

### Eszköz beállítása
Belépés után, a beállító képernyő jelenik meg, ahol a következő opciók láthatóak:
* eszköz automatikus indítása: ha ez kiválasztásra kerül a képernyő indítása előtt, akkor a következő alkalommal ez a képernyő már nem jelenik meg, hanem egyből a kívánt tartalom látható. 
* eszköz indítása gomb: ezzel indítható a tartalmak megjelenítése.
* kilépés gomb: ezzel kijelentkezik az eszköz. Ezután más eszközzel be lehet lépni, vagy akár admin felhasználóval is.

### Tartalmak megjelenítése
Az eszköz elindításával a rendszer elkezdi megjeleníteni a rá kiosztott aktív kampányokat. A kampányok lehetnek vegyesen képes és szöveges kampányok, amik egymást követve ismétlődő rendben 30 másodpercenként váltják egymást. A megjelenítésbe a "C" gomb megnyomásával lehet beavatkozni, amikor is megjelenítés megszakad, és az Eszköz beállítás képernyő jelenik meg, ahonnan akár ki is lehet lépni. 

#Adminisztráció
##Belépés
Adminisztrátori belépés megegyezik az eszköz belépéssel, csak más felhasználói név-jelszó szükséges hozzá.

##Kilépés
Minden képernyő alján elérhető a Kilépés gomb. Kilépés nélkül is be lehet zárni az ablakot. Célszerű ezt használni, ha az ember nem akarja beírni a jelszavát minden alkalommal.

##Menü
A képernyő tetején érhetőek el a legfontosabb funkciók:
* Eszközök kezelése
* Kampányok kezelése
* Jelszó módosítás

##Eszközök kezelése
* Eszközök listája: itt lehet megtekinteni a meglévő eszközöket. Törölt eszközök alapból nem jelennek meg, de a "törölt eszközök megjelenítése" opcióval ezeket megjeleníthetjük. Az eszközök főbb adatai mellett Módosítás link található, ami az Eszköz módosítás funkcióba visz. Képernyő alján látható "Létrehozás" linkkel lehet új eszközt beregisztrálni.
* Eszköz létrehozás: eszköz létrehozás során meg kell adni az eszköz nevét, rövid megjegyzést  / leírást, és az eszközhöz tartozó jelszót kétszer. A neve lesz a belépés képernyőn a felhasználói név. A rövid leírás nem jelenik meg sehol. Ez az adminisztrátornak segíthet, hogy mit kell tudni az eszközről. Létrehoz gombbal menthetőek az adatok. Mégsem linkkel az adatok elvesznek. Mindkét esetben az eszköz lista képernyőre jutunk vissza.
* Eszközök módosítása: módosítani az eszköz leírását, jelszavát és státuszát lehet. A jelszó módosítás opcionális: ha mező üresen marad, akkor változatlan lesz a jelszó. A státusz átállításával törölhetjük az eszközt, ami nem jár valós törléssel, de ezután ezzel a képernyővel már nem lehet belépni többet. Az adatok a Mentés gombbal kerülnek mentésre, a Mégsem linkkel a változtatások elvetésre kerülnek.

#Kampányok kezelése
*Kampányok listája

 
