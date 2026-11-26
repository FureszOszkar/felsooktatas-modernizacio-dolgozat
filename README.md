# A felsőoktatás modernizálása – oktatás a digitális térben

**Vállalatszimulációs oktatási szoftver tervezése** · szakdolgozat · Wekerle Sándor Üzleti Főiskola, gazdaságinformatikus BSc (Üzleti adatbányászat specializáció) · 2021

Szerző: Gulyás Attila · Témavezető: Lengyel Zsolt

📄 **[A dolgozat (PDF)](szakdolgozat.pdf)** · 🔍 **[Opponensi elemzés 2021-es mércével](ELEMZES-2021.md)** · 🔁 **[Visszatekintés öt év után (2026)](RETROSPEKTIV.md)**

---

## English summary

This is my 2021 BSc thesis in Business Informatics (in Hungarian). It argues that higher education has to shift from memorisation towards understanding, problem solving and collaboration, and that online education risks becoming impersonal. A non-representative online survey (n = 137) found that respondents saw internal communication and cross-department collaboration as the weakest areas of their organisations, and the ones with the most room for improvement.

As an answer, the thesis designs an educational **business simulation platform**: several virtual manufacturing companies competing on shared, self-running labour, raw material and product markets, with students working together in departmental roles, courses sharing the same virtual company, and activity-based assessment. The main output is a set of roughly 70 business requirements (simulation, teaching, assessment, cross-course modules, collaboration), the economic engine's variables and formulas, screen mock-ups and development phases. A small Python prototype was used to test the engine.

Two companion documents (in Hungarian, each with an English summary) look back at it. The [examiner-style review by 2021 standards](ELEMZES-2021.md) assesses what was ahead of its time and what was weak even then, including a closer look at the engine's formulas and a mock defence. The [2026 retrospective](RETROSPEKTIV.md) looks at what held up five years later, what generative AI changed, and which parts (student profiling, behaviour tracking) would not pass today's GDPR and EU AI Act rules.

---

## Miről szól?

1. **A probléma** – az információs társadalomban a lexikális tudás gyorsan avul, a munkaadók egyre inkább a gyakorlati, problémamegoldó és együttműködési képességeket keresik. Az online oktatás legnagyobb veszélye az elszemélytelenedés.
2. **Kutatás** – online kérdőív (137 kitöltő, nem reprezentatív): a válaszadók a vállalaton belüli kommunikációt és a területek együttműködését látták a leggyengébbnek, és ezeken látták a legnagyobb hatékonyságnövelési lehetőséget.
3. **A válasz: egy elképzelt oktatási vállalatszimulációs szoftver**
   - közös, önműködő piacokon (munkaerő, alapanyag, késztermék) versenyző virtuális termelő vállalatok,
   - a hallgatók szakterületi szerepekben, csapatban dolgoznak,
   - a tantárgyak ugyanarra a virtuális vállalatra építenek (statisztika, számvitel, jog, informatika…),
   - a számonkérés a tevékenységek és döntések elemzésén alapul.
4. **Üzleti követelmények** – kb. 70 tétel öt csoportban (A: vállalatszimuláció, O: oktatás, SZ: számonkérés, T: tantárgyak együttműködése, H: hallgatók együttműködése), a motor változói és képletei, képernyőtervek, fejlesztési ütemek.
5. **Prototípus** – egy kis Python modell a számítási mag kipróbálására. A legfőbb tanulsága az volt, hogy valódi (vagy legalább hihetően szimulált) szereplők nélkül a modell a végtelenbe szalad. A képletek részletes elemzése az [opponensi elemzés 5. fejezetében](ELEMZES-2021.md#5-a-számítási-modell-közelebbről) olvasható. A kód nem került fel ide, az eredeti Colab-jegyzetfüzet linkje a dolgozat mellékletében szerepel.

## Megjegyzések

- A dolgozat 2021-ben MI-eszközök nélkül készült. A README, a visszatekintés és az opponensi elemzés 2026-ban Claude segítségével.
- A PDF a beadott dolgozat változatlan szövege, csak a hallgatói azonosítót vettem ki a címlapról.
- Az 1. ábra a TAFE NSW *„Soft vs Hard skills”* tanulmányából származik, forrásmegjelöléssel, idézetként szerepel. Minden jog az eredeti kiadóé.
- A kérdőív anonim volt, a dolgozatban csak összesített átlagok szerepelnek.

## Hivatkozás

> Gulyás Attila (2021): *A felsőoktatás modernizálása – oktatás a digitális térben – vállalat szimulációs szoftver tervezése.* Szakdolgozat, Wekerle Sándor Üzleti Főiskola, Budapest.

## Licenc

[CC BY-NC 4.0](LICENSE): szabadon megosztható és feldolgozható, a szerző megnevezésével, nem kereskedelmi célra.
