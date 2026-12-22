# CLEPSIDRA

[English](README.md) · **Română** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiune:** 2.2.5 · **Ultima actualizare:** 2026-12-13

**Stare:** stabil · **Offline:** complet

Limbile interfeței: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ceas invers: nu timpul scurs, ci timpul rămas din zi și din săptămână, plus alarmă și programe pentru zile lucrătoare și weekend.

**Live:** https://chiuta.github.io/CLEPSIDRA/

![Captura de ecran](screenshot.ro.png)

## Ce este

Un singur fișier HTML, fără dependențe externe, cu interfață în 8 limbi. Arată cât a mai rămas până la miezul nopții, cât a mai rămas din săptămâna de lucru (sau din weekend), ce activitate are loc „acum” după programul tău și câte ore au mai rămas azi din fiecare categorie. Pornește „de la un gând din cartea Nemurirea, despre ceasul biologic”.

## Clepsidra, Clopoțel sau Orar? Care e diferența

Trei aplicații surori, cu scopuri diferite. Nu își schimbă date între ele.

- **CLEPSIDRA**: arată cât timp a mai rămas (din zi, din săptămâna de lucru sau din weekend), cu un program zilnic personal, evenimente, alarmă și rutine cu cronometre. Este pentru o singură persoană și pentru propria zi.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: cronometru de scenă cu clopoțel pentru conferințe: limitează timpul fiecărui vorbitor din agendă și are ecran pentru scenă.
- **[Orar](https://chiuta.github.io/Orar/)**: calendar și program săptămânal (lună / săptămână / zi / agendă), cu evenimente, recurențe în stil RFC 5545, săptămâni ISO și sărbători legale; pentru planificarea pe termen mai lung.

## Funcții

Verificate în cod și în teste automate (Chromium headless, ceas simulat, fus orar Europe/Bucharest):
- Numărătoare inversă până la următoarea miezul nopții, calculată pe calendarul local: în zilele cu schimbarea orei zilele durează 23 sau 25 de ore și numărătoarea o reflectă.
- Numărătoare până la sfârșitul săptămânii de lucru (sâmbătă 00:00) sau al weekendului (luni 00:00). Weekendul este fix sâmbătă–duminică; zilele de sărbătoare legală din România sunt tratate ca zile libere (bifa „sărbători legale”, activă implicit, se poate opri), cu afișarea următoarei sărbători și a numelui ei.
- Program separat pentru zile lucrătoare și weekend, cu șase categorii (somn, deplasare, serviciu, mese, timp liber, altele), bară a zilei, „acum” și timpul rămas pe categorii; editor de intervale (inclusiv peste miezul nopții). Editorul avertizează la intervale suprapuse; un interval cu început = sfârșit este ignorat.
- Evenimente: până la 6 numărători inverse către o dată și o oră alese de tine (nume până la 40 de caractere), sortate cronologic, cu timpul rămas în zile de 24 de ore (`z`) și `HH:MM:SS`; evenimentele trecute rămân afișate cu „a trecut de …” până le ștergi. Validare cu mesaje (nume lipsă, dată lipsă, limită de 6).
- Alarmă la o oră aleasă, cu opțiunea „repetă zilnic”, sunet repetat până la „oprește”, flash vizual și notificare de browser (dacă o permiți).

## Funcții noi (1.1.0)

- **Export calendar (.ics)** pentru: programul zilei (zile lucrătoare / weekend, repetare săptămânală, orele ca „ore plutitoare”, cu excepții pentru sărbătorile legale ale României pe 12 luni), evenimentele tale (cu memento cu 15 minute înainte) și alarma (repetare zilnică dacă „repetă zilnic” este bifat). Fișierele au fost verificate cu biblioteca Python `icalendar` și cu un calcul independent al Paștelui ortodox.
- **Tipărire / PDF a programului**: butonul de tipărire pregătește o foaie cu cele două programe (zile lucrătoare și weekend) și lista evenimentelor; restul paginii nu se tipărește.
- Copie de siguranță `.fff.json` (modul comun „fff-kit”, local, fără rețea): se deschide din dialogul care apare la clic pe versiunea din subsol (export, export criptat cu parolă, import cu confirmare, ștergerea datelor aplicației). Copia cuprinde cheile `clepsidra.*`.
- Interfața are 8 limbi (RO, EN, FR, IT, ES, PT, DE, HU); traducerile în afară de română sunt automate și neverificate de vorbitori nativi.

## Funcții noi (2.0.0)

- **Rutine compuse**: lanțuri de cronometre (de ex. studiu 25 min + pauză 5 min), cu sunet diferit pentru concentrare, pauză și final. Pornești de la un șablon (Pomodoro, 50 + 10, sau „din programul de azi”, adică intervalele rămase din programul tău) ori îți construiești propria rutină (până la 24 de etape și 10 repetări), pe care o poți salva (până la 8).
- Rularea poate fi pusă în pauză, sărită sau oprită și își reia drumul după reîncărcarea paginii; **istoricul** ultimelor 30 de rulări se păstrează doar în acest browser și poate fi exportat ca `.csv` sau șters.
- Sunetul și notificarea apar doar cât pagina rămâne deschisă (ca la alarmă). Cheile noi: `clepsidra.routines`, `clepsidra.rhist`, `clepsidra.run`. Nu s-a făcut legătura directă cu aplicația Orar (aplicațiile nu își schimbă date între ele); șablonul „din programul de azi” folosește programul din Clepsidra.

## Manual de utilizare

1. Deschide pagina; ceasul pornește singur.
2. Pentru program: apasă „editează programul”, alege fila „zile lucrătoare” sau „weekend”, modifică orele și categoriile sau adaugă/șterge intervale. Modificările se salvează automat în browser.
3. Pentru alarmă: alege ora, bifează sau nu „repetă zilnic” și apasă „activează” (la acest clic browserul poate cere permisiunea pentru notificări și activează sunetul).
4. Când alarma sună, apasă „oprește”.

## Confidențialitate și rețea

- Nu se face nicio cerere de rețea; fișierul nu încarcă resurse externe (are și o politică CSP restrictivă) și nu are telemetrie.
- Stocare locală (`localStorage`): `clepsidra.schedule` (programele) și `clepsidra.alarm` (ora alarmei, repetare, activă) și `clepsidra.holidays` (bifa sărbători legale) și `clepsidra.events` (evenimentele). Datele din stocare sunt validate la încărcare; dacă stocarea e blocată, aplicația merge, dar nu păstrează setările. Cheile `clepsidra.schedule` și `clepsidra.events` sunt partajate intenționat: aplicația Orar le citește (doar citire) ca să importe programele și numărătorile inverse; CLEPSIDRA nu scrie niciodată în cheile Orar (`fff.orar.*`).
- Exporturile `.ics` și copia `.fff.json` se generează în browser și se descarcă doar la apăsarea butoanelor; nu conțin date în afara celor de mai sus.
- Permisiuni: notificări (cerute doar la clicul pe „activează”) și sunet.

## Limite și avertismente

- **Alarma funcționează doar cât pagina rămâne deschisă și activă.** Cu fila în fundal browserele încetinesc temporizatoarele, pe telefon cu ecranul blocat sau cu pagina închisă alarma poate suna cu întârziere sau deloc (aplicația spune acest lucru și în interfață; dacă prinde alarma târziu, afișează „cu N min în urmă”). Nu o folosi ca unică alarmă pentru lucruri importante.
- Dacă pagina a fost închisă în momentul alarmei, alarma nu sună la redeschidere; se reprogramează pentru următoarea apariție a orei.
- Pe iOS/Safari sunetul este permis doar după un gest al utilizatorului: de aceea sunetul se activează la apăsarea „activează”. Nu am putut testa pe dispozitive iOS reale.
- Lista sărbătorilor urmează legislația la data verificării și poate deveni perimată dacă legea se schimbă; zilele libere ale altor culte sau cele acordate prin decizii punctuale (punți) nu sunt incluse.
- Programul implicit este un exemplu; schimbă-l după nevoie. Zilele cu schimbare de oră au bara de zi scalată la durata reală (23/25 h), dar etichetele 00–24 rămân fixe.

## Rulare locală / offline

Descarcă `index.html` și deschide-l în browser; funcționează complet fără internet.

## Istoric / Changelog

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: ținte tactile și text minim

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterații, protecție anti-clickjacking

### 14 octombrie 2026 (v1.1.0)
- Export `.ics` (program, evenimente, alarmă), foaie de tipărire / PDF a programului.
- Copie `.fff.json` prin modulele comune (core, label, bundle); teste noi: `tests/fff-r8.test.mjs` și `tests/ics_check.py` (verificare independentă; necesită pachetul Python `icalendar`).

### 12 octombrie 2026 (v1.0.0)
- 1.2.1 — 2026-10-22: butonul plutitor Buy Me a Coffee nu mai acoperă controalele pe ecrane înguste (stă în fluxul paginii); ținte de 24 px la casetele de bifat; PRODID-ul fișierelor `.ics` exportate urmează versiunea aplicației; cheile partajate cu Orar sunt documentate (intenționat, doar citire din partea Orar). finisaje pentru mobil și accesibilitate: text de cel puțin 12 px și ținte tactile de cel puțin 24 px.
- 1.0.0 — 2026-10-12: versiunea și data ultimei actualizări sunt afișate în aplicație

### 11 octombrie 2026 (a doua intrare)
- Funcție nouă: „evenimente” — numărători inverse către date alese de utilizator, păstrate local (testat: validare, adăugare, sortare, trecut, ștergere, persistență la reîncărcare, limita de 6).

### 11 octombrie 2026
- Verificare la 11 octombrie 2026: axe 0 violări, fără erori în consolă, fără depășire orizontală la 360 px; numărătorile se calculează dinamic din ceasul local (inclusiv schimbarea orei din 25 octombrie 2026), deci nu conțin date fixe perimate.
- Nou: sărbătorile legale ale României (listă verificată la 11 octombrie 2026 în Codul muncii art. 139 și într-o listă 2026; Paștele ortodox calculat prin algoritmul Meeus, +13 zile) contează ca zile libere în numărătoarea săptămânii; bifă de oprire, linie „următoarea sărbătoare”. Captura de ecran actualizată.

## Licență

Licență Apache-2.0 — vezi fișierul `LICENSE`.

## Autor

Alexio — Alexandru-Ionuț Chiuță, contact: alexio@trom.tf

## Rezumat

CLEPSIDRA este un „ceas invers” într-un singur fișier, cu interfață în 8 limbi: timpul rămas din zi și din săptămâna de lucru/weekend, un program zilnic cu șabloane separate pentru zilele lucrătoare și weekend, și o alarmă. Zilele cu schimbarea orei (23/25 h) sunt tratate prin miezul nopții calendaristic. Fără cereri de rețea, fără telemetrie; setările se păstrează în localStorage și sunt validate la încărcare. Alarma funcționează doar cât pagina este deschisă și activă (interfața spune acest lucru deschis). Licență nedeclarată încă.
