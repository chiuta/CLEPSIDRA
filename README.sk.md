# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.2.3 · **Posledná aktualizácia:** 22. 11. 2026

**Stav:** stabilná · **Offline:** úplne

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Opačné hodiny: nezobrazujú uplynulý čas, ale čas, ktorý zostáva do konca dňa a do konca týždňa, plus budík a rozvrhy pre pracovné dni a víkendy.

**Naživo:** https://chiuta.github.io/CLEPSIDRA/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

Jediný súbor HTML bez externých závislostí s rozhraním v 8 jazykoch. Zobrazuje, koľko zostáva do polnoci, koľko zostáva do konca pracovného týždňa (alebo víkendu), aká činnosť podľa vášho rozvrhu prebieha „teraz“ a koľko hodín zostáva dnes v jednotlivých kategóriách. Vznikla „z myšlienky v knihe Nemurirea o biologických hodinách“.

## Clepsidra, Clopoțel alebo Orar? Aký je rozdiel

Tri sesterské aplikácie s rôznym určením. Navzájom si nevymieňajú údaje.

- **CLEPSIDRA**: zobrazuje, koľko času zostáva (do konca dňa, pracovného týždňa alebo víkendu), s osobným denným rozvrhom, udalosťami, budíkom a reťazcami časovačov. Je určená jednej osobe a jej vlastnému dňu.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: javiskový časovač so zvončekom pre konferencie: obmedzuje čas každého rečníka podľa programu a má obrazovku pre pódium.
- **[Orar](https://chiuta.github.io/Orar/)**: kalendár a týždenný rozvrh (mesiac / týždeň / deň / program) s udalosťami, opakovaniami v štýle RFC 5545, ISO týždňami a štátnymi sviatkami; na dlhodobejšie plánovanie.

## Funkcie

Overené v kóde a automatizovanými testami (headless Chromium, simulované hodiny, časové pásmo Europe/Bucharest):
- Odpočet do najbližšej polnoci vypočítaný podľa miestneho kalendára: v dňoch so zmenou času trvajú dni 23 alebo 25 hodín a odpočet to zohľadňuje.
- Odpočet do konca pracovného týždňa (sobota 00:00) alebo víkendu (pondelok 00:00). Víkend je pevne určený ako sobota–nedeľa; štátne sviatky v Rumunsku sa považujú za dni voľna (políčko „štátne sviatky“, predvolene zapnuté, možno vypnúť) a zobrazí sa najbližší sviatok a jeho názov.
- Samostatné rozvrhy pre pracovné dni a víkendy so šiestimi kategóriami (spánok, cestovanie, práca, jedlo, voľný čas, iné), pruh dňa, „teraz“ a zostávajúci čas podľa kategórie; editor intervalov (aj cez polnoc). Editor upozorňuje na prekrývajúce sa intervaly; interval so začiatkom = koniec sa ignoruje.
- Udalosti: až 6 odpočtov do dátumu a času podľa vášho výberu (názov do 40 znakov), zoradených chronologicky, so zostávajúcim časom v 24-hodinových dňoch (`z`) a `HH:MM:SS`; uplynulé udalosti zostávajú zobrazené s textom „pred …“, kým ich nevymažete. Validácia so správami (chýba názov, chýba dátum, limit 6).
- Budík vo zvolenom čase s možnosťou „opakovať denne“, zvukom opakovaným až do „stop“, vizuálnym bliknutím a oznámením prehliadača (ak ho povolíte).

## Novinky (1.1.0)

- **Export do kalendára (.ics)** pre: denný rozvrh (pracovné dni / víkend, týždenné opakovanie, hodiny ako „plávajúce hodiny“, s výnimkami pre štátne sviatky v Rumunsku na 12 mesiacov), vaše udalosti (s pripomienkou 15 minút vopred) a budík (denné opakovanie, ak je zaškrtnuté „opakovať denne“). Súbory boli skontrolované knižnicou Pythonu `icalendar` a nezávislým výpočtom pravoslávnej Veľkej noci.
- **Tlač / PDF rozvrhu**: tlačidlo tlače pripraví hárok s dvoma rozvrhmi (pracovné dni a víkend) a zoznamom udalostí; zvyšok stránky sa netlačí.
- Záloha `.fff.json` (spoločný režim „fff-kit“, lokálny, bez siete): otvára sa z dialógu, ktorý sa zobrazí po kliknutí na verziu v päte (export, export šifrovaný heslom, import s potvrdením, odstránenie údajov aplikácie). Záloha zahŕňa kľúče `clepsidra.*`.
- Rozhranie má 8 jazykov (RO, EN, FR, IT, ES, PT, DE, HU); preklady okrem rumunčiny sú automatické a nie sú overené rodenými hovorcami.

## Novinky v 2.0.0

- **Zložené rutiny**: reťazce časovačov (napr. 25 min sústredenia + 5 min prestávky) s odlišnými zvukmi pre sústredenie, prestávku a koniec. Začnite so šablónou (Pomodoro, 50 + 10 alebo „z dnešného rozvrhu“) alebo si vytvorte vlastnú (až 24 krokov, 10 opakovaní) a uložte ju (až 8). Pozastaviť, preskočiť, zastaviť; bežiaca rutina pokračuje po opätovnom načítaní stránky; história posledných 30 spustení zostáva len v tomto prehliadači a možno ju exportovať ako `.csv`.

## Používateľská príručka

1. Otvorte stránku; hodiny sa spustia samy.
2. Pre rozvrh: stlačte „upraviť rozvrh“, vyberte kartu „pracovné dni“ alebo „víkend“, zmeňte hodiny a kategórie alebo pridajte/odstráňte intervaly. Zmeny sa automaticky ukladajú v prehliadači.
3. Pre budík: vyberte čas, zaškrtnite alebo odškrtnite „opakovať denne“ a stlačte „aktivovať“ (pri tomto kliknutí môže prehliadač požiadať o povolenie oznámení a zapne sa zvuk).
4. Keď budík zazvoní, stlačte „stop“.

## Súkromie a sieť

- Neodosielajú sa žiadne sieťové požiadavky; súbor nenačítava žiadne externé zdroje (má aj reštriktívnu politiku CSP) a neobsahuje telemetriu.
- Lokálne úložisko (`localStorage`): `clepsidra.schedule` (rozvrhy), `clepsidra.alarm` (čas budíka, opakovanie, aktívny) a `clepsidra.holidays` (políčko štátnych sviatkov) a `clepsidra.events` (udalosti). Údaje v úložisku sa pri načítaní overujú; ak je úložisko zablokované, aplikácia funguje, ale nastavenia si nezachová. Kľúče `clepsidra.schedule` a `clepsidra.events` sú zámerne zdieľané: aplikácia Orar ich číta (len na čítanie), aby importovala rozvrhy a odpočty; CLEPSIDRA nikdy nezapisuje do kľúčov aplikácie Orar (`fff.orar.*`).
- Exporty `.ics` a záloha `.fff.json` sa vytvárajú v prehliadači a sťahujú sa až po stlačení tlačidiel; neobsahujú žiadne iné údaje než uvedené vyššie.
- Oprávnenia: oznámenia (vyžiadajú sa až po kliknutí na „aktivovať“) a zvuk.

## Obmedzenia a upozornenia

- **Budík funguje, len kým je stránka otvorená a aktívna.** Keď je karta na pozadí, prehliadače spomaľujú časovače; na telefóne so zamknutou obrazovkou alebo so zatvorenou stránkou môže budík zazvoniť neskoro alebo vôbec (aplikácia to uvádza aj v rozhraní; ak budík zachytí neskoro, zobrazí „pred N min“). Nepoužívajte ju ako jediný budík pri dôležitých veciach.
- Ak bola stránka v čase budíka zatvorená, budík pri opätovnom otvorení nezazvoní; naplánuje sa na ďalší výskyt daného času.
- V iOS/Safari je zvuk povolený až po používateľskej akcii: preto sa zvuk zapína, keď stlačíte „aktivovať“. Na skutočných zariadeniach iOS som to nemohol otestovať.
- Zoznam sviatkov zodpovedá legislatíve k dátumu kontroly a pri zmene zákona môže zastarať; dni voľna iných vierovyznaní a dni udelené jednorazovými rozhodnutiami (mostové dni) nie sú zahrnuté.
- Predvolený rozvrh je príklad; upravte ho podľa potreby. V dňoch so zmenou času je pruh dňa prispôsobený skutočnému trvaniu (23/25 h), ale popisky 00–24 zostávajú pevné.

## Spustenie lokálne / offline

Stiahnite si `index.html` a otvorte ho v prehliadači; funguje úplne bez internetu.

## História / Zoznam zmien

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu

### 14. októbra 2026 (v1.1.0)
- Export `.ics` (rozvrh, udalosti, budík), hárok na tlač / PDF s rozvrhom.
- Záloha `.fff.json` cez spoločné moduly (core, label, bundle); nové testy: `tests/fff-r8.test.mjs` a `tests/ics_check.py` (nezávislá kontrola; vyžaduje balík Pythonu `icalendar`).

### 12. októbra 2026 (v1.0.0)
- 1.2.1 — 2026-10-22: plávajúce tlačidlo Buy Me a Coffee už neprekrýva ovládacie prvky na úzkych obrazovkách (je súčasťou toku stránky); plochy zaškrtávacích políčok 24 px; PRODID exportovaných súborov `.ics` zodpovedá verzii aplikácie; kľúče zdieľané s Orar sú zdokumentované (zámerne, na strane Orar len na čítanie). Vylepšenie pre mobily a prístupnosť: text aspoň 12 px a dotykové plochy aspoň 24 px.
- 1.0.0 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii

### 11. októbra 2026 (druhý záznam)
- Nová funkcia: „udalosti“ — odpočty do dátumov zvolených používateľom, uložené lokálne (testované: validácia, pridanie, zoradenie, uplynulé, odstránenie, zachovanie po opätovnom načítaní, limit 6).

### 11. októbra 2026
- Kontrola z 11. októbra 2026: axe 0 porušení, žiadne chyby v konzole, žiadne horizontálne pretekanie pri 360 px; odpočty sa počítajú dynamicky z miestnych hodín (vrátane zmeny času 25. októbra 2026), takže neobsahujú zastarané pevné dátumy.
- Nové: štátne sviatky v Rumunsku (zoznam overený 11. októbra 2026 v Zákonníku práce, čl. 139, a v zozname na rok 2026; pravoslávna Veľká noc vypočítaná algoritmom Meeus, +13 dní) sa v odpočte týždňa počítajú ako dni voľna; políčko na vypnutie, riadok „najbližší sviatok“. Snímka obrazovky aktualizovaná.

## Licencia

Licencia MIT — pozri súbor `LICENSE`.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Zhrnutie

CLEPSIDRA je jednosúborové „opačné hodiny“ s rozhraním v 8 jazykoch: čas zostávajúci do konca dňa a pracovného týždňa/víkendu, denný rozvrh so samostatnými šablónami pre pracovné dni a víkend a budík. Dni so zmenou času (23/25 h) sa riešia cez kalendárnu polnoc. Žiadne sieťové požiadavky, žiadna telemetria; nastavenia sa uchovávajú v localStorage a pri načítaní sa overujú. Budík funguje, len kým je stránka otvorená a aktívna (rozhranie je v tom úprimné). Licencia zatiaľ nie je deklarovaná.
