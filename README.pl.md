# CLEPSIDRA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.2.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna · **Offline:** pełna

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Zegar odwrócony: nie czas, który upłynął, lecz czas pozostały do końca doby i tygodnia, a do tego budzik oraz plany dnia dla dni roboczych i weekendów.

**Na żywo:** https://chiuta.github.io/CLEPSIDRA/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Pojedynczy plik HTML bez zewnętrznych zależności, z interfejsem w 8 językach. Pokazuje, ile zostało do północy, ile zostało z tygodnia pracy (lub z weekendu), jaka czynność odbywa się „teraz” według Twojego planu oraz ile godzin zostało dziś w każdej kategorii. Powstał „z myśli zawartej w książce Nemurirea, o zegarze biologicznym”.

## Clepsidra, Clopoțel czy Orar? Jaka jest różnica

Trzy siostrzane aplikacje o różnym przeznaczeniu. Nie wymieniają między sobą danych.

- **CLEPSIDRA**: pokazuje, ile czasu zostało (z doby, tygodnia pracy lub weekendu), z osobistym planem dnia, wydarzeniami, budzikiem i rutynami z licznikami czasu. Jest dla jednej osoby i jej własnego dnia.
- **[Clopoțel](https://chiuta.github.io/Clopotel/)**: scenowy minutnik z dzwonkiem na konferencje: ogranicza czas każdego mówcy w programie i ma ekran sceniczny.
- **[Orar](https://chiuta.github.io/Orar/)**: kalendarz i tygodniowy rozkład zajęć (miesiąc / tydzień / dzień / agenda) z wydarzeniami, powtarzaniem w stylu RFC 5545, tygodniami ISO i świętami państwowymi; do planowania długoterminowego.

## Funkcje

Zweryfikowane w kodzie i w testach automatycznych (headless Chromium, symulowany zegar, strefa czasowa Europe/Bucharest):
- Odliczanie do najbliższej północy, liczone według lokalnego kalendarza: w dniach ze zmianą czasu doby trwają 23 lub 25 godzin, a odliczanie to uwzględnia.
- Odliczanie do końca tygodnia pracy (sobota 00:00) lub weekendu (poniedziałek 00:00). Weekend jest ustalony jako sobota–niedziela; święta państwowe w Rumunii są traktowane jako dni wolne (pole wyboru „święta państwowe”, domyślnie włączone, można wyłączyć), z wyświetlaniem najbliższego święta i jego nazwy.
- Oddzielne plany dla dni roboczych i weekendów, z sześcioma kategoriami (sen, dojazdy, praca, posiłki, czas wolny, inne), paskiem dnia, „teraz” i czasem pozostałym w każdej kategorii; edytor przedziałów (także przez północ). Edytor ostrzega o nakładających się przedziałach; przedział, w którym początek = koniec, jest ignorowany.
- Wydarzenia: do 6 odliczań do wybranej daty i godziny (nazwa do 40 znaków), posortowanych chronologicznie, z czasem pozostałym w 24-godzinnych dniach (`z`) i `HH:MM:SS`; minione wydarzenia pozostają wyświetlane z napisem „minęło … temu”, dopóki ich nie usuniesz. Walidacja z komunikatami (brak nazwy, brak daty, limit 6).
- Budzik o wybranej godzinie, z opcją „powtarzaj codziennie”, dźwiękiem powtarzanym do „stop”, wizualnym błyskiem i powiadomieniem przeglądarki (jeśli na to pozwolisz).

## Nowości (1.1.0)

- **Eksport do kalendarza (.ics)** dla: planu dnia (dni robocze / weekend, powtarzanie tygodniowe, godziny jako „godziny pływające”, z wyjątkami dla świąt państwowych w Rumunii na 12 miesięcy), Twoich wydarzeń (z przypomnieniem 15 minut wcześniej) i budzika (powtarzanie codzienne, jeśli zaznaczono „powtarzaj codziennie”). Pliki sprawdzono biblioteką Pythona `icalendar` oraz niezależnym obliczeniem daty prawosławnej Wielkanocy.
- **Druk / PDF planu**: przycisk druku przygotowuje arkusz z dwoma planami (dni robocze i weekend) oraz listą wydarzeń; reszta strony nie jest drukowana.
- Kopia zapasowa `.fff.json` (wspólny tryb „fff-kit”, lokalny, bez sieci): otwierana z okna dialogowego, które pojawia się po kliknięciu wersji w stopce (eksport, eksport zaszyfrowany hasłem, import z potwierdzeniem, usunięcie danych aplikacji). Kopia obejmuje klucze `clepsidra.*`.
- Interfejs ma 8 języków (RO, EN, FR, IT, ES, PT, DE, HU); tłumaczenia inne niż rumuńskie są automatyczne i niezweryfikowane przez native speakerów.

## Nowości w 2.0.0

- **Rutyny złożone**: łańcuchy minutników (np. 25 min skupienia + 5 min przerwy) z odrębnymi dźwiękami dla skupienia, przerwy i zakończenia. Zacznij od szablonu (Pomodoro, 50 + 10 lub „z dzisiejszego planu”) albo zbuduj własny (do 24 kroków, 10 powtórzeń) i zapisz go (do 8). Pauza, pominięcie, stop; uruchomiona rutyna wznawia się po ponownym załadowaniu strony; historia ostatnich 30 uruchomień pozostaje tylko w tej przeglądarce i można ją wyeksportować jako `.csv`.

## Instrukcja użytkownika

1. Otwórz stronę; zegar rusza sam.
2. Plan: naciśnij „edytuj plan”, wybierz kartę „dni robocze” lub „weekend”, zmień godziny i kategorie albo dodaj/usuń przedziały. Zmiany są zapisywane automatycznie w przeglądarce.
3. Budzik: wybierz godzinę, zaznacz lub odznacz „powtarzaj codziennie” i naciśnij „aktywuj” (po tym kliknięciu przeglądarka może poprosić o zgodę na powiadomienia i włącza dźwięk).
4. Gdy budzik dzwoni, naciśnij „stop”.

## Prywatność i sieć

- Nie jest wykonywane żadne żądanie sieciowe; plik nie ładuje zasobów zewnętrznych (ma też restrykcyjną politykę CSP) i nie zawiera telemetrii.
- Pamięć lokalna (`localStorage`): `clepsidra.schedule` (plany) i `clepsidra.alarm` (godzina budzika, powtarzanie, aktywność) i `clepsidra.holidays` (pole wyboru świąt państwowych) i `clepsidra.events` (wydarzenia). Dane w pamięci są walidowane przy ładowaniu; jeśli pamięć jest zablokowana, aplikacja działa, ale nie zachowuje ustawień. Klucze `clepsidra.schedule` i `clepsidra.events` są celowo współdzielone: aplikacja Orar odczytuje je (tylko do odczytu), aby zaimportować plany i odliczania; CLEPSIDRA nigdy nie zapisuje do kluczy Orar (`fff.orar.*`).
- Eksporty `.ics` i kopia zapasowa `.fff.json` są generowane w przeglądarce i pobierane tylko po naciśnięciu przycisków; nie zawierają żadnych danych poza powyższymi.
- Uprawnienia: powiadomienia (żądane tylko po kliknięciu „aktywuj”) i dźwięk.

## Ograniczenia i ostrzeżenia

- **Budzik działa tylko wtedy, gdy strona pozostaje otwarta i aktywna.** Gdy karta jest w tle, przeglądarki spowalniają liczniki czasu; na telefonie z zablokowanym ekranem lub przy zamkniętej stronie budzik może zadzwonić późno albo wcale (aplikacja informuje o tym także w interfejsie; jeśli wychwyci budzik z opóźnieniem, wyświetla „N min temu”). Nie używaj go jako jedynego budzika w ważnych sprawach.
- Jeśli strona była zamknięta w chwili budzika, budzik nie dzwoni po ponownym otwarciu; zostaje przełożony na następne wystąpienie tej godziny.
- W iOS/Safari dźwięk jest dozwolony dopiero po geście użytkownika: dlatego dźwięk włącza się po naciśnięciu „aktywuj”. Nie mogłem przetestować na prawdziwych urządzeniach z iOS.
- Lista świąt odpowiada przepisom z daty sprawdzenia i może się zdezaktualizować, jeśli prawo się zmieni; dni wolne innych wyznań lub przyznane decyzjami jednorazowymi (mostki) nie są uwzględnione.
- Domyślny plan jest przykładem; zmień go według potrzeb. W dniach ze zmianą czasu pasek dnia jest skalowany do rzeczywistego czasu trwania (23/25 h), ale etykiety 00–24 pozostają stałe.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; działa całkowicie bez internetu.

## Historia / Dziennik zmian

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem

### 14 października 2026 (v1.1.0)
- Eksport `.ics` (plan, wydarzenia, budzik), arkusz do druku / PDF planu.
- Kopia zapasowa `.fff.json` przez wspólne moduły (core, label, bundle); nowe testy: `tests/fff-r8.test.mjs` i `tests/ics_check.py` (niezależna weryfikacja; wymaga pakietu Pythona `icalendar`).

### 12 października 2026 (v1.0.0)
- 1.2.1 — 2026-10-22: pływający przycisk Buy Me a Coffee nie zasłania już elementów sterujących na wąskich ekranach (znajduje się w przepływie strony); cele pól wyboru 24 px; PRODID eksportowanych plików `.ics` odpowiada wersji aplikacji; klucze współdzielone z Orar są udokumentowane (celowo, tylko do odczytu po stronie Orar). dopracowanie mobilne i dostępności: tekst co najmniej 12 px i cele dotykowe co najmniej 24 px.
- 1.0.0 — 2026-10-12: wersja i data ostatniej aktualizacji są wyświetlane w aplikacji

### 11 października 2026 (drugi wpis)
- Nowa funkcja: „wydarzenia” — odliczanie do dat wybranych przez użytkownika, przechowywane lokalnie (przetestowano: walidację, dodawanie, sortowanie, minione, usuwanie, trwałość po przeładowaniu, limit 6).

### 11 października 2026
- Kontrola z 11 października 2026: axe 0 naruszeń, brak błędów w konsoli, brak poziomego przepełnienia przy 360 px; odliczania są liczone dynamicznie z lokalnego zegara (w tym ze zmiany czasu 25 października 2026), więc nie zawierają przestarzałych stałych dat.
- Nowość: rumuńskie święta państwowe (lista sprawdzona 11 października 2026 w Kodeksie pracy art. 139 i w wykazie na 2026 r.; prawosławna Wielkanoc obliczona algorytmem Meeusa, +13 dni) liczą się jako dni wolne w odliczaniu tygodnia; pole wyboru, wiersz „następne święto”. Zrzut ekranu zaktualizowany.

## Licencja

Licencja MIT — zob. plik `LICENSE`.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Podsumowanie

CLEPSIDRA to jednoplikowy „zegar odwrócony” z interfejsem w 8 językach: czas pozostały do końca doby i tygodnia pracy/weekendu, plan dnia z osobnymi szablonami dla dni roboczych i weekendów oraz budzik. Dni ze zmianą czasu (23/25 h) są obsługiwane przez północ kalendarzową. Brak żądań sieciowych, brak telemetrii; ustawienia są przechowywane w localStorage i walidowane przy ładowaniu. Budzik działa tylko wtedy, gdy strona jest otwarta i aktywna (aplikacja uczciwie mówi o tym w interfejsie). Licencja jeszcze nie zadeklarowana.
