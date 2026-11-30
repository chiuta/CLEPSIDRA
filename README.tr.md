# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** tam

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ters saat: geçen süreyi değil, günün ve haftanın kalan süresini gösterir; ayrıca bir alarm ile iş günleri ve hafta sonları için programlar sunar.

**Canlı:** https://chiuta.github.io/CLEPSIDRA/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

Harici bağımlılığı olmayan, 8 dilde arayüzü bulunan tek bir HTML dosyası. Gece yarısına ne kadar kaldığını, çalışma haftasının (veya hafta sonunun) ne kadarının kaldığını, programınıza göre "şu anda" hangi etkinliğin sürdüğünü ve bugün her kategoride kaç saat kaldığını gösterir. "Nemurirea kitabındaki biyolojik saat üzerine bir düşünceden" yola çıkar.

## Clepsidra, Clopoțel veya Orar? Fark nedir

Farklı amaçları olan üç kardeş uygulama. Birbirleriyle veri alışverişi yapmazlar.

- **CLEPSIDRA**: kişisel bir günlük program, etkinlikler, bir alarm ve zamanlayıcı rutinleriyle ne kadar zaman kaldığını (günün, çalışma haftasının veya hafta sonunun) gösterir. Tek bir kişi ve kendi günü içindir.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: konferanslar için çanlı bir sahne zamanlayıcısı: gündemdeki her konuşmacının süresini sınırlar ve bir sahne ekranı vardır.
- **[Orar](https://chiuta.github.io/Orar/)**: etkinlikler, RFC 5545 tarzı yinelemeler, ISO haftaları ve resmî tatillerle bir takvim ve haftalık ders/zaman çizelgesi (ay / hafta / gün / gündem); daha uzun vadeli planlama içindir.

## Özellikler

Kodda ve otomatik testlerde (başsız Chromium, simüle edilmiş saat, Europe/Bucharest saat dilimi) doğrulanmıştır:
- Bir sonraki gece yarısına geri sayım, yerel takvime göre hesaplanır: saat değişikliği olan günlerde gün 23 veya 25 saat sürer ve geri sayım bunu yansıtır.
- Çalışma haftasının sonuna (Cumartesi 00:00) veya hafta sonunun sonuna (Pazartesi 00:00) geri sayım. Hafta sonu Cumartesi–Pazar olarak sabittir; Romanya'daki resmî tatiller tatil günü sayılır ("resmî tatiller" onay kutusu, varsayılan olarak açık, kapatılabilir); bir sonraki tatil ve adı gösterilir.
- İş günleri ve hafta sonları için ayrı programlar; altı kategori (uyku, yolculuk, iş, yemekler, boş zaman, diğer), bir gün çubuğu, "şu an" ve kategori başına kalan süre; bir aralık düzenleyicisi (gece yarısını aşanlar dahil). Düzenleyici çakışan aralıkları uyarır; başlangıç = bitiş olan aralık yok sayılır.
- Etkinlikler: seçtiğiniz bir tarih ve saate en fazla 6 geri sayım (ad en fazla 40 karakter), kronolojik sıralı, kalan süre 24 saatlik günler (`z`) ve `HH:MM:SS` olarak; geçmiş etkinlikler siz silene kadar "… önce geçti" ile görünür kalır. İletilerle doğrulama (ad eksik, tarih eksik, 6 sınırı).
- Seçilen saatte alarm; "her gün tekrarla" seçeneği, "durdur"a basılana kadar tekrarlanan bir ses, görsel bir yanıp sönme ve bir tarayıcı bildirimi (izin verirseniz).

## Yeni özellikler (1.1.0)

- Şunlar için **takvim dışa aktarma (.ics)**: gün programı (iş günleri / hafta sonu, haftalık tekrar, saatler "kayan saat" olarak, 12 ay boyunca Romanya'nın resmî tatilleri için istisnalarla), etkinlikleriniz (15 dakika önceden hatırlatmayla) ve alarm ("her gün tekrarla" işaretliyse günlük tekrarla). Dosyalar Python `icalendar` kitaplığıyla ve Ortodoks Paskalyası'nın bağımsız bir hesaplamasıyla denetlendi.
- **Programın yazdırılması / PDF**: yazdır düğmesi iki programı (iş günleri ve hafta sonu) ve etkinlik listesini içeren bir sayfa hazırlar; sayfanın geri kalanı yazdırılmaz.
- `.fff.json` yedeği (ortak "fff-kit" modu, yerel, ağsız): alt bilgideki sürüme tıkladığınızda açılan iletişim kutusundan açılır (dışa aktarma, parolayla şifrelenmiş dışa aktarma, onaylı içe aktarma, uygulama verilerini silme). Yedek `clepsidra.*` anahtarlarını kapsar.
- Arayüz 8 dildedir (RO, EN, FR, IT, ES, PT, DE, HU); Rumence dışındaki çeviriler otomatiktir ve anadili konuşanlarca doğrulanmamıştır.

## 2.0.0'daki yenilikler

- **Birleşik rutinler**: odaklanma, mola ve bitiş için ayrı seslerle zamanlayıcı zincirleri (ör. 25 dk odaklanma + 5 dk mola). Bir şablondan (Pomodoro, 50 + 10 veya "bugünkü programdan") başlayın veya kendinizinkini oluşturun (en fazla 24 adım, 10 tekrar) ve kaydedin (en fazla 8). Duraklat, atla, durdur; çalışan bir rutin sayfa yeniden yüklendikten sonra devam eder; son 30 çalıştırmanın geçmişi yalnızca bu tarayıcıda kalır ve `.csv` olarak dışa aktarılabilir.

## Kullanım kılavuzu

1. Sayfayı açın; saat kendiliğinden başlar.
2. Program için: "programı düzenle"ye basın, "iş günleri" veya "hafta sonu" sekmesini seçin, saatleri ve kategorileri değiştirin ya da aralık ekleyin/silin. Değişiklikler tarayıcıda otomatik kaydedilir.
3. Alarm için: saati seçin, "her gün tekrarla"yı işaretleyin veya işareti kaldırın ve "etkinleştir"e basın (bu tıklamada tarayıcı bildirim izni isteyebilir ve ses etkinleştirilir).
4. Alarm çaldığında "durdur"a basın.

## Gizlilik ve ağ

- Hiçbir ağ isteği yapılmaz; dosya harici kaynak yüklemez (ayrıca kısıtlayıcı bir CSP politikası vardır) ve telemetri içermez.
- Yerel depolama (`localStorage`): `clepsidra.schedule` (programlar) ve `clepsidra.alarm` (alarm saati, tekrar, etkin) ve `clepsidra.holidays` (resmî tatiller onay kutusu) ve `clepsidra.events` (etkinlikler). Depolamadaki veriler yüklenirken doğrulanır; depolama engellenmişse uygulama çalışır ancak ayarları saklamaz. `clepsidra.schedule` ve `clepsidra.events` anahtarları bilerek paylaşılmıştır: Orar uygulaması programları ve geri sayımları içe aktarmak için bunları okur (salt okunur); CLEPSIDRA Orar'ın anahtarlarına (`fff.orar.*`) asla yazmaz.
- `.ics` dışa aktarmaları ve `.fff.json` yedeği tarayıcıda üretilir ve yalnızca düğmelere bastığınızda indirilir; yukarıdakilerin dışında veri içermezler.
- İzinler: bildirimler (yalnızca "etkinleştir"e tıkladığınızda istenir) ve ses.

## Sınırlar ve uyarılar

- **Alarm yalnızca sayfa açık ve etkin kaldığı sürece çalışır.** Sekme arka plandayken tarayıcılar zamanlayıcıları yavaşlatır; ekranı kilitli bir telefonda veya sayfa kapalıyken alarm geç çalabilir ya da hiç çalmayabilir (uygulama bunu arayüzde de söyler; alarmı geç yakalarsa "N dk önce" gösterir). Önemli şeyler için tek alarmınız olarak kullanmayın.
- Alarm anında sayfa kapalıysa, yeniden açıldığında alarm çalmaz; saatin bir sonraki oluşumuna yeniden planlanır.
- iOS/Safari'de ses yalnızca bir kullanıcı hareketinden sonra izinlidir: bu yüzden "etkinleştir"e bastığınızda ses etkinleştirilir. Gerçek iOS cihazlarında test edemedim.
- Tatil listesi, denetim tarihindeki mevzuatı izler ve yasa değişirse eskiyebilir; başka mezheplerin tatilleri veya tek seferlik kararlarla verilen günler (köprü günleri) dahil değildir.
- Varsayılan program bir örnektir; gerektiği gibi değiştirin. Saat değişikliği olan günlerde gün çubuğu gerçek süreye (23/25 sa) göre ölçeklenir, ancak 00–24 etiketleri sabit kalır.

## Yerel olarak / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; internet olmadan tamamen çalışır.

## Geçmiş / Changelog

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, clickjacking koruması

### 14 Ekim 2026 (v1.1.0)
- `.ics` dışa aktarma (program, etkinlikler, alarm), programın yazdırma / PDF sayfası.
- Ortak modüller (core, label, bundle) üzerinden `.fff.json` yedeği; yeni testler: `tests/fff-r8.test.mjs` ve `tests/ics_check.py` (bağımsız denetim; Python paketi `icalendar` gerekir).

### 12 Ekim 2026 (v1.0.0)
- 1.2.1 — 2026-10-22: yüzen Buy Me a Coffee düğmesi artık dar ekranlarda denetimleri örtmüyor (sayfa akışı içinde duruyor); 24 px onay kutusu hedefleri; dışa aktarılan `.ics` dosyalarının PRODID değeri uygulama sürümünü izliyor; Orar ile paylaşılan anahtarlar belgelendi (bilerek, Orar tarafında salt okunur). Mobil ve erişilebilirlik cilası: en az 12 px metin ve en az 24 px dokunma hedefleri.
- 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösteriliyor

### 11 Ekim 2026 (ikinci kayıt)
- Yeni özellik: "etkinlikler" — kullanıcının seçtiği tarihlere geri sayımlar, yerel olarak saklanır (test edildi: doğrulama, ekleme, sıralama, geçmiş, silme, yeniden yüklemede kalıcılık, 6 sınırı).

### 11 Ekim 2026
- 11 Ekim 2026 denetimi: axe 0 ihlal, konsol hatası yok, 360 px'te yatay taşma yok; geri sayımlar yerel saatten dinamik olarak hesaplanır (25 Ekim 2026 saat değişikliği dahil), dolayısıyla eskimiş sabit tarih içermez.
- Yeni: Romanya'nın resmî tatilleri (liste 11 Ekim 2026'da İş Kanunu md. 139'da ve bir 2026 listesinde denetlendi; Ortodoks Paskalyası Meeus algoritmasıyla hesaplandı, +13 gün) hafta geri sayımında tatil günü sayılır; durdurma onay kutusu, "sonraki tatil" satırı. Ekran görüntüsü güncellendi.

## Lisans

MIT Lisansı — `LICENSE` dosyasına bakın.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## Özet

CLEPSIDRA, 8 dilli arayüze sahip tek dosyalı bir "ters saat"tir: günün ve çalışma haftasının/hafta sonunun kalan süresi, iş günü ve hafta sonu için ayrı şablonlara sahip bir gün programı ve bir alarm. Saat değişikliği olan günler (23/25 sa) takvim gece yarısı üzerinden ele alınır. Ağ isteği yok, telemetri yok; ayarlar localStorage'da tutulur ve yüklenirken doğrulanır. Alarm yalnızca sayfa açık ve etkin olduğu sürece çalışır (arayüzde bu konuda dürüsttür). Lisans henüz belirtilmedi.
