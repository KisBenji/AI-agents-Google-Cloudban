# 2. Valós RAG – RAG Engine corpus

## A feladat célja

A második feladatban az előző gyakorlatban használt `gal_tibor_pinceszet.txt` fájllal dolgoztam tovább. Most viszont már nem egyszerűen feltöltöttem a dokumentumot a Gemini Chatbe, hanem létrehoztam belőle egy külön kereshető tudásbázist a RAG Engine segítségével.

A cél az volt, hogy megismerjem a RAG Engine működését, a corpus létrehozását, a dokumentum importálását és a források visszakeresését.

### 1. Cloud Storage bucket létrehozása

Első lépésként megnyitottam a Google Cloud Console felületén a Cloud Storage szolgáltatást, majd létrehoztam egy új bucketet.

Beállítások:
- Bucket neve: `bortudas`
- Régió: `europe-west4`
- Feltöltött fájl: `gal_tibor_pinceszet.txt`

A fájl feltöltése után feljegyeztem a bucket elérési útját is, amelyet a későbbi importálásnál használtam.

**Bucket útvonala:** `gs://bortudas`

<img width="1170" height="487" alt="Képernyőfotó 2026-12-18 - 14 31 42" src="https://github.com/user-attachments/assets/fa77d6ef-c20d-4e05-b694-144d6125b7be" />

---

### 2. RAG Engine megnyitása

A Gemini Platformon az Agents menüpont alatt megnyitottam a Search & RAG, majd a RAG Engine felületet.

A régiót `europe-west4` értékre állítottam, hogy megegyezzen a Cloud Storage bucket régiójával.

<img width="1433" height="404" alt="Képernyőfotó 2026-12-18 - 14 33 05" src="https://github.com/user-attachments/assets/99f728db-2b44-4d29-a3ad-1c62de7b55ed" />

---

### 3. Corpus létrehozása

A Create corpus lehetőséget választottam, majd megadtam a szükséges beállításokat.

| Beállítás | Érték |
|---|---|
| Corpus name | Bortudas |
| Data source | Select from Google Cloud Storage |
| Storage path | A létrehozott bucket útvonala |
| Embedding model | Text Multilingual Embedding 002 |
|Vector database | RagManaged Cloud Spanner |


4. Dokumentum importálása

Megvártam, amíg a rendszer feldolgozta a feltöltött TXT-fájlt. Az importálás sikerességét az Imported státusz jelezte.

Ezután megnyitottam a létrehozott corpust, és a Test in studio lehetőséggel elindítottam a tesztelést.

Képernyőkép:

<!-- Ide kerül az Imported státusz és a corpus képe. -->

5. Tesztkérdések és eredmények

A tesztelés során több kérdést is feltettem a rendszernek, hogy ellenőrizzem, megfelelően keresi-e vissza a dokumentumban szereplő információkat.

1. kérdés – Hány palack készült a Pajados Egri Bikavér Grand Superior 2022-ből?

Kapott válasz: 1300 palack.

A válasz helyes, a rendszer megtalálta a dokumentumban szereplő palackszámot.

Képernyőkép:

<!-- Ide kerül a kérdés és a válasz képernyőképe. -->

2. kérdés – Hány négyzetméter a Gál Tibor Fúzió?

Kapott válasz: 1400 négyzetméter.

A válasz megfelel a forrásban található adatnak.

Képernyőkép:

<!-- Ide kerül a kérdés és a válasz képernyőképe. -->

3. kérdés – Melyik évben alapították a pincészetet?

Kapott válasz: 1993.

A rendszer helyesen különbséget tett a család 1992-es hazatérése és a pincészet 1993-as alapítása között.

Képernyőkép:

<!-- Ide kerül a kérdés és a válasz képernyőképe. -->

4. kérdés – Hány pontot adott James Suckling a Pajados 2022-re?

Kapott válasz: 94 pont.

A rendszer helyesen adta vissza a bor értékelését.

Képernyőkép:

<!-- Ide kerül a kérdés és a válasz képernyőképe. -->

5. kérdés – Milyen szőlőfajtákból készül a Pajados Egri Bikavér Grand Superior 2022?

Kapott válasz: Cabernet franc, kadarka, kékfrankos, pinot noir és syrah.

A rendszer a dokumentumban szereplő összes szőlőfajtát megtalálta.

Képernyőkép:

<!-- Ide kerül a kérdés és a válasz képernyőképe. -->

6. kérdés – Hány hektár a Síkhegy dűlő?

Kapott válasz: A dokumentum nem tartalmaz erre vonatkozó információt.

Ezzel azt ellenőriztem, hogy a rendszer képes-e kezelni a hiányzó adatokat, és nem próbál-e olyan információt megadni, amely nem szerepel a forrásban.

Képernyőkép:

<!-- Ide kerül a kérdés és a válasz képernyőképe. -->

6. Grounding Sources ellenőrzése

A válaszok után ellenőriztem a Grounding Sources részt is. A Gemini a válasz mellett vagy alatt forráshivatkozást jelenített meg, amely a feltöltött gal_tibor_pinceszet.txt fájlra mutatott.

A hivatkozás megnyitásával ellenőrizni tudtam, hogy a rendszer melyik dokumentumrészletet használta fel a válasz elkészítéséhez.

Ez azért hasznos, mert így nemcsak a választ látom, hanem azt is, hogy milyen forrás alapján született.

Képernyőkép:

<!-- Ide kerül a Grounding Sources hivatkozást és a TXT-fájl nevét mutató kép. -->

7. Összehasonlítás az első feladattal

Az első feladatban a TXT-fájlt közvetlenül a Studio Chathez csatoltam. A Gemini a beszélgetés részeként kapta meg a dokumentum tartalmát, és abból válaszolt.

Ebben a feladatban már egy külön corpus-t hoztam létre a RAG Engine segítségével. A dokumentum feldolgozása során a rendszer chunkokra bontja a szöveget, embeddingeket készít, majd a kérdés alapján megkeresi a releváns dokumentumrészeket.

A legfontosabb különbség tehát az, hogy az első esetben közvetlenül a feltöltött fájlból dolgozott a modell, míg a második esetben egy külön keresési folyamat segítségével kapta meg a válaszhoz szükséges információkat.

A Grounding Sources hivatkozás további segítséget adott a forrás ellenőrzéséhez.

8. Erőforrások törlése és költségek ellenőrzése

A feladat végén elvégeztem a szükséges takarítást, hogy ne maradjanak feleslegesen létrehozott, költséget generáló erőforrások.

Töröltem a létrehozott RAG Engine corpust.

Ellenőriztem, hogy a Spanner tier állapota Unprovisioned legyen.

Töröltem a Cloud Storage bucketet.

Megnyitottam a Billing menüpontot.

A Reports részen belül a Live costs by SKU nézetben ellenőriztem a költségeket.

Képernyőkép:

<!-- Ide kerül a takarítás és a Billing ellenőrzésének képe. -->

Összesítés és tapasztalatok

A második feladat során sikerült megismernem a Google Cloud RAG Engine működését, és létrehoztam egy külön corpus-t a korábban használt borászati dokumentumból.

A tesztkérdések alapján a rendszer megfelelően visszakereste a szükséges információkat. A hiányzó adatot tartalmazó kérdésnél sem próbált találgatni, hanem jelezte, hogy a dokumentumban nem található meg a keresett információ.

Számomra a legfontosabb különbség az első feladathoz képest az, hogy itt már külön dokumentumfeldolgozás és visszakeresés történik. A chunkolás és az embeddingek segítségével a rendszer a kérdéshez kapcsolódó dokumentumrészeket tudja előkeresni.

A Grounding Sources különösen hasznosnak bizonyult, mert a válaszok forrása is ellenőrizhetővé vált.

A gyakorlat végén a létrehozott erőforrásokat töröltem, és a Billing felületen is ellenőriztem a költségeket.

Összességében ez a feladat már jól bemutatta, hogyan lehet egy saját dokumentumból kereshető tudásbázist létrehozni, és azt egy Gemini-alapú rendszerben használni.
