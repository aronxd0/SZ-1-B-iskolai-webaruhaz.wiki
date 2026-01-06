# **SZ1-B Iskolai webáruház**

## **Specifikáció**

### Áttekintés:
A dokumentumban egy webáruház rendszer backend és frontend komponenseinek specifikációját, valamint az ezekhez tartozó folyamat- és adatmodellt mutatjuk be. A frontend reszponzív kialakítású, így a rendszer teljes funkcionalitása elérhető asztali számítógépen, táblagépen és mobiltelefonon egyaránt. A rendszer tartalmazza a felhasználói oldal funkcióit (termékek böngészése, vásárlás, véleményezés), valamint az üzemeltetői felületet (karbantartás, statisztikai adatok, adminisztráció).
Felhasználói azonosítás és jogosultságkezelés:
A rendszerben a bejelentkezés nem kötelező, azonban a fiókok között  négy különböző felhasználói szint érhető el:
* Diák
* Tanár
* Webbolt adminisztrátor
* Adminisztrátor


A Diák és Tanár fiókok funkcionális szempontból azonosak, a megkülönböztetés csupán névleges. A Webbolt Adminisztrátor és az Adminisztrátor rendelkezik kiterjesztett jogosultságokkal, melyek elsősorban az üzemeltetéshez és karbantartáshoz kapcsolódnak.
A rendszer jogosultsági szintjei az alábbi funkciókat határozzák meg:
Vendég (bejelentkezés nélkül): termékek böngészése.
Bejelentkezett felhasználó (Diák/Tanár): kosár használata, vásárlás, vélemények írása és rendelési előzmények megtekintése.
Webbolt Adminisztrátor: termékek karbantartása (új felvétele, szerkesztés, törlés), valamint azok csoportos importálása (CSV, XLS), vélemények jóváhagyása/elutasítása, statisztikai kimutatások megtekintése.
Adminisztrátor: minden fenti funkció mellett közvetlen SQL-parancs futtatása, adatbázis biztonsági mentés (export) és visszaállítás (import), valamint naplózás.


### Általános felhasználói modulok (Diák, Tanár):
Termékek megjelenítése
A termékek három különböző nézetben jeleníthetők meg:
* táblázatos nézet (kompakt),
* kiskártyás nézet (közepes részletességű),
* nagykártyás nézet (részletes).


A terméklista szűrési és rendezési funkciókat is tartalmaz, amelyek a termékek különböző tulajdonságai szerint alkalmazhatók. A kereső nemcsak a termék nevében, hanem a leírásában is képes kifejezéseket keresni. A rendszer támogatja a részletes keresést is a pontosabb találatok érdekében.

### Termékadatlap
Egy termékre kattintva részletes nézet nyílik meg, ahol a felhasználó megtekintheti a termékleírást, a hozzá kapcsolódó véleményeket. A bejelentkezett felhasználók számára elérhetővé válik a kosárba helyezés lehetősége és új véleményt is írhatnak.
Kosárkezelés
A kosár tartalmazza a felhasználó által kiválasztott termékeket.
Funkciói:
* mennyiségek módosítása,
* egyes tételek eltávolítása,
* teljes és részletes árkalkuláció megjelenítése.


A kosár tartalma nem törlődik, csak abban az esetben ha a felhasználó megrendelte a kosár tartalmát. A vásárlási folyamat a kosár áttekintése után folytatódik az adatok megadásával: név, e-mail cím, telefonszám, szállítási mód és cím, fizetési mód. A felhasználó megjegyzést is fűzhet a rendeléshez. A folyamat végén a rendszer összefoglaló e-mailt küld a megadott adatok és a rendelés tartalmának részleteivel, továbbá menti a rendelést az adatbázisba.

### Véleményezés
A bejelentkezett felhasználók véleményt írhatnak a termékekhez. A vélemények megjelenését az Adminisztrátorok ellenőrzik: jóváhagyás esetén publikussá válnak, elutasítás esetén rejtve maradnak.
Üzemeltető oldali (Admin, Webbolt Admin) modulok:
A karbantartási és üzemeltetési modulokhoz Admin és Webbolt Admin jogosultság szükséges.
Webbolt Adminisztrátor:
* termékek kezelése (szerkesztés, törlés, újak felvétele),
* vélemények moderálása,
* statisztikai adatok megtekintése.


Adminisztrátor:
* közvetlen SQL-parancs futtatás,
* adatbázis import/export (biztonsági mentés és visszaállítás),
* napló megtekintése

