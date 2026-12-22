# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.2.3 · **Përditësuar së fundi:** 2026-11-22

**Statusi:** i qëndrueshëm · **Offline:** i plotë

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ora e kundërt: jo koha e kaluar, por koha e mbetur nga dita dhe nga java, plus një alarm dhe orare për ditët e punës dhe për fundjavat.

**Drejtpërdrejt:** https://chiuta.github.io/CLEPSIDRA/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Një skedar i vetëm HTML pa varësi të jashtme, me ndërfaqe në 8 gjuhë. Tregon sa ka mbetur deri në mesnatë, sa ka mbetur nga java e punës (ose nga fundjava), çfarë aktiviteti zhvillohet «tani» sipas orarit tuaj dhe sa orë kanë mbetur sot në secilën kategori. Fillon «nga një mendim në librin Nemurirea, për orën biologjike».

## Clepsidra, Clopoțel apo Orar? Cili është ndryshimi

Tri aplikacione motra me qëllime të ndryshme. Nuk shkëmbejnë të dhëna mes tyre.

- **CLEPSIDRA**: tregon sa kohë ka mbetur (nga dita, nga java e punës ose nga fundjava), me orar personal ditor, ngjarje, alarm dhe rutina me kohëmatës. Është për një person dhe për ditën e tij.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: një kohëmatës skene me zile për konferenca: kufizon kohën e secilit folës në axhendë dhe ka ekran skene.
- **[Orar](https://chiuta.github.io/Orar/)**: një kalendar dhe orar javor (muaj / javë / ditë / axhendë) me ngjarje, përsëritje të stilit RFC 5545, javë ISO dhe festa zyrtare; për planifikim afatgjatë.

## Funksionet

Të verifikuara në kod dhe në teste të automatizuara (Chromium pa ndërfaqe, orë e simuluar, zona kohore Europe/Bucharest):
- Numërim mbrapsht deri në mesnatën tjetër, i llogaritur sipas kalendarit lokal: në ditët me ndryshim ore ditët zgjasin 23 ose 25 orë dhe numërimi e pasqyron këtë.
- Numërim mbrapsht deri në fund të javës së punës (e shtunë 00:00) ose të fundjavës (e hënë 00:00). Fundjava është e caktuar si e shtunë–e diel; festat zyrtare në Rumani trajtohen si ditë pushimi (kutia «festat zyrtare», e aktivizuar si parazgjedhje, mund të çaktivizohet), me shfaqjen e festës tjetër dhe emrit të saj.
- Orare të veçanta për ditët e punës dhe për fundjavat, me gjashtë kategori (gjumë, udhëtim, punë, vakte, kohë e lirë, të tjera), një shirit dite, «tani» dhe kohën e mbetur për secilën kategori; një redaktues intervalesh (përfshirë ato përmes mesnatës). Redaktuesi paralajmëron për intervale që mbivendosen; një interval me fillim = fund shpërfillet.
- Ngjarje: deri në 6 numërime mbrapsht deri në një datë dhe orë të zgjedhur nga ju (emri deri në 40 karaktere), të renditura kronologjikisht, me kohën e mbetur në ditë 24-orëshe (`z`) dhe `HH:MM:SS`; ngjarjet e kaluara mbeten të shfaqura me «kaluar … më parë» derisa t'i fshini. Validim me mesazhe (emër që mungon, datë që mungon, kufiri 6).
- Alarm në një orë të zgjedhur, me opsionin «përsërit çdo ditë», një tingull që përsëritet deri te «ndalo», një vezullim vizual dhe një njoftim të shfletuesit (nëse e lejoni).

## Të rejat (1.1.0)

- **Eksport në kalendar (.ics)** për: orarin e ditës (ditë pune / fundjavë, përsëritje javore, orët si «orë lundruese», me përjashtime për festat zyrtare të Rumanisë për 12 muaj), ngjarjet tuaja (me kujtesë 15 minuta para) dhe alarmin (përsëritje ditore nëse është shënuar «përsërit çdo ditë»). Skedarët u kontrolluan me bibliotekën Python `icalendar` dhe me një llogaritje të pavarur të Pashkëve Ortodokse.
- **Printim / PDF i orarit**: butoni i printimit përgatit një fletë me dy orarët (ditë pune dhe fundjavë) dhe listën e ngjarjeve; pjesa tjetër e faqes nuk printohet.
- Kopje rezervë `.fff.json` (mënyra e përbashkët «fff-kit», lokale, pa rrjet): hapet nga dialogu që shfaqet kur klikoni versionin në fund të faqes (eksport, eksport i enkriptuar me fjalëkalim, import me konfirmim, fshirje e të dhënave të aplikacionit). Kopja rezervë përfshin çelësat `clepsidra.*`.
- Ndërfaqja ka 8 gjuhë (RO, EN, FR, IT, ES, PT, DE, HU); përkthimet e ndryshme nga rumanishtja janë automatike dhe nuk janë verifikuar nga folës amtarë.

## E re në 2.0.0

- **Rutina të përbëra**: zinxhirë kohëmatësish (p.sh. 25 min përqendrim + 5 min pushim) me tinguj të dallueshëm për përqendrimin, pushimin dhe përfundimin. Filloni nga një shabllon (Pomodoro, 50 + 10 ose «nga orari i sotëm») ose ndërtoni të vetin (deri në 24 hapa, 10 përsëritje) dhe ruajeni (deri në 8). Pauzë, kapërce, ndalo; një rutinë në ecuri rifillon pas ringarkimit të faqes; historiku i 30 ekzekutimeve të fundit mbetet vetëm në këtë shfletues dhe mund të eksportohet si `.csv`.

## Udhëzues përdoruesi

1. Hapni faqen; ora niset vetë.
2. Për orarin: shtypni «redakto orarin», zgjidhni skedën «ditë pune» ose «fundjavë», ndryshoni orët dhe kategoritë ose shtoni/fshini intervale. Ndryshimet ruhen automatikisht në shfletues.
3. Për alarmin: zgjidhni orën, shënoni ose hiqni shenjën te «përsërit çdo ditë» dhe shtypni «aktivizo» (me këtë klikim shfletuesi mund të kërkojë leje për njoftime dhe aktivizon tingullin).
4. Kur alarmi bie, shtypni «ndalo».

## Privatësia dhe rrjeti

- Nuk bëhet asnjë kërkesë rrjeti; skedari nuk ngarkon burime të jashtme (ka edhe një politikë kufizuese CSP) dhe nuk ka telemetri.
- Ruajtja lokale (`localStorage`): `clepsidra.schedule` (orarët) dhe `clepsidra.alarm` (ora e alarmit, përsëritja, aktiv) dhe `clepsidra.holidays` (kutia e festave zyrtare) dhe `clepsidra.events` (ngjarjet). Të dhënat në ruajtje validohen gjatë ngarkimit; nëse ruajtja është e bllokuar, aplikacioni funksionon por nuk i mban cilësimet. Çelësat `clepsidra.schedule` dhe `clepsidra.events` ndahen me qëllim: aplikacioni Orar i lexon (vetëm lexim) për të importuar orarët dhe numërimet mbrapsht; CLEPSIDRA nuk shkruan kurrë në çelësat e Orar (`fff.orar.*`).
- Eksportet `.ics` dhe kopja rezervë `.fff.json` gjenerohen në shfletues dhe shkarkohen vetëm kur shtypni butonat; nuk përmbajnë të dhëna përtej atyre më sipër.
- Lejet: njoftimet (kërkohen vetëm kur klikoni «aktivizo») dhe tingulli.

## Kufizime dhe paralajmërime

- **Alarmi funksionon vetëm për sa kohë faqja mbetet e hapur dhe aktive.** Kur skeda është në sfond, shfletuesit ngadalësojnë kohëmatësit; në një telefon me ekran të kyçur ose me faqen e mbyllur alarmi mund të bjerë me vonesë ose aspak (aplikacioni e thotë këtë edhe në ndërfaqe; nëse e kap alarmin me vonesë, shfaq «N min më parë»). Mos e përdorni si alarmin tuaj të vetëm për gjëra të rëndësishme.
- Nëse faqja ishte e mbyllur në momentin e alarmit, alarmi nuk bie kur hapet sërish; riplanifikohet për shfaqjen tjetër të orës.
- Në iOS/Safari tingulli lejohet vetëm pas një gjesti të përdoruesit: prandaj tingulli aktivizohet kur shtypni «aktivizo». Nuk munda ta provoj në pajisje reale iOS.
- Lista e festave ndjek legjislacionin në datën e kontrollit dhe mund të vjetrohet nëse ligji ndryshon; ditët e pushimit të besimeve të tjera ose ato të dhëna me vendime të njëhershme (ditë urë) nuk përfshihen.
- Orari i parazgjedhur është një shembull; ndryshojeni sipas nevojës. Ditët me ndryshim ore e kanë shiritin e ditës të shkallëzuar sipas kohëzgjatjes reale (23/25 orë), por etiketat 00–24 mbeten fikse.

## Ekzekutim lokal / offline

Shkarkoni `index.html` dhe hapeni në një shfletues; funksionon plotësisht pa internet.

## Historiku / Regjistri i ndryshimeve

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking

### 14 tetor 2026 (v1.1.0)
- Eksport `.ics` (orar, ngjarje, alarm), fletë printimi / PDF e orarit.
- Kopje rezervë `.fff.json` përmes moduleve të përbashkëta (core, label, bundle); teste të reja: `tests/fff-r8.test.mjs` dhe `tests/ics_check.py` (kontroll i pavarur; kërkon paketën Python `icalendar`).

### 12 tetor 2026 (v1.0.0)
- 1.2.1 — 2026-10-22: butoni lundrues Buy Me a Coffee nuk i mbulon më kontrollet në ekrane të ngushta (qëndron në rrjedhën e faqes); objektiva kutizash 24 px; PRODID i skedarëve `.ics` të eksportuar ndjek versionin e aplikacionit; çelësat e ndarë me Orar janë dokumentuar (me qëllim, vetëm lexim nga ana e Orar). përsosje për celular dhe aksesueshmëri: tekst të paktën 12 px dhe objektiva prekjeje të paktën 24 px.
- 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion

### 11 tetor 2026 (hyrja e dytë)
- Funksion i ri: «ngjarje» — numërime mbrapsht deri në data të zgjedhura nga përdoruesi, të ruajtura lokalisht (testuar: validimi, shtimi, renditja, të kaluarat, fshirja, qëndrueshmëria pas ringarkimit, kufiri 6).

### 11 tetor 2026
- Kontroll më 11 tetor 2026: axe 0 shkelje, pa gabime në konsolë, pa tejkalim horizontal në 360 px; numërimet mbrapsht llogariten dinamikisht nga ora lokale (përfshirë ndryshimin e orës më 25 tetor 2026), ndaj nuk përmbajnë data fikse të vjetruara.
- E re: festat zyrtare të Rumanisë (lista e kontrolluar më 11 tetor 2026 në Kodin e Punës nenin 139 dhe në një listë të 2026; Pashkët Ortodokse të llogaritura me algoritmin Meeus, +13 ditë) llogariten si ditë pushimi në numërimin mbrapsht të javës; kutia për ndalim, rreshti «festa tjetër». Pamja e ekranit u përditësua.

## Licenca

Licenca MIT — shihni skedarin `LICENSE`.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Përmbledhje

CLEPSIDRA është një «orë e kundërt» me një skedar të vetëm dhe ndërfaqe në 8 gjuhë: koha e mbetur nga dita dhe nga java e punës/fundjava, një orar ditor me shabllone të veçanta për ditët e punës dhe fundjavat, dhe një alarm. Ditët e DST (23/25 orë) trajtohen përmes mesnatës së kalendarit. Pa kërkesa rrjeti, pa telemetri; cilësimet mbahen në localStorage dhe validohen gjatë ngarkimit. Alarmi funksionon vetëm kur faqja është e hapur dhe aktive (aplikacioni është i sinqertë për këtë në ndërfaqe). Licenca ende nuk është deklaruar.
