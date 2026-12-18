# 3. feladat – Borászati AI agentek létrehozása és tesztelése

## A feladat célja

A feladat során a második házi feladatban használt borászati szakértői prompt alapján három különböző ágenst hoztam létre a Gemini Platform felületén.

A három elkészített változat:

1. Egyszerű agent, subagentek nélkül.
2. Agent két, AI által létrehozott subagenttel.
3. Agent két, kézzel létrehozott subagenttel.

Mindhárom változatnál ugyanazt a borászati feladatot és a Gemini 3.8 Flash modellt használtam. Így a működésbeli különbségeket elsősorban a felépítés és a subagentek használata alapján tudtam megfigyelni.

## 1. Egyszerű agent létrehozása

Elsőként egy egyszerű, önálló agent hoztam létre a Gemini Platform → Agents → Studio felületen.

**Név:** Borászati szakértő

**Description:**

Szőlőfajták eredetének, termesztési jellemzőinek, borászati tulajdonságainak és aroma- és ízjegyeinek bemutatása.

**Instructions (System prompt):**

```text
Borászati szakértő vagy. Elemezd a megadott szőlőfajtát: xy fajta.

Mutasd be röviden:
1. a fajta eredetét és fő termesztési jellemzőit;
2. a szőlő és a belőle készült bor tulajdonságait;
3. a jellemző aroma- és ízjegyeket;

A választ magyarul, szakmailag pontosan készítsd el.
```

Modellként a Gemini 3.8 Flash modellt választottam. Az első változatnál nem hoztam létre subagenteket, a teljes feladatot egyetlen ágens végezte.

<img width="983" height="699" alt="Képernyőfotó 2026-12-18 - 15 19 53" src="https://github.com/user-attachments/assets/568e9ff8-b26d-464d-9e6d-88b8bb0d7da2" />

### Tesztelés

A Preview felületen a Chardonnay szőlőfajtával próbáltam ki az ágenst. A teszt után elmentettem, majd Deploy segítségével telepítettem.

<img width="1339" height="694" alt="Képernyőfotó 2026-12-18 - 15 24 26" src="https://github.com/user-attachments/assets/0ffd5d95-e15f-4e96-83d0-b552bf338e64" />

A teszt után elmentettem, majd Deploy segítségével telepítettem.

<img width="976" height="731" alt="Képernyőfotó 2026-12-18 - 15 31 33" src="https://github.com/user-attachments/assets/5ea27a5a-64b4-4905-bc99-15ef05321c1e" />

A telepített példányt a Gemini Platform → Agents → Deployments menüpontban nyitottam meg, majd a Playground felületen is elvégeztem a tesztet egy másik fajtával. 

<img width="1146" height="712" alt="Képernyőfotó 2026-12-18 - 15 33 19" src="https://github.com/user-attachments/assets/1f63f6e7-3254-4d7f-b73d-a1eff3725a0d" />


### Events és Trace

A futtatás után az Events és Trace füleket is megnéztem.

A Trace részen az Invocation ID és a Total latency mező jelent meg. A Total latency értéke 0us volt. Az Events fülön az események, külön fülön pedig maga a generált válasz volt látható.

<img width="1156" height="582" alt="Képernyőfotó 2026-12-18 - 15 53 58" src="https://github.com/user-attachments/assets/da41869e-1e15-4a8f-a609-f49bda07010b" />

Mivel ennél a változatnál nem használtam subagenteket, nem történt másik agentnek történő feladatátadás.


## 2. Agent AI által létrehozott subagentekkel

A második változatnál ugyanazt a fő feladatot használtam, de két subagenttel egészítettem ki a megoldást.

A Studio felületén a bal oldali, módosítások leírására szolgáló mezőben kértem az AI-t, hogy hozzon létre két, különböző feladatokra specializálódott subagentet.

A két létrehozott subagent:

- **Szőlőfajta szakértő:** a szőlőfajták eredetével, történetével, elterjedésével és termesztési jellemzőivel foglalkozik.
- **Aroma- és ízszakértő:** a szőlő és a bor tulajdonságait, valamint a jellemző aroma- és ízjegyeket elemzi.

A fő agent feladata maradt a két részfeladat összehangolása és az egységes válasz elkészítése.

<img width="774" height="627" alt="Képernyőfotó 2026-12-18 - 15 42 44" src="https://github.com/user-attachments/assets/a0e56944-fd6e-4d2c-bc58-9a02639d16b8" />


### Tesztelés

A létrehozás után ellenőriztem a vásznon, hogy mindkét subagent megjelent-e, majd a Preview felületen a Chardonnay fajtával teszteltem a működést.

<img width="1226" height="538" alt="Képernyőfotó 2026-12-18 - 15 43 32" src="https://github.com/user-attachments/assets/f83063f5-7913-4da9-bc6d-708829787e71" />

A teszt során két Transfer Agent esemény is megjelent. Ez azt mutatta, hogy a fő ágens mindkét segédágensnek átadta a feladatot.

<img width="967" height="674" alt="Képernyőfotó 2026-12-18 - 15 44 20" src="https://github.com/user-attachments/assets/d84a413f-905d-4917-947b-c2ec9bb3022a" />

A mentés és a Deploy után a telepített példány Playground felületén is elvégeztem a tesztet. Itt szintén sikeresen megtörtént a modellhívás és a két subagenthez történő feladatátadás.

<img width="1142" height="714" alt="Képernyőfotó 2026-12-18 - 15 50 11" src="https://github.com/user-attachments/assets/0ed76e54-04d9-4028-ac0c-e23d5ac45502" />

### Events és Trace

A Trace felületen a futtatás részleteit és az agent hívásokhoz kapcsolódó információkat lehetett ellenőrizni. Így a végső válasz mellett a subagentek bevonása is nyomon követhető volt.

<img width="1156" height="582" alt="Képernyőfotó 2026-12-18 - 15 53 58" src="https://github.com/user-attachments/assets/2c4f9e59-25c8-42b1-8c63-1cb9d5c180a5" />

<img width="651" height="450" alt="Képernyőfotó 2026-12-18 - 15 50 35" src="https://github.com/user-attachments/assets/4c816e36-de02-4b7a-b1a4-4b9c9f1c3fef" />


## 3. Agent kézzel létrehozott subagentekkel

A harmadik változatnál szintén két subagentet használtam, de ezeket már nem az AI segítségével generáltattam, hanem saját magam hoztam létre a Studio vásznán.

A fő ágens neve: **Borászati szakértő – kézi subagentekkel**.

A két subagent feladata megegyezett az előző változatban használtakéval:

<img width="457" height="316" alt="Képernyőfotó 2026-12-18 - 15 55 37" src="https://github.com/user-attachments/assets/f25b22c2-197e-47fb-9bdb-126e20260c04" />


- **Szőlőfajta szakértő:** a fajta eredetének és termesztési jellemzőinek bemutatása.
- **Aroma- és ízszakértő:** a szőlő és a bor tulajdonságainak, valamint az aroma- és ízjegyeknek az elemzése.

A fő agent Instructions mezőjében külön megadtam, hogy a megfelelő részfeladatokhoz használja a két segédágenst, majd azok eredményeiből készítse el a választ.

<img width="822" height="604" alt="Képernyőfotó 2026-12-18 - 16 00 04" src="https://github.com/user-attachments/assets/8b192f75-4163-46a8-b9e3-6fdc110feb80" />

<img width="969" height="589" alt="Képernyőfotó 2026-12-18 - 16 01 45" src="https://github.com/user-attachments/assets/ccdcd876-a4e4-4ee4-a349-bd1302cac3f8" />

### Tesztelés

A Preview felületen először egy általános Chardonnay kérdést tettem fel. Ennél nem látszott subagent hívás.

Ezután külön kértem, hogy mutassa be a fajta ízvilágát. Ennél a kérdésnél már megjelent a megfelelő subagent meghívása.

<img width="640" height="238" alt="Képernyőfotó 2026-12-18 - 16 04 48" src="https://github.com/user-attachments/assets/f0231246-8dd0-45d0-bdb0-2cc24bea695c" />

Ez érdekes különbség volt a második változathoz képest. Az AI által létrehozott subagenteknél az általános kérdés esetén is megtörtént a feladatátadás, a kézzel létrehozottaknál viszont a konkrétabb kérdés segítette elő a megfelelő subagent aktiválását.

### Events és Trace

A Trace alapján már egy általános, például a Chardonnay fajtára vonatkozó kérdés esetén is meghívásra került subagent. Amikor viszont kifejezetten a fajta ízvilágának bemutatását kértem, az Events részen is megjelent a megfelelő Transfer Agent esemény.

A teszt alapján a kézzel létrehozott subagentek az általános kérdések megválaszolásában is részt vehettek, a konkrétabb kérés pedig a megfelelő specializált segédágens bevonását eredményezte.


<img width="1130" height="626" alt="Képernyőfotó 2026-12-18 - 16 09 59" src="https://github.com/user-attachments/assets/b7068f21-ca69-4403-ae6b-751023146907" />

<img width="651" height="449" alt="Képernyőfotó 2026-12-18 - 16 10 20" src="https://github.com/user-attachments/assets/df50f7e4-edcb-4a85-8bbb-44e5d8074fc4" />


## 4. Összesítés

A tesztelés során az alábbi különbségeket tapasztaltam:

| Ágens | Felépítés | Tapasztalat |
|---|---|---|
| Egyszerű ágens | Egy fő ágens, subagentek nélkül | Közvetlenül válaszolt a kérdésre. |
| AI által létrehozott subagentek | Egy fő ágens és két segédágens | Az általános kérdésnél mindkét segédágens meghívásra került. |
| Kézzel létrehozott subagentek | Egy fő ágens és két saját kezűleg létrehozott segédágens | A konkrét ízvilágra vonatkozó kérdésnél történt subagenthívás. |

A legfontosabb különbséget a subagentek aktiválásánál tapasztaltam. A második változatnál automatikusabban történt a feladatok szétosztása, míg a harmadiknál a kérdés pontos megfogalmazása is fontos volt.

## 5. A három agent összehasonlítása

A három agent közötti fő különbség a felépítésükben és a feladatok elosztásában volt.

Az első, egyszerű agent egyetlen fő agentből állt, amely önállóan válaszolt a szőlőfajtákkal kapcsolatos kérdésekre. A vásznon ezért nem jelentek meg külön segédagentek. A Traceben a fő agent futását tudtam megvizsgálni.

A második agentnél az AI segítségével hoztam létre két specializált subagentet. A vásznon már látható volt a fő agent és a két segédagent kapcsolata. A tesztelés során az Events nézetben két Transfer Agent esemény jelent meg, vagyis a fő agent mindkét segédagentnek továbbította a feladatot.

A harmadik agent felépítése hasonló volt, de a két subagentet már kézzel hoztam létre és konfiguráltam. A Traceben azt tapasztaltam, hogy egy általános Chardonnay kérdésnél is történt subagenthívás. A konkrét ízvilágra vonatkozó kérdésnél pedig az Events nézetben is megjelent a megfelelő Transfer Agent esemény. Ez alapján a kézzel kialakított megoldásnál is megfigyelhető volt a feladatok segédagentek közötti elosztása.

A Cloud Run webalkalmazás más megközelítést jelentett. Ott egy kész webes felületen keresztül lehetett használni az alkalmazást, míg a Gemini Platformon közvetlenül az agentek felépítését, kapcsolatait és működését is meg tudtam vizsgálni. A vászon és a Trace különösen hasznos volt annak megértéséhez, hogyan dolgozik együtt a fő agent és a subagentek.

Összességében az egyszerű agent felépítése volt a legáttekinthetőbb, az AI által létrehozott subagentekkel gyorsan lehetett többagent-es rendszert kialakítani, a kézi létrehozás pedig nagyobb kontrollt adott a subagentek beállítása felett.

## 6. Takarítás és költségek ellenőrzése

A feladat végén a Google Cloud Billing → Reports → Live costs by SKU menüpontban ellenőrzöm a létrehozott erőforrásokhoz kapcsolódó költségeket.

<img width="1141" height="704" alt="Képernyőfotó 2026-12-18 - 16 29 20" src="https://github.com/user-attachments/assets/df779a50-6aaf-446e-a9c8-ccab53419b0d" />

