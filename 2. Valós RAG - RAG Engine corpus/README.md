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

<img width="1120" height="691" alt="Képernyőfotó 2026-12-18 - 14 33 57" src="https://github.com/user-attachments/assets/dc4c286a-db7b-40bf-b9cd-a18a535e296d" />

<img width="1122" height="371" alt="Képernyőfotó 2026-12-18 - 14 37 52" src="https://github.com/user-attachments/assets/d9d696db-2368-4756-9f63-c46d282c900e" />


4. Dokumentum importálása

Megvártam, amíg a rendszer feldolgozta a feltöltött TXT-fájlt. Az importálás sikerességét az Imported státusz jelezte.

Ezután megnyitottam a létrehozott corpust, és a Test in studio lehetőséggel elindítottam a tesztelést.


5. Tesztkérdések és eredmények

A tesztelés során több kérdést is feltettem a rendszernek, hogy ellenőrizzem, megfelelően keresi-e vissza a dokumentumban szereplő információkat.

1. kérdés – Hány palack készült a Pajados Egri Bikavér Grand Superior 2022-ből?

Kapott válasz: 1300 palack.

A válasz helyes, a rendszer megtalálta a dokumentumban szereplő palackszámot.

<img width="963" height="299" alt="Képernyőfotó 2026-12-18 - 14 41 25" src="https://github.com/user-attachments/assets/e7caeb37-8dac-43a3-b957-cff2fa836b19" />

2. kérdés – Hány négyzetméter a Gál Tibor Fúzió?

Kapott válasz: 1400 négyzetméter.

A válasz megfelel a forrásban található adatnak.

<img width="935" height="306" alt="Képernyőfotó 2026-12-18 - 14 42 07" src="https://github.com/user-attachments/assets/72e7f8b7-8b77-4d52-974b-c874e0180533" />

3. kérdés – Melyik évben alapították a pincészetet?

Kapott válasz: 1993.

A rendszer helyesen különbséget tett a család 1992-es hazatérése és a pincészet 1993-as alapítása között.

<img width="981" height="276" alt="Képernyőfotó 2026-12-18 - 14 42 47" src="https://github.com/user-attachments/assets/915f735c-9923-4119-8113-aa91e980829b" />


4. kérdés – Hány pontot adott James Suckling a Pajados 2022-re?

Kapott válasz: 94 pont.

A rendszer helyesen adta vissza a bor értékelését.

<img width="947" height="312" alt="Képernyőfotó 2026-12-18 - 14 43 36" src="https://github.com/user-attachments/assets/cc7a94e2-35c6-4c9a-ae74-b8e3d2e40b27" />


5. kérdés – Milyen szőlőfajtákból készül a Pajados Egri Bikavér Grand Superior 2022?

Kapott válasz: Cabernet franc, kadarka, kékfrankos, pinot noir és syrah.

A rendszer a dokumentumban szereplő összes szőlőfajtát megtalálta.

<img width="946" height="448" alt="Képernyőfotó 2026-12-18 - 14 44 13" src="https://github.com/user-attachments/assets/0702d607-874d-4a3a-a8bc-62d47369d57a" />

6. kérdés – Hány hektár a Síkhegy dűlő?

Kapott válasz: A dokumentum nem tartalmaz erre vonatkozó információt.

Ezzel azt ellenőriztem, hogy a rendszer képes-e kezelni a hiányzó adatokat, és nem próbál-e olyan információt megadni, amely nem szerepel a forrásban.

<img width="939" height="288" alt="Képernyőfotó 2026-12-18 - 14 44 56" src="https://github.com/user-attachments/assets/b7efe99b-edeb-4adb-9f4f-d826a0271293" />


6. Grounding Sources 

A tesztelés során minden Gemini-válasz alatt megjelent a Grounding Sources rész, amely a felhasznált forrásra mutatott. Itt látható volt a `gal_tibor_pinceszet.txt` fájl neve és a hozzá tartozó hivatkozás.

Ez azt jelenti, hogy a RAG Engine a válasz elkészítéséhez a feltöltött dokumentumból visszakeresett információkat használta fel. A forráshivatkozás segítségével ellenőrizhető, hogy a válasz melyik dokumentum alapján készült.

A képernyőképeken a kérdések és a válaszok mellett ezek a forráshivatkozások is láthatók.

7. Összehasonlítás az első feladattal

Az első feladatban a  .txt fájlt közvetlenül a Studio Chathez csatoltam. A Gemini a beszélgetés részeként kapta meg a dokumentum tartalmát, és abból válaszolt.

Ebben a feladatban már egy külön corpust hoztam létre a RAG Engine segítségével. A dokumentum feldolgozása során a rendszer chunkokra bontja a szöveget, embeddingeket készít, majd a kérdés alapján megkeresi a releváns dokumentumrészeket.

A legfontosabb különbség tehát az, hogy az első esetben közvetlenül a feltöltött fájlból dolgozott a modell, míg a második esetben egy külön keresési folyamat segítségével kapta meg a válaszhoz szükséges információkat.


8. Költségek

Megnyitottam a Google Cloud Billing → Reports → Live costs by SKU menüpontot, ahol ellenőriztem a létrehozott erőforrásokhoz kapcsolódó költségeket.

<img width="1134" height="694" alt="Képernyőfotó 2026-12-18 - 14 47 05" src="https://github.com/user-attachments/assets/e17c340f-835c-401f-9dcf-1dfae72d4282" />


Tapasztalatok

A tesztkérdések alapján a rendszer megfelelően visszakereste a szükséges információkat. A hiányzó adatot tartalmazó kérdésnél sem próbált találgatni, hanem jelezte, hogy a dokumentumban nem található meg a keresett információ.

Számomra a legfontosabb különbség az első feladathoz képest az, hogy itt már külön dokumentumfeldolgozás és visszakeresés történik. A chunkolás és az embeddingek segítségével a rendszer a kérdéshez kapcsolódó dokumentumrészeket tudja előkeresni.

Bár mindkét feladatban ugyanazt a Gemini 3.8 Flash modellt használtam, a második, RAG Engine megoldásnál a válaszok jóval lassabban érkeztek meg. Ennek oka lehet a dokumentumrészek visszakeresése és a RAG folyamat többletlépése az egyszerű fájlfeltöltéses megoldáshoz képest.

Összességében ez a feladat már jól bemutatta, hogyan lehet egy saját dokumentumból kereshető tudásbázist létrehozni, és azt egy Gemini alapú rendszerben használni.
