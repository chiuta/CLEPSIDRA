# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.2.3 · **Ultima renovatio:** 2026-11-22

**Status:** stabilis · **Sine rete:** plena

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Horologium inversum: non tempus elapsum, sed tempus quod in die et in hebdomade superest, praeterea excitatorium et horaria pro diebus laboris et pro fine hebdomadis.

**Vivum:** https://chiuta.github.io/CLEPSIDRA/

![Imago tabulae](screenshot.en.png)

## Quid sit

Unum fasciculum HTML sine dependentiis externis, cum interfacie octo linguarum. Ostendit quantum usque ad mediam noctem supersit, quantum ex hebdomade laboris (vel ex fine hebdomadis) supersit, quae actio „nunc“ secundum horarium tuum agatur, et quot horae hodie in unaquaque categoria supersint. Incipit „ex cogitatione in libro Nemurirea, de horologio biologico“.

## Clepsidra, Clopoțel an Orar? Quid intersit

Tria opera sororia diversis finibus. Inter se data non permutant.

- **CLEPSIDRA**: ostendit quantum temporis supersit (ex die, ex hebdomade laboris vel ex fine hebdomadis), cum horario diurno personali, eventis, excitatorio et consuetudinibus cum mensuris temporis. Pro una persona et pro die eius proprio est.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: mensura temporis scaenica cum tintinnabulo pro conventibus: tempus cuiusque oratoris in ordine diei circumscribit et velum scaenicum habet.
- **[Orar](https://chiuta.github.io/Orar/)**: kalendarium et horarium hebdomadale (mensis / hebdomas / dies / ordo diei) cum eventis, repetitionibus ad morem RFC 5545, hebdomadibus ISO et feriis publicis; ad consilium diuturnius.

## Facultates

In codice et in probationibus automaticis comprobatae (Chromium sine capite, horologium simulatum, zona temporis Europe/Bucharest):
- Retrocomputatio usque ad proximam mediam noctem, secundum kalendarium locale computata: diebus cum mutatione horae dies 23 vel 25 horas durant et retrocomputatio hoc refert.
- Retrocomputatio usque ad finem hebdomadis laboris (Saturni dies 00:00) vel finis hebdomadis (Lunae dies 00:00). Finis hebdomadis fixus est Saturni dies–Solis dies; ferias publicas in Romania pro diebus liberis habet (capsula „feriae publicae“, per defaltam activata, deactivari potest), cum proxima feria eiusque nomine ostensis.
- Horaria separata pro diebus laboris et pro fine hebdomadis, cum sex categoriis (somnus, iter, labor, cibi, tempus liberum, alia), vitta diei, „nunc“ et tempore reliquo per categoriam; editor intervallorum (etiam trans mediam noctem). Editor de intervallis se superponentibus monet; intervallum cum initio = fine neglegitur.
- Eventa: usque ad 6 retrocomputationes usque ad diem et horam a te electas (nomen usque ad 40 characteres), chronologice ordinata, cum tempore reliquo in diebus 24 horarum (`z`) et `HH:MM:SS`; eventa praeterita monstrata manent cum „abhinc … praeteriit“ donec ea deleas. Validatio cum nuntiis (nomen deest, dies deest, limes 6).
- Excitatorium hora electa, cum optione „repete cotidie“, sono repetito usque ad „siste“, fulgore visibili et notificatione navigatri (si permittis).

## Nova (1.1.0)

- **Exportatio in kalendarium (.ics)** pro: horario diei (dies laboris / finis hebdomadis, repetitio hebdomadalis, horae ut „horae fluitantes“, cum exceptionibus pro feriis publicis Romaniae per 12 menses), eventis tuis (cum admonitione 15 minutis ante) et excitatorio (repetitio cotidiana si „repete cotidie“ notatum est). Fasciculi bibliotheca Python `icalendar` et computatione independenti Paschae orthodoxi examinati sunt.
- **Impressio / PDF horarii**: nodus impressionis folium parat cum duobus horariis (dies laboris et finis hebdomadis) et indice eventorum; reliqua pagina non imprimitur.
- Exemplar subsidiarium `.fff.json` (modus communis „fff-kit“, locale, sine rete): aperitur ex dialogo qui apparet cum versionem in pede paginae premis (exportatio, exportatio contrasigno cifrata, importatio cum confirmatione, deletio datorum applicationis). Exemplar subsidiarium claves `clepsidra.*` complectitur.
- Interfacies octo linguas habet (RO, EN, FR, IT, ES, PT, DE, HU); versiones praeter Romanicam automaticae sunt nec a locutoribus nativis comprobatae.

## Novum in 2.0.0

- **Consuetudines compositae**: catenae mensurarum temporis (e.g. 25 min intentionis + 5 min pausae) cum sonis distinctis pro intentione, pausa et fine. Incipe ab exemplari (Pomodoro, 50 + 10, vel „ex horario hodierno“) aut tuam construe (usque ad 24 gradus, 10 repetitiones) et serva (usque ad 8). Pausa, praeteri, siste; consuetudo currens post paginam renovatam continuatur; historia ultimarum 30 cursuum in hoc navigatro tantum manet et ut `.csv` exportari potest.

## Manuale usoris

1. Pagina aperi; horologium sponte incipit.
2. Pro horario: preme „horarium muta“, tabulam „dies laboris“ vel „finis hebdomadis“ elige, horas et categorias muta aut intervalla adde/dele. Mutationes in navigatro sponte servantur.
3. Pro excitatorio: horam elige, „repete cotidie“ nota vel dēnota et preme „activa“ (hoc click navigator veniam pro notificationibus rogare potest et sonum permittit).
4. Cum excitatorium sonat, preme „siste“.

## Secretum et rete

- Nulla petitio retis fit; fasciculus nullas res externas onerat (politicam CSP restrictivam quoque habet) et telemetriam non habet.
- Repositorium locale (`localStorage`): `clepsidra.schedule` (horaria) et `clepsidra.alarm` (hora excitatorii, repetitio, activum) et `clepsidra.holidays` (capsula feriarum publicarum) et `clepsidra.events` (eventa). Data in repositorio inter oneratum validantur; si repositorium obstructum est, applicatio operatur sed optiones non retinet. Claves `clepsidra.schedule` et `clepsidra.events` consulto communes sunt: applicatio Orar eas legit (lectio tantum) ut horaria et retrocomputationes importet; CLEPSIDRA numquam in claves Orar (`fff.orar.*`) scribit.
- Exportationes `.ics` et exemplar subsidiarium `.fff.json` in navigatro generantur et solum cum nodos premis deferuntur; nulla data praeter supra dicta continent.
- Permissiones: notificationes (solum cum „activa“ premis rogantur) et sonus.

## Limites et monita

- **Excitatorium solum operatur dum pagina aperta et activa manet.** Cum tabula in postscaenio est, navigatra mensuras temporis retardant; in telephono cum velo clauso vel pagina clausa excitatorium sero sonare potest aut omnino non (applicatio hoc in interfacie quoque dicit; si excitatorium sero deprehendit, „abhinc N min“ ostendit). Noli eo uti ut solo excitatorio pro rebus gravibus.
- Si pagina tempore excitatorii clausa erat, excitatorium in reapertura non sonat; ad proximam eius horae occurrentiam recomponitur.
- In iOS/Safari sonus tantum post gestum usoris permittitur: ideo sonus permittitur cum „activa“ premis. In vera iOS instrumenta probare non potui.
- Index feriarum legislationem die comprobationis sequitur et antiquari potest si lex mutatur; dies liberi aliarum confessionum vel decretis singularibus concessi (dies pontis) non includuntur.
- Horarium per defaltam exemplum est; muta prout opus est. Dies cum mutatione horae vittam diei ad veram durationem (23/25 h) scalatam habent, sed tituli 00–24 fixi manent.

## Cursus locale / sine rete

`index.html` deporta et in navigatro aperi; sine interrete omnino operatur.

## Historia / Index mutationum

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: fines tactus et magnitudo textus minima

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, defensio contra clickjacking

### 14 Octobris 2026 (v1.1.0)
- Exportatio `.ics` (horarium, eventa, excitatorium), folium impressionis / PDF horarii.
- Exemplar subsidiarium `.fff.json` per modulos communes (core, label, bundle); novae probationes: `tests/fff-r8.test.mjs` et `tests/ics_check.py` (comprobatio independens; fasciculum Python `icalendar` requirit).

### 12 Octobris 2026 (v1.0.0)
- 1.2.1 — 2026-10-22: nodus fluitans Buy Me a Coffee in velis angustis iam instrumenta non tegit (in fluxu paginae situs est); fines capsularum 24 px; PRODID fasciculorum `.ics` exportatorum versionem applicationis sequitur; claves cum Orar communes documentatae sunt (consulto, a parte Orar lectio tantum). perfectio mobilis et accessus: textus saltem 12 px et fines tactus saltem 24 px.
- 1.0.0 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur

### 11 Octobris 2026 (secunda inscriptio)
- Nova facultas: „eventa“ — retrocomputationes usque ad dies ab usore electos, localiter servatae (probatum: validatio, additio, ordinatio, praeterita, deletio, perseverantia post renovationem, limes 6).

### 11 Octobris 2026
- Comprobatio die 11 Octobris 2026: axe 0 violationes, nullae errores consolae, nulla superfusio horizontalis ad 360 px; retrocomputationes dynamice ex horologio locali computantur (inclusa mutatione horae die 25 Octobris 2026), itaque dies fixos antiquatos non continent.
- Novum: feriae publicae Romaniae (index die 11 Octobris 2026 in Codice Laboris art. 139 et in indice anni 2026 comprobatus; Pascha orthodoxum algorithmo Meeusii computatum, +13 dies) pro diebus liberis in retrocomputatione hebdomadis habentur; capsula sistendi, linea „proxima feria“. Imago tabulae renovata.

## Licentia

Licentia MIT — vide fasciculum `LICENSE`.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf

## Summarium

CLEPSIDRA est „horologium inversum“ in uno fasciculo cum interfacie octo linguarum: tempus reliquum in die et in hebdomade laboris/fine hebdomadis, horarium diei cum exemplaribus separatis pro diebus laboris et fine hebdomadis, et excitatorium. Dies DST (23/25 h) per mediam noctem kalendarii tractantur. Nullae petitiones retis, nulla telemetria; optiones in localStorage servantur et inter oneratum validantur. Excitatorium solum operatur dum pagina aperta et activa est (applicatio de hoc in interfacie sincera est). Licentia nondum declarata est.
