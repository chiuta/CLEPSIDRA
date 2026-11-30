# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.2.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete:** kompleta

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Inversa horloĝo: ne la pasinta tempo, sed la restanta tempo en la tago kaj en la semajno, plus vekhorloĝo kaj horaroj por labortagoj kaj semajnfinoj.

**Rekte:** https://chiuta.github.io/CLEPSIDRA/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Unu HTML-dosiero sen eksteraj dependecoj, kun interfaco en 8 lingvoj. Ĝi montras kiom restas ĝis noktomezo, kiom restas el la laborsemajno (aŭ el la semajnfino), kiu agado okazas „nun“ laŭ via horaro, kaj kiom da horoj restas hodiaŭ en ĉiu kategorio. Ĝi komenciĝas „el penso en la libro Nemurirea, pri la biologia horloĝo“.

## Clepsidra, Clopoțel aŭ Orar? Kio estas la diferenco

Tri fratinaj aplikaĵoj kun malsamaj celoj. Ili ne interŝanĝas datumojn inter si.

- **CLEPSIDRA**: montras kiom da tempo restas (el la tago, el la laborsemajno aŭ el la semajnfino), kun persona taga horaro, eventoj, vekhorloĝo kaj rutinoj kun tempomezuriloj. Ĝi estas por unu persono kaj ĝia propra tago.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: scena tempomezurilo kun sonorilo por konferencoj: ĝi limigas la tempon de ĉiu parolanto en la tagordo kaj havas scenan ekranon.
- **[Orar](https://chiuta.github.io/Orar/)**: kalendaro kaj semajna horaro (monato / semajno / tago / tagordo) kun eventoj, ripetoj laŭ la stilo de RFC 5545, ISO-semajnoj kaj ŝtataj festotagoj; por pli longdaŭra planado.

## Funkcioj

Kontrolitaj en la kodo kaj en aŭtomataj testoj (headless Chromium, simulita horloĝo, horzono Europe/Bucharest):
- Atendokalkulo ĝis la venonta noktomezo, kalkulita laŭ la loka kalendaro: en tagoj kun horŝanĝo la tagoj daŭras 23 aŭ 25 horojn kaj la atendokalkulo tion reflektas.
- Atendokalkulo ĝis la fino de la laborsemajno (sabato 00:00) aŭ de la semajnfino (lundo 00:00). La semajnfino estas fiksita kiel sabato–dimanĉo; ŝtataj festotagoj en Rumanio estas traktataj kiel liberaj tagoj (markobutono „ŝtataj festotagoj“, implicite ŝaltita, malŝalteblas), kun montrado de la venonta festotago kaj ĝia nomo.
- Apartaj horaroj por labortagoj kaj semajnfinoj, kun ses kategorioj (dormo, vojaĝo, laboro, manĝoj, libera tempo, alia), taga stango, „nun“ kaj la restanta tempo por kategorio; intervala redaktilo (ankaŭ trans noktomezo). La redaktilo avertas pri interkovriĝantaj intervaloj; intervalo kun komenco = fino estas ignorata.
- Eventoj: ĝis 6 atendokalkuloj ĝis dato kaj horo laŭ via elekto (nomo ĝis 40 signoj), ordigitaj kronologie, kun la restanta tempo en 24-horaj tagoj (`z`) kaj `HH:MM:SS`; pasintaj eventoj restas montrataj kun „pasis antaŭ …“ ĝis vi forigos ilin. Validigo kun mesaĝoj (mankas nomo, mankas dato, limo de 6).
- Vekhorloĝo je elektita horo, kun opcio „ripeti ĉiutage“, sono ripetata ĝis „halti“, vida ekbrilo kaj foliumila sciigo (se vi permesas).

## Novaĵoj (1.1.0)

- **Kalendara eksporto (.ics)** por: la taga horaro (labortagoj / semajnfino, semajna ripeto, horoj kiel „flosantaj horoj“, kun esceptoj por la ŝtataj festotagoj de Rumanio dum 12 monatoj), viaj eventoj (kun memorigilo 15 minutojn antaŭe) kaj la vekhorloĝo (taga ripeto se „ripeti ĉiutage“ estas markita). La dosieroj estis kontrolitaj per la Python-biblioteko `icalendar` kaj per sendependa kalkulo de la ortodoksa Pasko.
- **Presado / PDF de la horaro**: la presa butono preparas folion kun la du horaroj (labortagoj kaj semajnfino) kaj la listo de eventoj; la resto de la paĝo ne estas presata.
- Rezerva kopio `.fff.json` (komuna reĝimo „fff-kit“, loka, sen reto): malfermata el la dialogo, kiu aperas kiam vi alklakas la version en la piedlinio (eksporto, pasvorte ĉifrita eksporto, importo kun konfirmo, forigo de la datumoj de la aplikaĵo). La rezerva kopio kovras la ŝlosilojn `clepsidra.*`.
- La interfaco havas 8 lingvojn (RO, EN, FR, IT, ES, PT, DE, HU); la tradukoj krom la rumana estas aŭtomataj kaj ne kontrolitaj de denaskaj parolantoj.

## Nova en 2.0.0

- **Komponitaj rutinoj**: ĉenoj de tempomezuriloj (ekz. 25 min fokuso + 5 min paŭzo) kun apartaj sonoj por fokuso, paŭzo kaj fino. Komencu per ŝablono (Pomodoro, 50 + 10 aŭ „el la hodiaŭa horaro“) aŭ kreu propran (ĝis 24 paŝoj, 10 ripetoj) kaj konservu ĝin (ĝis 8). Paŭzo, transsalti, halti; rulata rutino daŭrigas post reŝargo de la paĝo; la historio de la lastaj 30 ruliĝoj restas nur en ĉi tiu foliumilo kaj eksporteblas kiel `.csv`.

## Uzgvidilo

1. Malfermu la paĝon; la horloĝo ekfunkcias mem.
2. Por la horaro: premu „redakti horaron“, elektu la langeton „labortagoj“ aŭ „semajnfino“, ŝanĝu la horojn kaj kategoriojn aŭ aldonu/forigu intervalojn. Ŝanĝoj estas konservataj aŭtomate en la foliumilo.
3. Por la vekhorloĝo: elektu la horon, markon aŭ malmarku „ripeti ĉiutage“ kaj premu „aktivigi“ (ĉe ĉi tiu alklako la foliumilo povas peti permeson por sciigoj kaj ebligas la sonon).
4. Kiam la vekhorloĝo sonoras, premu „halti“.

## Privateco kaj reto

- Neniu reta peto estas farata; la dosiero ne ŝargas eksterajn rimedojn (ĝi havas ankaŭ strikte limigan CSP-politikon) kaj ne havas telemetrion.
- Loka konservado (`localStorage`): `clepsidra.schedule` (la horaroj) kaj `clepsidra.alarm` (horo de la vekhorloĝo, ripeto, aktiva) kaj `clepsidra.holidays` (la markobutono pri ŝtataj festotagoj) kaj `clepsidra.events` (la eventoj). La datumoj en la konservejo estas validigataj ĉe ŝargo; se la konservejo estas blokita, la aplikaĵo funkcias sed ne konservas la agordojn. La ŝlosiloj `clepsidra.schedule` kaj `clepsidra.events` estas intence komunaj: la aplikaĵo Orar legas ilin (nurlege) por importi la horarojn kaj atendokalkulojn; CLEPSIDRA neniam skribas en la ŝlosilojn de Orar (`fff.orar.*`).
- La `.ics`-eksportoj kaj la rezerva kopio `.fff.json` estas generataj en la foliumilo kaj elŝutataj nur kiam vi premas la butonojn; ili enhavas neniujn datumojn krom la supraj.
- Permesoj: sciigoj (petataj nur kiam vi alklakas „aktivigi“) kaj sono.

## Limoj kaj avertoj

- **La vekhorloĝo funkcias nur dum la paĝo restas malfermita kaj aktiva.** Kiam la langeto estas en la fono, foliumiloj malrapidigas tempomezurilojn; en telefono kun ŝlosita ekrano aŭ kun fermita paĝo la vekhorloĝo povas soni malfrue aŭ tute ne (la aplikaĵo diras tion ankaŭ en la interfaco; se ĝi kaptas la vekhorloĝon malfrue, ĝi montras „antaŭ N min“). Ne uzu ĝin kiel vian solan vekhorloĝon por gravaj aferoj.
- Se la paĝo estis fermita en la momento de la vekhorloĝo, la vekhorloĝo ne sonoras post remalfermo; ĝi estas replanata por la venonta okazo de la horo.
- En iOS/Safari sono estas permesata nur post uzanta gesto: tial la sono estas ebligata kiam vi premas „aktivigi“. Mi ne povis testi en realaj iOS-aparatoj.
- La listo de festotagoj sekvas la leĝaron je la dato de kontrolo kaj povas malaktualiĝi se la leĝo ŝanĝiĝas; liberaj tagoj de aliaj konfesioj aŭ donitaj per unufojaj decidoj (pontotagoj) ne estas inkluzivitaj.
- La implicita horaro estas ekzemplo; ŝanĝu ĝin laŭbezone. Tagoj kun horŝanĝo havas la tagan stangon skalitan al la reala daŭro (23/25 h), sed la etikedoj 00–24 restas fiksaj.

## Loka / senreta ruligo

Elŝutu `index.html` kaj malfermu ĝin en foliumilo; ĝi funkcias tute sen interreto.

## Historio / Ŝanĝprotokolo

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: tuŝceloj kaj minimuma teksta grandeco

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking

### 14 oktobro 2026 (v1.1.0)
- Eksporto `.ics` (horaro, eventoj, vekhorloĝo), presa / PDF-folio de la horaro.
- Rezerva kopio `.fff.json` per la komunaj moduloj (core, label, bundle); novaj testoj: `tests/fff-r8.test.mjs` kaj `tests/ics_check.py` (sendependa kontrolo; postulas la Python-pakaĵon `icalendar`).

### 12 oktobro 2026 (v1.0.0)
- 1.2.1 — 2026-10-22: la flosanta butono Buy Me a Coffee ne plu kovras kontrolojn sur mallarĝaj ekranoj (ĝi troviĝas en la paĝa fluo); celoj de markobutonoj de 24 px; la PRODID de eksportitaj `.ics`-dosieroj sekvas la version de la aplikaĵo; la ŝlosiloj komunaj kun Orar estas dokumentitaj (intence, nurlege flanke de Orar). poluro por movebla uzo kaj alirebleco: teksto almenaŭ 12 px kaj tuŝceloj almenaŭ 24 px.
- 1.0.0 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo

### 11 oktobro 2026 (dua enskribo)
- Nova funkcio: „eventoj“ — atendokalkuloj ĝis datoj elektitaj de la uzanto, konservataj loke (testite: validigo, aldono, ordigo, pasintaj, forigo, persisto post reŝargo, limo de 6).

### 11 oktobro 2026
- Kontrolo la 11an de oktobro 2026: axe 0 malobservoj, neniuj konsolaj eraroj, neniu horizontala superfluo je 360 px; la atendokalkuloj estas kalkulataj dinamike el la loka horloĝo (inkluzive de la horŝanĝo de la 25a de oktobro 2026), do ili enhavas neniujn malaktualajn fiksajn datojn.
- Nova: la ŝtataj festotagoj de Rumanio (listo kontrolita la 11an de oktobro 2026 en la Labor-Kodo art. 139 kaj en listo de 2026; ortodoksa Pasko kalkulita per la algoritmo de Meeus, +13 tagoj) validas kiel liberaj tagoj en la atendokalkulo de la semajno; haltiga markobutono, linio „venonta festotago“. Ekrankopio ĝisdatigita.

## Licenco

MIT-licenco — vidu la dosieron `LICENSE`.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Resumo

CLEPSIDRA estas unudosiera „inversa horloĝo“ kun interfaco en 8 lingvoj: restanta tempo en la tago kaj en la laborsemajno/semajnfino, taga horaro kun apartaj ŝablonoj por labortagoj kaj semajnfinoj, kaj vekhorloĝo. Tagoj de DST (23/25 h) estas traktataj per la kalendara noktomezo. Neniuj retaj petoj, neniu telemetrio; la agordoj estas konservataj en localStorage kaj validigataj ĉe ŝargo. La vekhorloĝo funkcias nur dum la paĝo estas malfermita kaj aktiva (la aplikaĵo estas honesta pri tio en la interfaco). Licenco ankoraŭ ne deklarita.
