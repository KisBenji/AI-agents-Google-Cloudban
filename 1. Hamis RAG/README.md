# 1. Hamis RAG – Fájl használata a Studio Chatben

## A feladat célja

A feladat során azt próbáltam ki, hogyan tud a Gemini egy feltöltött dokumentumból válaszolni a kérdéseimre. Ehhez a Google Cloud Gemini Platform Studio Chat felületét használtam.

A cél az volt, hogy a modell kizárólag az előre megírt és feltöltött `gal_tibor_pinceszet.txt` fájlban található információkra támaszkodjon. Ha egy kérdésre nem talál választ a dokumentumban, akkor ezt jelezze, és ne egészítse ki a választ saját ismereteivel.

Fontos, hogy ez a megoldás még nem valódi RAG, csak egy dokumentummal kiegészített chatbeszélgetés.

## A feladat végrehajtása

1. Megnyitottam a Google Cloud Gemini Platform felületét.
2. A Studio menüponton belül a Chat felületet választottam.
3. Kiválasztottam egy elérhető modellt. - Gemini 3.8 Flash

4. A `+` jel segítségével feltöltöttem a `gal_tibor_pinceszet.txt` fájlt.
5. A System instructions mezőbe az alábbi utasításokat másoltam be:

   > A választ csak a feltöltött fájlból add meg. A fájl a Gál Tibor Pincészet leírása.
   >
   > Ha a kért tény benne van, add meg a számot vagy a mondatot, magyarul.
   > Ha nincs benne, akkor mondd azt, hogy a fájl ezt nem tartalmazza. Ne pótolj a saját tudásodból.

6. Ezután feltettem az öt megadott kérdést, és ellenőriztem, hogy a Gemini a dokumentum alapján válaszol-e.

<img width="1110" height="716" alt="Képernyőfotó 2026-12-18 - 14 15 49" src="https://github.com/user-attachments/assets/b4ee9eb8-5be0-4227-b55c-a715651b6f77" />


## Tesztkérdések és eredmények

### 1. kérdés – Hány palack készült a Pajados Egri Bikavér Grand Superior 2022-ből?

**Kapott válasz:** 1300 palack.

A válasz helyes, a feltöltött dokumentum egyértelműen tartalmazza a Pajados 2022 bor palackszámát.

<img width="945" height="293" alt="Képernyőfotó 2026-12-18 - 14 21 46" src="https://github.com/user-attachments/assets/3f0a5194-961c-4d7d-bc9d-33fb04959d05" />


---

### 2. kérdés – Hány négyzetméter a Gál Tibor Fúzió?

**Kapott válasz:** 1400 négyzetméter.

A válasz megfelel a dokumentumban szereplő adatnak. A Gál Tibor Fúzió 1400 négyzetméteren működik.

<img width="929" height="201" alt="Képernyőfotó 2026-12-18 - 14 17 03" src="https://github.com/user-attachments/assets/2fbd6615-12f9-4a67-a434-9757d49e75fb" />

---

### 3. kérdés – Melyik évben alapították a pincészetet a birtok saját története szerint?

**Kapott válasz:** 1993.

A válasz helyes. A dokumentum megemlíti, hogy a család 1992 végén tért haza Olaszországból, a pincészet alapítási éve azonban a birtok saját története szerint 1993.

<img width="949" height="266" alt="Képernyőfotó 2026-12-18 - 14 17 21" src="https://github.com/user-attachments/assets/879efe28-6c62-4d86-864d-612c4c3e5617" />


---

### 4. kérdés – Hány pontot adott a James Suckling a Pajados 2022-re?

**Kapott válasz:** 94 pont.

A Gemini helyesen adta meg az értékelést. Ez az adat szintén szerepel a feltöltött borleírásban.

<img width="924" height="226" alt="Képernyőfotó 2026-12-18 - 14 17 34" src="https://github.com/user-attachments/assets/24a78576-0bd3-4b3c-9631-6b0dcb2e07ae" />

---

### 5. kérdés – Hány hektár a Síkhegy dűlő?

**Kapott válasz:** A fájl ezt nem tartalmazza.

Ez a kérdés azért volt fontos, mert a feltöltött dokumentumban a Síkhegy dűlőről szerepelnek információk, de a területének mérete nincs megadva.

A Gemini helyesen jelezte, hogy nem található erre vonatkozó adat, és nem próbált saját ismeretei alapján választ adni.

<img width="945" height="271" alt="Képernyőfotó 2026-12-18 - 14 17 52" src="https://github.com/user-attachments/assets/8b4fe26f-74cd-4697-89ab-e347cadfec1a" />

---

## Összesítés és tapasztalatok

A teszt során mind az öt kérdésre megfelelő választ kaptam. Az első négy kérdésnél a Gemini megtalálta a szükséges információkat a feltöltött dokumentumban. Az ötödik kérdésnél pedig helyesen jelezte, hogy a fájl nem tartalmazza a keresett adatot.

A feladat jól megmutatta, hogy a System instructions segítségével korlátozható a modell válaszadása. Hasznos volt annak ellenőrzése, hogy hiányzó információ esetén nem próbál találgatni.

**Miért nem valódi RAG ez a megoldás?**

Bár a Gemini a feltöltött fájl alapján válaszolt, ez még nem jelent valódi RAG-megoldást. A dokumentum egyszerűen a beszélgetéshez került, és a modell a kérdéssel együtt kapta meg a tartalmát.

Nem történt külön dokumentumfeldolgozás, szövegdarabolás (chunkolás), embeddingkészítés vagy vektoros keresés. Nem jött létre külön kereshető dokumentumtár, vagyis corpus sem.

A valódi RAG esetében a dokumentumokat először feldolgozzuk, kisebb részekre bontjuk, embeddingeket készítünk belőlük, majd a kérdéshez leginkább kapcsolódó részeket keressük vissza. A modell ezek alapján állítja össze a választ.

Összességében ez a feladat egy egyszerű dokumentumalapú kérdezési lehetőséget mutatott be, amely jó kiindulópont a következő, már valódi RAG megoldás kipróbálásához.
