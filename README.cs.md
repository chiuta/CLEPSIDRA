# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.2.3 · **Poslední aktualizace:** 22. 11. 2026

**Stav:** stabilní · **Offline:** úplně

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Obrácené hodiny: neukazují uplynulý čas, ale čas, který zbývá do konce dne a do konce týdne, plus budík a rozvrhy pro pracovní dny a víkendy.

**Naživo:** https://chiuta.github.io/CLEPSIDRA/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Jediný soubor HTML bez externích závislostí s rozhraním v 8 jazycích. Zobrazuje, kolik zbývá do půlnoci, kolik zbývá do konce pracovního týdne (nebo víkendu), jaká činnost podle vašeho rozvrhu probíhá „teď“ a kolik hodin dnes zbývá v jednotlivých kategoriích. Vznikla „z myšlenky v knize Nemurirea o biologických hodinách“.

## Clepsidra, Clopoțel, nebo Orar? Jaký je rozdíl

Tři sesterské aplikace s různým určením. Navzájem si nevyměňují data.

- **CLEPSIDRA**: ukazuje, kolik času zbývá (do konce dne, pracovního týdne nebo víkendu), s osobním denním rozvrhem, událostmi, budíkem a řetězci časovačů. Je určena jednomu člověku a jeho vlastnímu dni.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: jevištní časovač se zvonkem pro konference: omezuje čas každého řečníka podle programu a má obrazovku pro pódium.
- **[Orar](https://chiuta.github.io/Orar/)**: kalendář a týdenní rozvrh (měsíc / týden / den / program) s událostmi, opakováními ve stylu RFC 5545, ISO týdny a státními svátky; pro dlouhodobější plánování.

## Funkce

Ověřeno v kódu a automatizovanými testy (headless Chromium, simulované hodiny, časové pásmo Europe/Bucharest):
- Odpočet do nejbližší půlnoci vypočtený podle místního kalendáře: ve dnech se změnou času trvají dny 23 nebo 25 hodin a odpočet to zohledňuje.
- Odpočet do konce pracovního týdne (sobota 00:00) nebo víkendu (pondělí 00:00). Víkend je pevně dán jako sobota–neděle; státní svátky v Rumunsku se považují za dny volna (zaškrtávací políčko „státní svátky“, ve výchozím stavu zapnuté, lze vypnout) a zobrazí se nejbližší svátek a jeho název.
- Samostatné rozvrhy pro pracovní dny a víkendy se šesti kategoriemi (spánek, dojíždění, práce, jídlo, volný čas, ostatní), pruh dne, „teď“ a zbývající čas podle kategorie; editor intervalů (i přes půlnoc). Editor upozorňuje na překrývající se intervaly; interval se začátkem = konec se ignoruje.
- Události: až 6 odpočtů k datu a času podle vašeho výběru (název do 40 znaků), seřazených chronologicky, se zbývajícím časem ve 24hodinových dnech (`z`) a `HH:MM:SS`; uplynulé události zůstávají zobrazeny s textem „před …“, dokud je nesmažete. Validace se zprávami (chybí název, chybí datum, limit 6).
- Budík ve zvolený čas s možností „opakovat denně“, zvukem opakovaným až do „stop“, vizuálním bliknutím a oznámením prohlížeče (pokud jej povolíte).

## Novinky (1.1.0)

- **Export do kalendáře (.ics)** pro: denní rozvrh (pracovní dny / víkend, týdenní opakování, hodiny jako „plovoucí hodiny“, s výjimkami pro státní svátky v Rumunsku na 12 měsíců), vaše události (s upozorněním 15 minut předem) a budík (denní opakování, je-li zaškrtnuto „opakovat denně“). Soubory byly zkontrolovány knihovnou Pythonu `icalendar` a nezávislým výpočtem pravoslavné Velikonoc.
- **Tisk / PDF rozvrhu**: tlačítko tisku připraví list se dvěma rozvrhy (pracovní dny a víkend) a seznamem událostí; zbytek stránky se netiskne.
- Záloha `.fff.json` (společný režim „fff-kit“, lokální, bez sítě): otevírá se z dialogu, který se zobrazí po kliknutí na verzi v patičce (export, export šifrovaný heslem, import s potvrzením, smazání dat aplikace). Záloha zahrnuje klíče `clepsidra.*`.
- Rozhraní má 8 jazyků (RO, EN, FR, IT, ES, PT, DE, HU); překlady kromě rumunštiny jsou automatické a nebyly ověřeny rodilými mluvčími.

## Novinky ve verzi 2.0.0

- **Složené rutiny**: řetězce časovačů (např. 25 min soustředění + 5 min pauza) s odlišnými zvuky pro soustředění, pauzu a konec. Začněte šablonou (Pomodoro, 50 + 10 nebo „z dnešního rozvrhu“) nebo si vytvořte vlastní (až 24 kroků, 10 opakování) a uložte ji (až 8). Pozastavit, přeskočit, zastavit; běžící rutina pokračuje po opětovném načtení stránky; historie posledních 30 spuštění zůstává jen v tomto prohlížeči a lze ji exportovat jako `.csv`.

## Uživatelská příručka

1. Otevřete stránku; hodiny se spustí samy.
2. Pro rozvrh: stiskněte „upravit rozvrh“, vyberte kartu „pracovní dny“ nebo „víkend“, změňte hodiny a kategorie nebo přidejte/smažte intervaly. Změny se automaticky ukládají v prohlížeči.
3. Pro budík: vyberte čas, zaškrtněte nebo odškrtněte „opakovat denně“ a stiskněte „aktivovat“ (při tomto kliknutí může prohlížeč požádat o povolení oznámení a zapne se zvuk).
4. Když budík zazvoní, stiskněte „stop“.

## Soukromí a síť

- Neodesílají se žádné síťové požadavky; soubor nenačítá žádné externí zdroje (má také restriktivní politiku CSP) a neobsahuje telemetrii.
- Lokální úložiště (`localStorage`): `clepsidra.schedule` (rozvrhy) a `clepsidra.alarm` (čas budíku, opakování, aktivní) a `clepsidra.holidays` (zaškrtávací políčko státních svátků) a `clepsidra.events` (události). Data v úložišti se při načtení ověřují; pokud je úložiště zablokováno, aplikace funguje, ale nastavení si nezachová. Klíče `clepsidra.schedule` a `clepsidra.events` jsou záměrně sdílené: aplikace Orar je čte (pouze pro čtení), aby importovala rozvrhy a odpočty; CLEPSIDRA nikdy nezapisuje do klíčů aplikace Orar (`fff.orar.*`).
- Exporty `.ics` a záloha `.fff.json` se vytvářejí v prohlížeči a stahují se jen po stisknutí tlačítek; neobsahují žádná jiná data než uvedená výše.
- Oprávnění: oznámení (vyžádají se jen po kliknutí na „aktivovat“) a zvuk.

## Omezení a upozornění

- **Budík funguje, jen dokud je stránka otevřená a aktivní.** Když je karta na pozadí, prohlížeče zpomalují časovače; na telefonu se zamčenou obrazovkou nebo se zavřenou stránkou může budík zazvonit pozdě nebo vůbec (aplikace to uvádí i v rozhraní; pokud budík zachytí pozdě, zobrazí „před N min“). Nepoužívejte jej jako jediný budík pro důležité věci.
- Pokud byla stránka v čase budíku zavřená, budík při opětovném otevření nezazvoní; naplánuje se na další výskyt daného času.
- V iOS/Safari je zvuk povolen až po akci uživatele: proto se zvuk zapíná, když stisknete „aktivovat“. Na skutečných zařízeních iOS jsem to nemohl otestovat.
- Seznam svátků odpovídá legislativě k datu kontroly a při změně zákona může zastarat; dny volna jiných vyznání a dny udělené jednorázovými rozhodnutími (mostové dny) nejsou zahrnuty.
- Výchozí rozvrh je příklad; upravte jej podle potřeby. Ve dnech se změnou času je pruh dne přizpůsoben skutečné délce (23/25 h), ale popisky 00–24 zůstávají pevné.

## Spuštění lokálně / offline

Stáhněte si `index.html` a otevřete jej v prohlížeči; funguje zcela bez internetu.

## Historie / Seznam změn

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimální velikost textu

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu

### 14. října 2026 (v1.1.0)
- Export `.ics` (rozvrh, události, budík), list k tisku / PDF s rozvrhem.
- Záloha `.fff.json` přes společné moduly (core, label, bundle); nové testy: `tests/fff-r8.test.mjs` a `tests/ics_check.py` (nezávislá kontrola; vyžaduje balíček Pythonu `icalendar`).

### 12. října 2026 (v1.0.0)
- 1.2.1 — 2026-10-22: plovoucí tlačítko Buy Me a Coffee už nezakrývá ovládací prvky na úzkých obrazovkách (je součástí toku stránky); plochy zaškrtávacích políček 24 px; PRODID exportovaných souborů `.ics` odpovídá verzi aplikace; klíče sdílené s Orar jsou zdokumentovány (záměrně, na straně Orar pouze pro čtení). Vylepšení pro mobily a přístupnost: text alespoň 12 px a dotykové plochy alespoň 24 px.
- 1.0.0 — 2026-10-12: verze a datum poslední aktualizace se zobrazují v aplikaci

### 11. října 2026 (druhý záznam)
- Nová funkce: „události“ — odpočty k datům zvoleným uživatelem, uložené lokálně (testováno: validace, přidání, řazení, uplynulé, smazání, zachování po opětovném načtení, limit 6).

### 11. října 2026
- Kontrola z 11. října 2026: axe 0 porušení, žádné chyby v konzoli, žádné horizontální přetékání při 360 px; odpočty se počítají dynamicky z místních hodin (včetně změny času 25. října 2026), takže neobsahují zastaralá pevná data.
- Nové: státní svátky v Rumunsku (seznam ověřen 11. října 2026 v Zákoníku práce, čl. 139, a v seznamu na rok 2026; pravoslavné Velikonoce vypočteny algoritmem Meeus, +13 dní) se v odpočtu týdne počítají jako dny volna; zaškrtávací políčko pro vypnutí, řádek „nejbližší svátek“. Snímek obrazovky aktualizován.

## Licence

Licence MIT — viz soubor `LICENSE`.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Shrnutí

CLEPSIDRA jsou jednosouborové „obrácené hodiny“ s rozhraním v 8 jazycích: čas zbývající do konce dne a pracovního týdne/víkendu, denní rozvrh s oddělenými šablonami pro všední dny a víkend a budík. Dny se změnou času (23/25 h) se řeší přes kalendářní půlnoc. Žádné síťové požadavky, žádná telemetrie; nastavení se uchovává v localStorage a při načtení se ověřuje. Budík funguje, jen dokud je stránka otevřená a aktivní (rozhraní je v tom upřímné). Licence zatím není deklarována.
