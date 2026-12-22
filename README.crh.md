# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.2.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit · **Oflayn:** tam

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Tersine saat: keçken vaqıtnı degil, künniñ ve aftanıñ qalğan vaqıtını köstere; ayrıca budilnik ve iş künleri ile afta soñu içün cedveller beretir.

**Canlı:** https://chiuta.github.io/CLEPSIDRA/

![Ekran körüntüsi](screenshot.en.png)

## Bu nedir

Haricî bağlılığı olmağan, 8 tilde interfeysi olğan bir HTML dosyası. Gece yarısına ne qadar qalğanını, iş aftasınıñ (yaki afta soñunıñ) ne qadarı qalğanını, cedveliñizge köre "şimdi" qaysı faaliyet devam etkenini ve bugün er bir kategoriyada qaç saat qalğanını köstere. "Nemurirea kitabındaki biyolojik saat aqqında bir fikirden" başlay.

## Clepsidra, Clopoțel yaki Orar? Fark nedir

Başqa maqsatlı üç qardaş ilâve. Bir-biri ile veri alışverişi yapmaylar.

- **CLEPSIDRA**: şahsiy künlük cedvel, hadiselerniñ, budilnik ve tayymer rutinleri ile ne qadar vaqıt qalğanını (künniñ, iş aftasınıñ yaki afta soñunıñ) köstere. Bir adam ve onıñ öz küni içündir.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: konferenciyalar içün çanlı saxna tayymeri: gündemdeki er bir çıqışçınıñ vaqıtını sıñırlay ve saxna ekranı bar.
- **[Orar](https://chiuta.github.io/Orar/)**: hadiseler, RFC 5545 usulında tekrarlar, ISO aftaları ve devlet bayramları ile taqvim ve aftalıq cedvel (ay / afta / kün / gündem); uzunraq muddetli planlama içündir.

## İmkânlar

Kodda ve avtomatik testlerde (başsız Chromium, taqlit etilgen saat, Europe/Bucharest saat quşağı) tekşerildi:
- Soñraki gece yarısına qadar sayım, yerli taqvimge köre esaplanğan: saat deñişken künlerde kün 23 yaki 25 saat devam ete ve sayım bunı aksettire.
- İş aftasınıñ soñuna (Cumaertesi 00:00) yaki afta soñunıñ soñuna (Pazarertesi 00:00) qadar sayım. Afta soñu Cumaertesi–Pazar olaraq sabitlengen; Romaniyanıñ devlet bayramları dem küni sayıla ("devlet bayramları" işaret qutusı, ögdeñ açıq, qapatıla bile); soñraki bayram ve onıñ adı köstere.
- İş künleri ve afta soñu içün ayrı cedveller; altı kategoriya (uyqu, yol, iş, ashar, boş vaqıt, diger), kün çızığı, "şimdi" ve kategoriya başına qalğan vaqıt; aralıq redaktorı (gece yarısından keçkenler de). Redaktor çaqışqan aralıqlar aqqında añırta; başlanğıç = soñ olğan aralıq közge alınmay.
- Hadiseler: sizniñ saylağan tarih ve saatıñızğa qadar 6 sayımğa qadar (ad 40 işaretke qadar), xronologik tertipte, qalğan vaqıt 24 saatlıq künlerde (`z`) ve `HH:MM:SS` olaraq; keçken hadiseler siz sileñizge qadar "… evvel keçti" ile köstere. Haberlerle tekşerim (ad yoq, tarih yoq, 6 sıñır).
- Saylanğan saatta budilnik, "er kün tekrarla" saylavı ile, "toqta" basılğanğa qadar tekrarlanğan ses, körüv yalqını ve brauzer bildirimi (izin berseñiz).

## Yañı imkânlar (1.1.0)

- Munıñ içün **taqvimge ihraç (.ics)**: kün cedveli (iş künleri / afta soñu, aftalıq tekrar, saatler "yüzüvçi saatler" olaraq, 12 ay içün Romaniya devlet bayramları istisnaları ile), hadiselerñiz (15 daqqa evvelden hatırlatma ile) ve budilnik ("er kün tekrarla" işaretlengen olsa, künlük tekrar). Dosyalar Python `icalendar` kitaphanesi ile ve Ortodoks Paskalyasınıñ bağımsız esaplamı ile tekşerildi.
- **Cedvelniñ baskısı / PDF**: baskı tüymesi eki cedvelni (iş künleri ve afta soñu) ve hadiseler cedvelini ihtiva etken bir sayfa azırlay; sayfanıñ qalğan qısmı basılmay.
- `.fff.json` yedegi (umumiy "fff-kit" rejimi, yerli, tarmaqsız): altlıqtaki versiyağa tıqlağanda açılğan dialogdan açıla (ihraç, parol ile şifrelengen ihraç, tasdıq ile içeri aluv, ilâve verilerini silüv). Yedek `clepsidra.*` açarlarını qapsay.
- Interfeys 8 tilde (RO, EN, FR, IT, ES, PT, DE, HU); Romen tilinden maada tercimeler avtomatik ve ana tilini bilgenler tarafından tekşerilmegen.

## 2.0.0 yañılıqları

- **Birleşik rutinler**: diqqat, tınç ve soñ içün ayrı sesler ile tayymer zincirleri (meselâ 25 daqqa diqqat + 5 daqqa tınç). Şablondan (Pomodoro, 50 + 10 yaki "bugünki cedvelden") başlañız yaki öz zincirinizni yapıñız (24 adımğa qadar, 10 tekrar) ve saqlañız (8ge qadar). Toqtat, atla, toqta; işleyatqan rutina sayfa yañıdan yüklengennen soñ devam ete; soñki 30 çalıştırmanıñ tarihı bu brauzerde ğana qala ve `.csv` olaraq ihraç etilebile.

## Qullanıcı qılavuzı

1. Sayfanı açıñız; saat öz-özünden başlay.
2. Cedvel içün: "cedvelni tüzet"ke basıñız, "iş künleri" yaki "afta soñu" sekmesini saylañız, saatlerni ve kategoriyalarnı deñiştiriñiz yaki aralıqlar ekleñiz/silñiz. Deñişikliklerñiz brauzerde avtomatik saqlana.
3. Budilnik içün: saatnı saylañız, "er kün tekrarla" işaretini qoyuñız yaki alıñız ve "faallaştır"ğa basıñız (bu tıqlamada brauzer bildirimler içün izin soray bile ve ses faallaştırıla).
4. Budilnik çalğanda "toqta"ğa basıñız.

## Mahremlik ve tarmaq

- Hiç bir tarmaq talabı yapılmay; dosya haricî kaynaqlarnı yüklemey (ayrıca sıñırlayıcı CSP siyaseti bar) ve telemetriyası yoq.
- Yerli saqlav (`localStorage`): `clepsidra.schedule` (cedveller) ve `clepsidra.alarm` (budilnik saatı, tekrar, faal) ve `clepsidra.holidays` (devlet bayramları işaret qutusı) ve `clepsidra.events` (hadiseler). Saqlavdaki veriler yüklengende tekşerile; saqlav bloklanğan olsa, ilâve işley, amma sazlamalarnı saqlamay. `clepsidra.schedule` ve `clepsidra.events` açarları bilâqast ortaq qoyulğan: Orar ilâvesi cedvelni ve sayımlarnı içeri almaq içün olarnı oqup (ancaq oquv); CLEPSIDRA Orarnıñ açarlarına (`fff.orar.*`) asla yazmay.
- `.ics` ihraçları ve `.fff.json` yedegi brauzerde yaratıla ve ancaq tüymelerge basqanıñızda endirile; yuqarıdakilerden maada veri ihtiva etmeyler.
- İzinler: bildirimler (ancaq "faallaştır"ğa tıqlağanıñızda soralır) ve ses.

## Sıñırlar ve ihtarlar

- **Budilnik ancaq sayfa açıq ve faal qalğan müddetçe işley.** Sekme arqa planda olğanda brauzerler tayymerlerni yavaşlata; ekranı qılıtlı telefonda yaki sayfa qapalı olğanda budilnik keç çalıp yaki ğayet çalmayıp ola bile (ilâve bunı interfeysde de ayta; budilnikni keç tutsa, "N daq. evvel" köstere). Mühim işler içün onı yekâne budilnik olaraq qullanmañız.
- Budilnik vaqtında sayfa qapalı olsa, yañıdan açqanda budilnik çalmay; saatnıñ soñraki tekrarına yañıdan planlana.
- iOS/Safari'de ses ancaq qullanıcı areketinden soñ izinli: bunıñ içün "faallaştır"ğa basqanıñızda ses faallaştırıla. Aqiqiy iOS cihazlarında tekşerip olmadım.
- Bayramlar cedveli tekşerüv tarihindeki qanunğa tabi ve qanun deñişse eskirip ola bile; başqa dinlerniñ bayramları yaki bir sefer qararlar ile berilgen künler (köprü künleri) kirmey.
- Ögdeñ cedvel bir misaldir; kerekli kibi deñiştiriñiz. Saat deñişken künlerde kün çızığı aqiqiy müddetke (23/25 saat) köre ölçekleştirile, amma 00–24 etiketleri sabit qala.

## Yerli olaraq / oflayn işletüv

`index.html` dosyasını endiriñiz ve brauzerde açıñız; internetsiz tamamen işley.

## Tarih / Changelog

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: tuqunuv maqsatları ve eñ az metin büyüklügi

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 tekrarlav, clickjacking'den qorçalav

### 2026 senesi oktyabrniñ 14 (v1.1.0)
- `.ics` ihraç (cedvel, hadiseler, budilnik), cedvelniñ baskı / PDF sayfası.
- Umumiy modullar (core, label, bundle) vasıtasınen `.fff.json` yedegi; yañı testler: `tests/fff-r8.test.mjs` ve `tests/ics_check.py` (bağımsız tekşerüv; Python paketi `icalendar` kerek).

### 2026 senesi oktyabrniñ 12 (v1.0.0)
- 1.2.1 — 2026-10-22: yüzüvçi Buy Me a Coffee tüymesi endi dar ekranlarda idare elementlerini örtmey (sayfa aqımında tura); 24 px işaret qutusı maqsatları; ihraç etilgen `.ics` dosyalarınıñ PRODID'i ilâve versiyasına tabi; Orar ile ortaq açarlar belgelendi (bilâqast, Orar tarafında ancaq oquv). Mobil ve erişilebilirlik cilâsı: eñ az 12 px metin ve eñ az 24 px tuqunuv maqsatları.
- 1.0.0 — 2026-10-12: versiya ve soñki yañartma tarihı ilâvede köstere

### 2026 senesi oktyabrniñ 11 (ekinci yazma)
- Yañı imkân: "hadiseler" — qullanıcı saylağan tarihlerge sayımlar, yerli saqlana (tekşerildi: tekşerim, eklev, tertipleme, keçkenler, silüv, yañıdan yüklengende saqlanuv, 6 sıñır).

### 2026 senesi oktyabrniñ 11
- 2026 senesi oktyabrniñ 11 tekşerüvi: axe 0 bozuv, konsol hatası yoq, 360 px'te gorizontal taşuv yoq; sayımlar yerli saattan dinamik esaplana (2026 senesi oktyabrniñ 25 saat deñişikligi dail), şuña köre eskirgen sabit tarihler yoq.
- Yañı: Romaniyanıñ devlet bayramları (cedvel 2026 senesi oktyabrniñ 11 Mehnet Kodeksi 139-madde ve 2026 cedveli boyunca tekşerildi; Ortodoks Paskalyası Meeus algoritması ile esaplandı, +13 kün) afta sayımında dem küni sayıla; toqtat işaret qutusı, "soñraki bayram" satırı. Ekran körüntüsi yañartıldı.

## Lisenziya

MIT Lisenziyası — `LICENSE` dosyasına qarañız.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf

## Hulâsa

CLEPSIDRA — 8 tilli interfeysli bir dosyalı "tersine saat": künniñ ve iş aftasınıñ/afta soñunıñ qalğan vaqıtı, iş künü ve afta soñu içün ayrı şablonlı kün cedveli ve budilnik. Saat deñişken künler (23/25 saat) taqvim gece yarısı vasıtasınen işlenile. Tarmaq talabı yoq, telemetriya yoq; sazlamalar localStorage'da saqlana ve yüklengende tekşerile. Budilnik ancaq sayfa açıq ve faal olğan müddetçe işley (interfeysde bu aqqında samimiy). Lisenziya alâ deklarasiya etilmegen.
