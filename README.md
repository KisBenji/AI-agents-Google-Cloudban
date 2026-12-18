# AI agentek és RAG 

<img width="1200" height="840" alt="image" src="https://github.com/user-attachments/assets/50a29590-009d-4af0-9c3d-00476d2973e6" />

## AI agentek

Az **AI agentek** olyan, meghatározott célra és utasításokra konfigurált AI rendszerek, amelyek képesek **önállóan végrehajtani egy adott feladatot**. Nem csupán egy kérdésre válaszolnak, hanem a feladat jellegétől függően több lépést is végrehajthatnak, eszközöket használhatnak, információkat dolgozhatnak fel és más agentekkel is együttműködhetnek.

### Egy agent működésének alapját általában az alábbi elemek adják:

- **Instructions:** meghatározzák az agent szerepét, célját és működési szabályait.
- **Model:** az AI modell, amely az információk feldolgozását és a válaszok elkészítését végzi.
- **Tools:** olyan eszközök és szolgáltatások, amelyeket az agent a feladata végrehajtásához használhat.
- **Subagentek:** specializált segédagentek, amelyek egy nagyobb feladat meghatározott részét végzik el.

A subagentek alkalmazásával egy összetettebb feladat több kisebb részre bontható. A **fő agent** meghatározza, melyik segédagentre van szükség, továbbítja neki a megfelelő részfeladatot, majd felhasználja az eredményét a végső válasz elkészítéséhez.

**Hasznossága:** az agentek segítségével összetettebb munkafolyamatok automatizálhatók, a subagentek pedig lehetővé teszik, hogy az egyes részfeladatokat specializált AI-rendszerek végezzék.

---

## A RAG és az AI agentek kapcsolata

A **RAG és az AI agentek nem egymás alternatívái, hanem egymást kiegészítő technológiák.**

A RAG biztosítja a külső tudásbázisból történő információ-visszakeresést, míg az agent meghatározza, hogyan használja fel ezeket az információkat a feladat megoldásához. Egy agent például felismerheti, hogy a felhasználó kérdésének megválaszolásához szükség van egy dokumentum tartalmára, lekérdezheti a RAG-rendszert, majd a visszakapott információk alapján elkészítheti a választ.

A két technológia együtt különösen hasznos lehet olyan alkalmazásokban, ahol nemcsak általános kérdésekre kell válaszolni, hanem nagyobb mennyiségű saját dokumentumot, szakmai tudásanyagot vagy vállalati információt is fel kell használni.

### A két technológia fő különbsége

- **RAG:** azt biztosítja, hogy az AI a megfelelő külső információkhoz hozzáférjen.
- **AI agent:** azt határozza meg, hogyan hajtsa végre a feladatot, és hogyan használja fel a rendelkezésére álló információkat és eszközöket.
- **RAG + Agent:** együttes alkalmazásukkal olyan intelligens rendszerek építhetők, amelyek saját tudásbázisból keresnek információt, majd ezek alapján összetettebb feladatokat is elvégeznek.
Tartalom:

[1. Hamis RAG](./1.%20Hamis%20RAG/README.md)

[2. Valós RAG – RAG Engine corpus](./2.%20Valós%20RAG%20-%20RAG%20Engine%20corpus/README.md)

[3. Agents](./3.%20Agents/README.md)






