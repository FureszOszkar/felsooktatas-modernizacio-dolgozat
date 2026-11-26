# Opponensi elemzés 2021-es mércével

Ez az írás úgy olvassa a dolgozatot, ahogy egy jóindulatú, de szigorú opponens tette volna 2021 őszén: azzal a tudással, technológiával és szabályozással, ami akkor elérhető volt. Arról, hogy mi történt azóta, a [2026-os visszatekintés](RETROSPEKTIV.md) szól.

---

## 0. A mérce

**Mit lehetett tudni 2021 őszén?**

- A GPT-3 2020 óta létezett, de csak zárt API-n, szűk szakmai körben. A GitHub Copilot 2021 nyarán jelent meg előzetes változatban. A ChatGPT csak egy évvel később, 2022 novemberében jött.
- A Covid kényszer-távoktatása másfél éve tartott. A Teams, a Zoom és a Moodle a felsőoktatás alapeszközei lettek, a tanulási analitika pedig a nagy platformokban (pl. a Teams oktatási elemzései) jelent meg.
- 2020–21-ben zajlottak a távfelügyeleti (proctoring) szoftverek körüli viták: hallgatói petíciók, perek, adatvédelmi panaszok több országban.
- A GDPR 2018 óta volt hatályban. **2021 áprilisában megjelent az EU AI Act javaslata**, amely az oktatásban értékelésre használt MI-t már ekkor magas kockázatúnak sorolta.

**A dolgozat MI-eszközök nélkül készült.** Az elemzés végig ezt is figyelembe veszi:

- **A munka mennyisége kézzel készült.** Ide tartozik a kb. 70 követelmény és azok modulokra rendelése, a 12 ábra és képernyőterv, a 137 kérdőív feldolgozása, több mint száz képletsor és egy kézzel kódolt Python prototípus. Ma ennek a fele néhány óra lenne MI-vel, 2021-ben hetek.
- **Az MI-re vonatkozó jóslatok nem napi használatból születtek.** A szerző nem dolgozott ilyen eszközökkel, elvi következtetéssel jutott el oda, hogy az MI a beadandókat, a kommunikációt és a hallgatói munkát fogja elemezni. Ez az „előremutató” részek súlyát növeli.
- **A képlethibák egy része kézi szerkesztési hiba.** A 4. fejezetben említett elcsúszott és másolt sorok ilyenek, a gondolatmenettel nincs bajuk. Az elemzés ezeket külön jelöli.
- **2021-ben az irodalomkutatás is kézi keresőmunka volt.** Nem volt NotebookLM, sem MI-alapú kutatási asszisztens. Ez árnyalja a szakirodalomra vonatkozó kritikát.

---

## 1. A kor kontextusa

| Terület | 2021-es helyzet | A dolgozat álláspontja |
|---|---|---|
| MI az oktatásban | Kutatási téma, néhány automatikus értékelő és plágiumkereső eszköz | Az MI elemzi a beadandókat, a kommunikációt és a döntéseket, és tehermentesíti az oktatót |
| Online számonkérés | Proctoringgal próbálták menteni a hagyományos vizsgát | Távolról nem ellenőrizhető, ezért új számonkérési rendszer kell |
| Forráshasználat | A „puska” tiltott | Az online forrásból adott helyes válasz egyenértékű a fejből adottal |
| Üzleti szimulációk | Capsim, Cesim, Markstrat; itthon EcoSim, Maximulation; egy tantárgy, döntési körök | Több tantárgyat kiszolgáló, közös piacokon versenyző, csapatban működtetett virtuális vállalat |
| Toborzás | A diploma még erős szűrő, de a nagy techcégek elkezdték lazítani | A képesítés értéke csökken, a gyakorlati tudás számít |
| Szabályozás | GDPR hatályban, AI Act javaslat (2021. április) | Az információbiztonsági BM-rendeletet említi, a GDPR-t és az AI Act-et nem |

---

## 2. Ami 2021-ben valóban előremutató volt

1. **MI a tartalmi elemzésre és az oktatói adminisztrációra** (3.1 fejezet, SZ2-2, SZ2-4, SZ2-5). 2021-ben ez jövőkép volt, nem bolti termék. A dolgozat helyesen látta, hogy az oktató legnagyobb időnyelője az értékelés és az adminisztráció, és ide érkezik majd az MI.
2. **A számonkérés válsága, egy évvel a ChatGPT előtt** (3.1, 3.2). A dolgozat két állítást tesz: távolról „bármi megtörténhet”, és a forrásból vett helyes választ el kell fogadni. Ezek 2021-ben provokatívnak hatottak, ma a felsőoktatás központi vitái.
3. **Tantárgyközi közös virtuális vállalat** (3.3, T1–T1-5). A kor szimulációs szoftverei egy tantárgyat szolgáltak ki. Az ötlet, hogy a statisztika, a számvitel, a jog és az informatika is ugyanazzal a céggel dolgozzon, pedagógiailag erős és ritkán megvalósított.
4. **Eseményvezérelt forgatókönyvek** (O2–O2-4). A tanár által időzített esemény (levél érkezik, egy mutató hirtelen megváltozik) a mai forgatókönyv-alapú szimulációk és tréningplatformok logikája. A dolgozat ezt rendszerszinten, követelményként írta le.
5. **Közös munkaerő- és alapanyagpiac** (A2). A csapatok egymás erőforrásaiért is versenyeznek, nem csak a vevőkért. A dolgozat helyesen azonosította, hogy a magyar piacon kapható szoftverekből ez hiányzott.
6. **Skill-alapú toborzás** (Bevezetés). A Google-, Tesla- és nyelvvizsga-példák jól mutatták a később felerősödő trendet.
7. **Szakmailag érett gazdaságinformatikusi munka** (4.3.4–4.3.6). A dolgozat végigmegy a láncon: üzleti igény, követelmény, szoftverelem, majd ütemezés. A követelmények rendszerelemekre bontása és a három ütem (először a szimuláció, aztán a kommunikáció, végül az oktatási rendszer) lényegében MVP-gondolkodás. BSc-szinten ez kiemelkedő.
8. **A prototípus önkritikus kiértékelése** (4.3.8). A dolgozat nem szépíti az eredményt: leírja, hogy a modell a végtelenbe tart, megmondja, miért, és új követelményeket fogalmaz meg (P1–P6). Ez kutatói erény.

---

## 3. A szerző indoklása két kritikus pontra

Két pontot egy opponens biztosan kifogásolt volna. A szerző mindkettőre tudatos indoklást ad (a dolgozat közzététele után, 2026-ban fogalmazta meg), ezért ezeket az elemzés a kritika előtt bemutatja.

**Adatvédelem.** A szerző szándékosan nem mélyedt el benne. Azt jósolta, hogy a profit és a nagyvállalati érdek felül fogja írni az adatvédelmet, és az MI ezt felgyorsítja.

Jóslatként ez részben igazolódott. A munkahelyi megfigyelő szoftverek a távmunkával elterjedtek, a nagy MI-cégek felhasználói adatokon tanítják a modelljeiket, és az EU-ban a magas kockázatú AI Act-kötelezettségek halasztását is javasolták. Részben viszont nem jött be: az AI Act elfogadásra került, és az oktatási intézményekben tiltja az érzelemfelismerést.

*Opponensi megjegyzés:* a jóslat lehet helyes, egy rendszerterv követelményeiben az aktuális jogi kockázatnak mégis szerepelnie kell. Ha a terv egy szabályozási változásra épít, azt ki kell mondani. A dolgozatban ez az érv csak egy mondatban jelenik meg (a profilozással szembeni ellenérzésekre „majd az idő választ ad”). Pedig kifejtve erős, vitára érdemes tézis lett volna: *„a rendszert úgy tervezem, hogy a profilozás technikailag kész legyen, mert a szabályozás a piac felé fog mozdulni”.*

**Tudományos megalapozás.** A dolgozat teljesen saját elképzelésre épült, és 2021-ben a Google-keresés körülbelül ennyi forrást adott mögé. Ez valós enyhítő körülmény. A kritika ezért csak a **szomszédos** irodalomra vonatkozik, mert az Google Scholarban akkor is megtalálható volt, és épp az eredetiséget támasztotta volna alá. Erre a lenti 4.2 pont ad példákat.

---

## 4. Ami 2021-es mércével is kritizálható volt

### 4.1 Adatvédelem és etika
A követelmények közé bekerült a teljes körű naplózás és egérkövetés (SZ2-1), a kommunikáció elemzése (SZ2-2), az MI-alapú profilalkotás (SZ2-5), és a szöveg szerint a profilozás már általános iskolában kezdődne. 2021-ben mindez már GDPR-kockázat volt: célhoz kötöttség, adattakarékosság, adatvédelmi hatásvizsgálat. A proctoring-viták épp ekkor mutatták meg, mennyire érzékeny téma.

Az A6 követelmény csak a 41/2015. BM-rendeletet (információbiztonság) említi. A személyes adatok kezelése, a hallgatói hozzájárulás és a profil elérhetősége a hallgató számára sehol nem szerepel.

### 4.2 Kihagyott, de 2021-ben is elérhető irodalom
- **Gyakorlócég (practice firm).** Évtizedes, nemzetközi hálózatban működő modell: a diákok egy virtuális cégben dolgoznak, más virtuális cégekkel kereskednek, és ezt Magyarországon is tanították. Ez a dolgozat ötletének legközelebbi rokona, összevetve vele a dolgozat újdonsága (közös piac, tantárgyközi modulok, automatikus motor) élesebben kirajzolódott volna.
- **Tanulási analitika (learning analytics).** 2011 óta önálló kutatási terület (SoLAR, LAK konferencia), pontosan a hallgatói tevékenység naplózásáról és elemzéséről szól, az etikai kérdéseivel együtt.
- **Szimulációs játékok és gamifikáció pedagógiája.** Többek között a debriefing szerepe, amiről a 4.3 pont szól.
- **Ágensalapú számítógépes közgazdaságtan.** Egymásra ható virtuális piaci szereplők modellezése. A prototípus instabilitása ennek az irodalomnak a klasszikus alapproblémája.
- **Böngészős üzleti szimulációs játékok közös munkaerőpiaccal.** Léteztek, és piaci összevetésként hasznosak lettek volna.

A felhasznált négy forrásból kettő (Ericsson IndustryLab, ConsumerLab) piackutató cégjelentés, nem tudományos publikáció. A jövőkép jelentős része ezekre épül.

### 4.3 A „black-box” követelmény és a tanulási cél ütközik
Az SZ3 követelmény szerint a felhasználók ne lássák az eredményszámítás módját. Ez a Maximulation fejlesztőjének tanácsán alapul, és versenyhelyzetben érthető. A dolgozat fő célja viszont a megértésre épülő oktatás (3.1). A szimulációs pedagógia már 2021-ben is a döntések utólagos megbeszélését (debriefing) tartotta a tanulás kulcsának. Elfogadható kompromisszum lett volna, ha futás közben rejtett marad a számítás, a kör végén viszont megmagyarázható.

### 4.4 A kérdőív módszertana
- Az elemzés csak átlagokból áll, szórás, konfidenciaintervallum és szignifikanciavizsgálat nélkül. A 3,36 és 3,55 közötti különbségek sorrendje így nem értelmezhető.
- A demográfiai kérdések (munkaadó vagy munkavállaló, cégméret, ágazat, terület) nem lettek felhasználva, pedig ezekből kirajzolódott volna, hogy a munkaadók mást tartanak-e fontosnak.
- A kitöltés többször is megengedett volt, és a hipotézisek nem voltak előre megfogalmazva. A „nem egyedi elképzelés” következtetést ezért az adatok csak gyengén támasztják alá.
- A Nottinghami Egyetem hét tényezője felsorolás, a dolgozat mégis rangsorként hivatkozik rá („negyedik”, „ötödik legfontosabb”).

### 4.5 A jövőkép érvelése
Sok a „véleményem szerint”, és kevés az ellenérv vagy az alternatív forgatókönyv. A dematerializált iroda és az emberi kapcsolatok hanyatlásának jóslata egyetlen cégjelentésre épül. A „profit vagy az emberek érzései” keretezés retorikailag erős, érvként viszont kizárja a köztes megoldásokat.

---

## 5. A számítási modell közelebbről

Ez a rész a 4.3.7 fejezetben leírt képletekre épül. A Colab-kód ezektől eltérhetett, a szöveg is utal menet közbeni finomításokra.

| Megfigyelés | Hatás | Jelleg |
|---|---|---|
| A termék ára ∝ piacméret / összes termelés, a bevétel viszont saját termelés × ár, és nincs eladhatósági korlát (el nem adott készlet) | A korlátlan piacon a haszon a végtelenbe nő, ahogy a 4.3.8 le is írja | Modellezési hiány |
| A létszám az **induló kerettel** számol, nem az aktuális kerettel | A leírt képlet szerint a haszon nem forog vissza, a szöveg szerint igen: ellentmondás | Leírás és kód eltérése |
| Termelt termék = egy termékhez szükséges létszám **×** létszám | Kapacitásnál osztás kellene (létszám / fajlagos igény) | Valószínűleg elírás |
| Az egyensúly-képletek egy sorral elcsúsztak (pl. menedzsment egyensúly = *logisztikai* alapegyensúly − menedzsment-hányad) | Rossz terület hat a rossz indexre | Kézi másolási hiba |
| Az egyensúly előjeles különbség, abszolútérték vagy négyzet nélkül | A túl- és alulköltés kioltja egymást | Modellezési hiány |
| A vállalati egyensúly csak a menedzsment és a logisztika összege | Négy terület kimarad a hatékonyságból | Kézi szerkesztési hiba |
| Dolgozói elégedettség = abszolút bérköltség × tanári pont | A 4.3.2-ben leírt vállalati/piaci bérarány helyett a teljes bértömeg hat | Leírás és képlet eltérése |
| A munkaerőpiaci „kihasználtság” képlete valójában a kínálatot számolja | Az elnevezés félrevezető | Fogalmi pontatlanság |

**Összegzés:** a modell szerkezete (három piac, belső indexek, tanár által beállított ideális egyensúlyok, K+F-ből bevezetett új termék) jó vázlat egy szakértői finomításhoz, és a dolgozat pontosan ezt is ígéri. Hiányzik viszont belőle a stabilizáló visszacsatolás: a kereslet korlátja, a telítődés és a kapacitáskorlát. Emiatt bármilyen véletlenszerű bemenetre az egyik végtelen felé tart. A dolgozat ezt maga is felismerte, és a P1–P6 követelményekkel a helyes irányba javított.

---

## 6. Összegző opponensi vélemény

A dolgozat BSc-szinten **erős tervezési és követelményelemzési munka**, amely MI-eszközök nélkül, nagy kézi munkával készült. A gazdaságinformatikusi szerepet jól értelmezi: az üzleti problémát önállóan felismeri, követelményekké, rendszerelemekké és fejlesztési ütemekké alakítja. A jövőképe az MI és a számonkérés kérdésében a kortárs átlagnál láthatóan előrébb járt, több állítása egy-két éven belül a felsőoktatás fő vitatémája lett. Gyenge pontja a tudományos megalapozás (különösen a szomszédos irodalom hiánya), az adatvédelem kifejtetlensége és a számítási modell matematikája. Ez utóbbinak a hibáit a dolgozat részben maga is azonosította.

**Három kérdés, amit a védésen feltennék:**

1. A profilozás a hallgatónak vagy a munkaadónak készül? Ki fér hozzá, és a hallgató megtilthatja-e a megosztását?
2. Hogyan egyeztethető össze a black-box működés (SZ3) azzal a céllal, hogy a hallgatók megértsék a vállalati összefüggéseket?
3. Miben különbözik a javasolt rendszer a gyakorlócég-modelltől és a meglévő többszereplős üzleti szimulációktól? Mi az az egy elem, amit egyik sem tud?

---

## English summary

Read with 2021 knowledge, and keeping in mind that it was written entirely without AI tools, the thesis is a strong piece of business-analysis work for a BSc. It turns a self-identified problem into roughly 70 requirements, maps them to system components and plans a phased, MVP-like delivery. Several of its claims were ahead of their time: AI-assisted grading and teacher workload relief, the collapse of remote assessment, and treating correct answers from external sources as valid, a year before ChatGPT. A cross-course shared virtual company is a rare and pedagogically strong idea. Its weaknesses were visible even in 2021: a thin and partly non-academic literature base (practice firms, learning analytics and agent-based economics were missing), a privacy stance that relied on an unstated prediction instead of addressing GDPR and the April 2021 AI Act proposal, survey analysis limited to means, and a simulation engine whose formulas lack demand limits and contain several hand-editing errors. The thesis itself diagnosed the engine's instability, which counts in its favour.
