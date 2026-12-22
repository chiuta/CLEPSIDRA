# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.2.3 · **Palutni nevi kerdi:** 2026-11-22

**Statusi:** stabili · **Offline:** pherdo

Chibi e interfaceskere: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ceasuri anglal-pale: na o vrama so dža-ladža, ni o vrama so mai ačhel ando djes thaj ando kurko, thaj jek alarma thaj programi vaś e butjarne djesa thaj vaś e vikendura.

**Live:** https://chiuta.github.io/CLEPSIDRA/

![Fotografia e ekraneskiri](screenshot.en.png)

## So si

Jek HTML fajlo bi avrutne dependencie, le interfaceha ande 8 chibi. Sikavel kobor mai ačhel dži ki miždjesi, kobor mai ačhel andar o butjarno kurko (ja andar o vikendo), save aktivitate si „akana“ pala ćiro program, thaj kobor sata mai ačhen avdive ande sakova kategoria. Cirdel „andar jek gândo andi kârti Nemurirea, vaś o biologikano ceasuri“.

## Clepsidra, Clopoțel ja Orar? So si e diferencia

Trin phralutne aplikacie le alăve skopurenca. Na del-len data jek avrenca.

- **CLEPSIDRA**: sikavel kobor vrama mai ačhel (andar o djes, andar o butjarno kurko ja andar o vikendo), le personalno djesutno programiha, evenimentenca, jek alarma thaj timeri-rutine. Si vaś jek manuš thaj leskero aver djes.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: jek timeri vaś e skena le zvonuceha vaś konferencie: limitil e vrama vaś sakova vorbitori ando program thaj si les jek ekrani vaś e skena.
- **[Orar](https://chiuta.github.io/Orar/)**: jek kalendari thaj jek kurkutno orari (čhon / kurko / djes / agenda) evenimentenca, repetiție ando stilo RFC 5545, ISO-kurke thaj sarbători publice; vaś planificare mai lungo.

## Funkcie

Verificime ando kodi thaj ando automatizime teste (headless Chromium, simulime ceasuri, vremeskiri zona Europe/Bucharest):
- Numărătoare anglal-pale dži ki urmatori miždjesi, kalkulime pe lokalno kalendari: ando djesa le ceasuriskere skimbimaha o djes si 23 ja 25 sata thaj e numărătoare vazdel les.
- Numărătoare anglal-pale dži ko agor le butjarne kurkoskoro (sambata 00:00) ja le vikendoskoro (luni 00:00). O vikendo si fiksime sambata–duminica; e sarbători publice la Romaniake si dikhle sar djesa bi butjako (kutiuca „sarbători publice“, ankhardi sar implicito, šaj si phandli) thaj sikavel e urmatori sarbătoare thaj laskero nav.
- Alge programi vaś e butjarne djesa thaj vaś e vikendura, šov kategorienca (sovipe, drom, buti, xamaskero, svobodno vrama, aver), jek bara le djesesqiri, „akana“ thaj e vrama so ačhel pe kategoria; jek editori le intervalengiro (ando ful vi pal e miždjesi). O editori dikhavel kana si intervale so ćhuden pe jek avreste; jek interval le startoha = agor na si dikhlo.
- Evenimente: dži ki 6 numărătoare dži ki data thaj ora so tu alosares (nav dži ki 40 karaktere), rodime kronologikones, e vrama so ačhel ande djesa le 24 satengere (`z`) thaj `HH:MM:SS`; e evenimente so dža-ladže ačhen sikavde „dža-ladžo … angla“ dži kana tu na šines len; validacia mesajenca (nav bi, data bi, limita 6).
- Alarma ki ora so tu alosares, le opciaha „repetil sako djes“, jek avaz so repetil dži kana „stop“, jek vizualno flaši thaj jek notificacia le browserista (te tu del-čes čačipe).

## Neve funkcie (1.1.0)

- **Export ando kalendari (.ics)** vaś: o program le djesesqiro (butjarne djesa / vikendo, kurkutno repetiție, sata sar „plutitoare sata“, le excepciencar vaś e sarbători publice la Romaniake pe 12 čhon), ćire evenimente (le amintirea 15 minute angla) thaj e alarma (sako djes repetiție te si markime „repetil sako djes“). E fajle si verificime le biblioteka Python `icalendar` thaj jek nezavisno kalkulo le ortodoksko Pasteske.
- **Printo / PDF le programesko**: o buton vaś printo kerel jek foaie le duje programenca (butjarne djesa thaj vikendo) thaj e lista le evenimentengiri; e aver kotor le paginako na si printime.
- Backup `.fff.json` (kontroli modo „fff-kit“, lokalo, bi rețea): putrel andar o dijalogo so avel kana klikines pe versia ando footer (export, export enkriptime le parolaha, import le konfirmaciaha, šindipe le datengo le aplikaciako). O backup lel e čhavi `clepsidra.*`.
- E interfaca si 8 chibenca (RO, EN, FR, IT, ES, PT, DE, HU); e prevodurja avere de la romani si automatika thaj na verificime le manušenge so vorbin e chib sar dajake.

## Neve ando 2.0.0

- **Rutine kompuse**: lanțuri le timerengre (sar 25 min fokus + 5 min pauza) le diferite avazenca vaś fokus, pauza thaj agor. Pe te startuis andar jek șablono (Pomodoro, 50 + 10, ja „andar o program avdivesko“) ja kere ćiro (dži ki 24 pașurja, 10 repetiție) thaj čhuv les (dži ki 8). Pauza, ćhuv pal, stop; jek rutina so džal pale cirdel pal reload le paginako; e istoria le 30 palutne startengiri ačhel numa ando kava browseri thaj šaj si exportime sar `.csv`.

## Ghid vaś e manuša so keren buti

1. Putr e pagina; o ceasuri startil korkoro.
2. Vaś o program: ćhuv „editil o program“, alos o tab „butjarne djesa“ ja „vikendo“, skimb e sata thaj e kategorie ja ćhuv/šin intervale. E skimbimata si čhude korkoro ando browseri.
3. Vaś e alarma: alos e ora, markil ja demarkil „repetil sako djes“ thaj ćhuv „aktivil“ (pe kava klik o browseri šaj phučel permisia vaś notificacie thaj putrel o avaz).
4. Kana e alarma bašavel, ćhuv „stop“.

## Privatnost thaj rețea

- Ni jek rețeaskiri kerdi na kerdel; e fajla na čhivel avrutne resurse (si la vi jek restriktivo CSP politika) thaj nane telemetria.
- Lokalno čhipe (`localStorage`): `clepsidra.schedule` (e programi) thaj `clepsidra.alarm` (ora la alarmaki, repetia, aktivno) thaj `clepsidra.holidays` (kutiuca vaś e sarbători publice) thaj `clepsidra.events` (e evenimente). E data ando čhipe si validime kana čhivel; te o čhipe si phandlo, e aplikacia džal numa na čhivel e setări. E čhavi `clepsidra.schedule` thaj `clepsidra.events` si kontroli ando skopo: e aplikacia Orar vazdel len (numa citiši) te importil e programi thaj e numărătoare; CLEPSIDRA ni jekhvar na ćhinel ando čhavi le Orarosko (`fff.orar.*`).
- E exporturi `.ics` thaj o backup `.fff.json` si kerde ando browseri thaj ladine numa kana ćhines e butonura; nane lende data avrethe sar kola opral.
- Permisii: notificacie (phučle numa kana klikines „aktivil“) thaj avaz.

## Limite thaj avertismente

- **E alarma džal numa dži kana e pagina ačhel putrdi thaj aktivno.** Kana o tab si ando fundalo, e browsera ladžaren e timerura; pe telefono le ekrano phandlo ja le paginaha phandli e alarma šaj bašavel mai tarziu ja ni jekhvar (e aplikacia phenel kava vi ande interfaca; te lel e alarma mai tarziu, sikavel „N min angla“). Ma džuvdis la sar tumari jekhi alarma vaś lašo butja.
- Te e pagina sas phandli ande ora la alarmaki, e alarma na bašavel kana putres la pale; čhudi si pale pe urmatori vrama le orako.
- Pe iOS/Safari o avaz si dino numa palal jek gesto le manušesko: vaś kava o avaz putrel kana ćhines „aktivil“. Na šajinďem te testuiv pe čače iOS aparate.
- E lista le sarbătorengiri khelel pal e legislacia ande data le verificimasqiri thaj šaj džal paš-purani te skimbil e zakono; e djesa bi butjako le avre konfesiengere ja kola dine pal jekhvarutne hotărâri (puntsa) nane ando.
- O implicito program si jek misal; skimb les sar si tuke trebuin. E djesa le ceasuriskere skimbimaha si le bara le djesesqiri scalime pe čačiphen but vrama (23/25 h), ali e etichete 00–24 ačhen fiksime.

## Ĵal lokalo / offline

Ladin `index.html` thaj putr les ando browseri; džal pherdo bi internetosko.

## Istoria / Changelog

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: ținte vaś o atingeripe thaj minimalo baripe le textoski

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600,000 iteracie, aparare pal clickjacking

### 14 oktombre 2026 (v1.1.0)
- Export `.ics` (program, evenimente, alarma), foaie vaś printo / PDF le programesko.
- Backup `.fff.json` prik e kontrole moduluri (core, label, bundle); neve teste: `tests/fff-r8.test.mjs` thaj `tests/ics_check.py` (nezavisno verificare; trebul o pachet Python `icalendar`).

### 12 oktombre 2026 (v1.0.0)
- 1.2.1 — 2026-10-22: o plutitoro buton Buy Me a Coffee na mai ćhuvel pe e kontroluri pe ekranura tikne (si ando fluxo le paginako); ținte le checkbox-engere 24 px; PRODID le exportime fajlengero `.ics` džal pal e versia la aplikaciaki; e čhavi kontrole le Orarosa si dokumentime (ando skopo, numa citiši ki rig le Orarosqiri). Lašo kerdipe vaś mobilo thaj accesibilitate: text mai tikno 12 px na, ținte vaś atingeripe mai tikne 24 px na.
- 1.0.0 — 2026-10-12: e versia thaj e data la palutni nevi kerdi si sikavde ande aplikacia

### 11 oktombre 2026 (o dujto dromo)
- Nevi funkcia: „evenimente“ — numărătoare dži ki datura so alosel o manuš, čhude lokalo (testuime: validacia, ćhuvipe, rodipe, dža-ladže, šindipe, ačhipe pal reload, limita 6).

### 11 oktombre 2026
- Verificare ki 11 oktombre 2026: axe 0 violație, nane greši ando consola, nane orizontalo overflow pe 360 px; e numărătoare si kalkulime dinamikones andar o lokalo ceasuri (vi o skimbipe le ceasuriskero 25 oktombre 2026), vaś kova nane lende purane fiksime datura.
- Nevo: e sarbători publice la Romaniake (lista verificime 11 oktombre 2026 ando Codul Muncii art. 139 thaj ande jek lista 2026; o ortodoksko Paște kalkulime le algoritmosa Meeus, +13 djesa) si dikhle sar djesa bi butjako ando kurkutno numărătoare; checkbox vaś stop, rând „urmatori sarbătoare“. Screenshot nevo-kerdo.

## Licenca

Licenca MIT — dikh o fajlo `LICENSE`.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakti: alexio@trom.tf

## Rezumato

CLEPSIDRA si jek „ceasuri anglal-pale“ andar jek fajlo le interfaceha ande 8 chibi: e vrama so ačhel ando djes thaj ando butjarno kurko/vikendo, jek program le djesesqiro le diferite șabloanenca vaś e butjarne djesa thaj vaś e vikendura, thaj jek alarma. E djesa le skimbimaha le ceasuriskere (23/25 h) si rezolvime prik e kalendaruskiri miždjesi. Nane rețeaskere kerdipe, nane telemetria; e setări ačhen ando localStorage thaj si validime kana čhivel. E alarma džal numa dži kana e pagina si putrdi thaj aktivno (si sinceri pal kava ande interfaca). Licenca si na deklarime akana.
