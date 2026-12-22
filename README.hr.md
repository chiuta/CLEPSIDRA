# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.2.3 · **Posljednje ažuriranje:** 22. 11. 2026.

**Status:** stabilna · **Izvanmrežno:** potpuno

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Obrnuti sat: ne prikazuje proteklo vrijeme, nego vrijeme preostalo do kraja dana i do kraja tjedna, uz budilicu i rasporede za radne dane i vikende.

**Uživo:** https://chiuta.github.io/CLEPSIDRA/

![Snimka zaslona](screenshot.en.png)

## Što je to

Jedna HTML datoteka bez vanjskih ovisnosti, sa sučeljem na 8 jezika. Prikazuje koliko je ostalo do ponoći, koliko je ostalo do kraja radnog tjedna (ili vikenda), koja se aktivnost „sada” odvija prema vašem rasporedu i koliko je sati danas ostalo u svakoj kategoriji. Nastala je „iz jedne misli u knjizi Nemurirea, o biološkom satu”.

## Clepsidra, Clopoțel ili Orar? Koja je razlika

Tri srodne aplikacije različite namjene. One ne razmjenjuju podatke jedna s drugom.

- **CLEPSIDRA**: prikazuje koliko je vremena preostalo (do kraja dana, radnog tjedna ili vikenda), s osobnim dnevnim rasporedom, događajima, budilicom i nizovima mjerača vremena. Namijenjena je jednoj osobi i njezinu vlastitom danu.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: scenski mjerač vremena sa zvonom za konferencije: ograničava vrijeme svakog govornika prema programu i ima zaslon za pozornicu.
- **[Orar](https://chiuta.github.io/Orar/)**: kalendar i tjedni raspored (mjesec / tjedan / dan / program) s događajima, ponavljanjima u stilu RFC-a 5545, ISO tjednima i državnim praznicima; za dugoročnije planiranje.

## Značajke

Provjereno u kodu i automatiziranim testovima (headless Chromium, simulirani sat, vremenska zona Europe/Bucharest):
- Odbrojavanje do sljedeće ponoći, izračunato prema lokalnom kalendaru: u danima s promjenom vremena dani traju 23 ili 25 sati i odbrojavanje to odražava.
- Odbrojavanje do kraja radnog tjedna (subota 00:00) ili vikenda (ponedjeljak 00:00). Vikend je utvrđen kao subota–nedjelja; državni praznici u Rumunjskoj tretiraju se kao neradni dani (potvrdni okvir „državni praznici”, prema zadanim postavkama uključen, može se isključiti), a prikazuju se sljedeći praznik i njegov naziv.
- Odvojeni rasporedi za radne dane i vikende, sa šest kategorija (spavanje, putovanje na posao, posao, obroci, slobodno vrijeme, ostalo), traka dana, „sada” i preostalo vrijeme po kategoriji; uređivač intervala (uključujući preko ponoći). Uređivač upozorava na preklapajuće intervale; interval s početkom = kraj zanemaruje se.
- Događaji: do 6 odbrojavanja do datuma i vremena po vašem izboru (naziv do 40 znakova), poredanih kronološki, s preostalim vremenom u 24-satnim danima (`z`) i `HH:MM:SS`; prošli događaji ostaju prikazani s oznakom „prije …” dok ih ne izbrišete. Provjera unosa s porukama (nedostaje naziv, nedostaje datum, ograničenje od 6).
- Budilica u odabrano vrijeme, s opcijom „ponavljaj svaki dan”, zvukom koji se ponavlja do „stop”, vizualnim bljeskom i obavijesti preglednika (ako je dopustite).

## Novosti (1.1.0)

- **Izvoz u kalendar (.ics)** za: dnevni raspored (radni dani / vikend, tjedno ponavljanje, sati kao „plutajući sati”, s iznimkama za državne praznike u Rumunjskoj tijekom 12 mjeseci), vaše događaje (s podsjetnikom 15 minuta ranije) i budilicu (dnevno ponavljanje ako je označeno „ponavljaj svaki dan”). Datoteke su provjerene Python bibliotekom `icalendar` i neovisnim izračunom pravoslavnog Uskrsa.
- **Ispis / PDF rasporeda**: gumb za ispis priprema list s dva rasporeda (radni dani i vikend) i popisom događaja; ostatak stranice se ne ispisuje.
- Sigurnosna kopija `.fff.json` (zajednički način „fff-kit”, lokalno, bez mreže): otvara se iz dijaloga koji se pojavljuje klikom na verziju u podnožju (izvoz, izvoz šifriran lozinkom, uvoz uz potvrdu, brisanje podataka aplikacije). Sigurnosna kopija obuhvaća ključeve `clepsidra.*`.
- Sučelje ima 8 jezika (RO, EN, FR, IT, ES, PT, DE, HU); prijevodi osim rumunjskog automatski su i nisu provjereni od izvornih govornika.

## Novosti u 2.0.0

- **Složene rutine**: nizovi mjerača vremena (npr. 25 min fokusa + 5 min stanke) s različitim zvukovima za fokus, stanku i završetak. Počnite od predloška (Pomodoro, 50 + 10 ili „iz današnjeg rasporeda”) ili izradite vlastitu (do 24 koraka, 10 ponavljanja) i spremite je (do 8). Pauza, preskakanje, zaustavljanje; rutina koja se izvodi nastavlja se nakon ponovnog učitavanja stranice; povijest posljednjih 30 pokretanja ostaje samo u ovom pregledniku i može se izvesti kao `.csv`.

## Korisnički vodič

1. Otvorite stranicu; sat se pokreće sam.
2. Za raspored: pritisnite „uredi raspored”, odaberite karticu „radni dani” ili „vikend”, promijenite sate i kategorije ili dodajte/izbrišite intervale. Promjene se automatski spremaju u pregledniku.
3. Za budilicu: odaberite vrijeme, označite ili uklonite oznaku „ponavljaj svaki dan” i pritisnite „aktiviraj” (pri tom kliku preglednik može zatražiti dopuštenje za obavijesti i uključuje se zvuk).
4. Kad budilica zazvoni, pritisnite „stop”.

## Privatnost i mreža

- Ne šalju se nikakvi mrežni zahtjevi; datoteka ne učitava vanjske resurse (ima i strogu CSP politiku) i nema telemetriju.
- Lokalna pohrana (`localStorage`): `clepsidra.schedule` (rasporedi) i `clepsidra.alarm` (vrijeme budilice, ponavljanje, aktivna) i `clepsidra.holidays` (potvrdni okvir državnih praznika) i `clepsidra.events` (događaji). Podaci u pohrani provjeravaju se pri učitavanju; ako je pohrana blokirana, aplikacija radi, ali ne pamti postavke. Ključevi `clepsidra.schedule` i `clepsidra.events` namjerno su zajednički: aplikacija Orar čita ih (samo za čitanje) kako bi uvezla rasporede i odbrojavanja; CLEPSIDRA nikada ne piše u ključeve aplikacije Orar (`fff.orar.*`).
- Izvozi `.ics` i sigurnosna kopija `.fff.json` stvaraju se u pregledniku i preuzimaju se samo kad pritisnete gumbe; ne sadrže podatke osim navedenih.
- Dopuštenja: obavijesti (traže se samo kad kliknete „aktiviraj”) i zvuk.

## Ograničenja i upozorenja

- **Budilica radi samo dok stranica ostaje otvorena i aktivna.** Kad je kartica u pozadini, preglednici usporavaju mjerače vremena; na telefonu sa zaključanim zaslonom ili sa zatvorenom stranicom budilica može zazvoniti s kašnjenjem ili uopće ne (aplikacija to kaže i u sučelju; ako otkrije budilicu s kašnjenjem, prikazuje „prije N min”). Nemojte je koristiti kao jedinu budilicu za važne stvari.
- Ako je stranica bila zatvorena u trenutku budilice, budilica ne zvoni pri ponovnom otvaranju; ponovno se zakazuje za sljedeće nastupanje tog vremena.
- Na iOS-u/Safariju zvuk je dopušten tek nakon korisničke radnje: zato se zvuk uključuje kad pritisnete „aktiviraj”. Nisam mogao testirati na stvarnim iOS uređajima.
- Popis praznika prati zakonodavstvo na datum provjere i može zastarjeti ako se zakon promijeni; neradni dani drugih vjeroispovijesti i oni dodijeljeni jednokratnim odlukama (mostovi) nisu uključeni.
- Zadani raspored je primjer; promijenite ga prema potrebi. U danima s promjenom vremena traka dana prilagođena je stvarnom trajanju (23/25 h), ali oznake 00–24 ostaju fiksne.

## Pokretanje lokalno / izvanmrežno

Preuzmite `index.html` i otvorite ga u pregledniku; radi potpuno bez interneta.

## Povijest / Dnevnik promjena

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: površine dodira i minimalna veličina teksta

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 iteracija, zaštita od clickjackinga

### 14. listopada 2026. (v1.1.0)
- Izvoz `.ics` (raspored, događaji, budilica), list za ispis / PDF rasporeda.
- Sigurnosna kopija `.fff.json` preko zajedničkih modula (core, label, bundle); novi testovi: `tests/fff-r8.test.mjs` i `tests/ics_check.py` (neovisna provjera; zahtijeva Python paket `icalendar`).

### 12. listopada 2026. (v1.0.0)
- 1.2.1 — 2026-10-22: plutajući gumb Buy Me a Coffee više ne prekriva kontrole na uskim zaslonima (nalazi se u toku stranice); površine potvrdnih okvira od 24 px; PRODID izvezenih `.ics` datoteka prati verziju aplikacije; ključevi zajednički s Orarom dokumentirani su (namjerno, samo za čitanje sa strane Orara). Dorada za mobilne uređaje i pristupačnost: tekst najmanje 12 px i površine dodira najmanje 24 px.
- 1.0.0 — 2026-10-12: verzija i datum posljednjeg ažuriranja prikazuju se u aplikaciji

### 11. listopada 2026. (drugi unos)
- Nova značajka: „događaji” — odbrojavanja do datuma koje bira korisnik, pohranjena lokalno (testirano: provjera, dodavanje, sortiranje, prošli, brisanje, trajnost nakon ponovnog učitavanja, ograničenje od 6).

### 11. listopada 2026.
- Provjera od 11. listopada 2026.: axe 0 povreda, bez pogrešaka u konzoli, bez horizontalnog preljevanja na 360 px; odbrojavanja se računaju dinamički prema lokalnom satu (uključujući promjenu vremena 25. listopada 2026.), pa ne sadrže zastarjele fiksne datume.
- Novo: državni praznici u Rumunjskoj (popis provjeren 11. listopada 2026. u Zakonu o radu, čl. 139, i u popisu za 2026.; pravoslavni Uskrs izračunat algoritmom Meeus, +13 dana) računaju se kao neradni dani u odbrojavanju tjedna; potvrdni okvir za isključivanje, redak „sljedeći praznik”. Snimka zaslona ažurirana.

## Licencija

MIT licencija — pogledajte datoteku `LICENSE`.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Sažetak

CLEPSIDRA je „obrnuti sat” u jednoj datoteci sa sučeljem na 8 jezika: vrijeme preostalo do kraja dana i radnog tjedna/vikenda, dnevni raspored s odvojenim predlošcima za radne dane i vikend te budilica. Dani s promjenom vremena (23/25 h) obrađuju se preko kalendarske ponoći. Bez mrežnih zahtjeva, bez telemetrije; postavke se čuvaju u localStorageu i provjeravaju pri učitavanju. Budilica radi samo dok je stranica otvorena i aktivna (sučelje je iskreno u vezi s tim). Licencija još nije deklarirana.
