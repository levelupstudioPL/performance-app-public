# Perfo Daily

**Codzienny asystent specjalisty performance.** Łączy dane z Google Analytics 4 i Google Ads dla kont x-kom i Neonet i każdego ranka wystawia krótką listę zadań: co dziś poprawić w kampaniach, dlaczego i jak. Zamiast przeglądać panele, specjalista dostaje gotową shortlistę najważniejszych problemów, odhacza wykonane poprawki, a aplikacja po kilku dniach sama sprawdza, czy zmiana przyniosła efekt.

To repozytorium zawiera **pliki instalacyjne** (kod aplikacji jest w prywatnym repozytorium).

---

## Co robi aplikacja

**1. Zbiera dane** — z Google Ads (kampanie, grupy reklam, słowa kluczowe, wyszukiwane hasła, produkty) i GA4 (sesje, konwersje, przychód, landingi, urządzenia). Źródło: API Google po zalogowaniu kontem Google albo eksporty CSV.

**2. Analizuje je zestawem reguł** — ok. 30 reguł w siedmiu obszarach:

| Obszar | Przykład problemu, który wykrywa |
|---|---|
| **Koszt** | kampania pali budżet poniżej progu rentowności, CPA 2× nad celem, hasła bez konwersji od 30 dni |
| **Strategia** | strategia stawek bez wystarczającej liczby konwersji, budżet ograniczony przy dobrym ROAS, brand miesza się z generykiem |
| **Treść** | słaba siła reklamy RSA, brak rozszerzeń, nagłówki bez słowa kluczowego |
| **Słowa kluczowe** | kanibalizacja między kampaniami, brak wykluczeń dla haseł śmieciowych |
| **Landing** | strona z wysokim odrzuceniem lub bez ruchu w GA4 mimo kosztu w Ads |
| **Feed** | produkty z kosztem bez wyświetleń w sklepie |
| **Tracking** | rozjazd konwersji Ads vs GA4, kampania bez dopasowania w GA4 |

Każde wykrycie dostaje wynik `wartość × pewność × pilność × nowość`. Na listę trafia maksymalnie 10 najważniejszych kart dziennie (plus wszystkie krytyczne), z limitem na obszar, żeby lista nie była samymi „kosztami”. Problemy nadrzędne wyciszają pochodne — np. zepsuty tracking blokuje alerty o CPA, bo liczby i tak są niewiarygodne.

**3. Pokazuje shortlistę** — każda karta to: co się dzieje (z liczbami), dlaczego to ważne, konkretny krok do wykonania, link do obiektu w Google Ads. Specjalista oznacza *Zrobione*, *Odkładam* albo *Nie dotyczy* (z powodem).

**4. Weryfikuje efekt** — po 7 dniach od oznaczenia „Zrobione” aplikacja porównuje metryki przed/po i zapisuje wynik: poprawa, bez zmian, pogorszenie. Widok *Status* pokazuje, co zespół zrobił i co z tego wyszło.

**5. Warstwa Claude (opcjonalnie)** — po wpisaniu klucza Anthropic API karty dostają przycisk: zaproponuj nagłówki RSA, wygeneruj listę wykluczeń, wyjaśnij problem prościej, zadaj pytanie o tę kartę. Dane są oczyszczane z e-maili i telefonów przed wysłaniem.

## Jak to działa technicznie

- **Serwer** (Python, lokalna baza SQLite) stoi na komputerze prowadzącego zespół: pobiera dane, liczy reguły, trzyma konta i historię. Codziennie o 7:00 uruchamia pełny cykl: synchronizacja → analiza → weryfikacja.
- **Aplikacja desktopowa** (ikona w zasobniku / pasku menu) u każdego specjalisty: pokazuje listę dnia, liczbę otwartych kart na ikonie, pozwala odhaczać zadania.
- **Bezpieczeństwo**: lokalne konta z hasłem (min. 12 znaków), role *specjalista / lead / admin*, dostęp do kont reklamowych per użytkownik, blokada po 5 nieudanych logowaniach, dziennik zdarzeń. Dane nie opuszczają firmy — poza zapytaniami do API Google i (jeśli włączone) Anthropic.
- **Aktualizacje**: aplikacja sama sprawdza nowe wersje w tym repozytorium.

---

## Pobierz najnowszą wersję

<!-- DOWNLOADS:START — ten blok podmienia automatycznie workflow publikacji; nie edytuj ręcznie -->
**Aktualna wersja: 0.11.1** (wszystkie wydania: [Releases](https://github.com/levelupstudioPL/performance-app-public/releases))

| System | Pobierz | Uwagi |
|---|---|---|
| Windows 10/11 | [PerfoDaily-Setup-0.11.1.exe](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.11.1/PerfoDaily-Setup-0.11.1.exe) | Serwer + aplikacja (typ „Serwer + aplikacja” u prowadzącego, „Tylko aplikacja” u specjalistów). SmartScreen: *Więcej informacji → Uruchom mimo to*. |
| macOS Apple Silicon (M1–M4) | [PerfoDaily-0.11.1-mac-arm64.dmg](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.11.1/PerfoDaily-0.11.1-mac-arm64.dmg) | Przeciągnij obie aplikacje do Applications; pierwsze uruchomienie: *prawy klik → Otwórz*. |
| macOS Intel | [PerfoDaily-0.11.1-mac-x64.dmg](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.11.1/PerfoDaily-0.11.1-mac-x64.dmg) | jw. |
| Serwer Linux (VPS) | [perfo-daily-server-linux.tar.gz](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.11.1/perfo-daily-server-linux.tar.gz) | Instalacja jednym poleceniem — sekcja „Serwer na VPS” niżej. Aktualizuje się sam o 6:30. |
<!-- DOWNLOADS:END -->

<!-- CHANGELOG:START — ten blok podmienia automatycznie workflow publikacji; nie edytuj ręcznie -->
## Historia zmian

### 0.11.1 — 2026-12-29

- **Mac: aktualizacja przez przeciągnięcie wreszcie działa od razu.** Nowa wersja serwera sama zamyka starszą, która działała w tle (wcześniej aplikacja łączyła się ze starą i pokazywała stary numer). Autostart przestawia się na nową kopię aplikacji.
- Aplikacja desktopowa pokazuje swój prawdziwy numer wersji (wcześniej zawsze 0.7.0).

### 0.11.0 — 2026-12-29

- **Chmura, etap 2 — wspólna baza (Neon):** Dane → „Wspólna baza (Neon)” → wklej adres bazy. Aplikacja kopiuje do niej użytkowników, karty, „Zrobione” i kalibrację, a adres przekazuje do chmury. Od następnego cyklu listy policzone w chmurze widać w aplikacji, a obsłużone karty widzi cykl. Surowe dane Ads i GA4 zostają poza bazą.
- Gdy działa chmura, komputer z serwerem nie wysyła już drugiego raportu mailowego, a przy wspólnej bazie nie liczy list drugi raz.
- Brak połączenia ze wspólną bazą jest opisany wprost. Awaryjny powrót do bazy na komputerze: `perfo-server --state-db-off`.

### 0.10.2 — 2026-12-29

- **REC-FEED-03 przestała zasypywać listę.** Reguła wymaga teraz realnej sprzedaży (min. 5 konwersji) i porównuje produkt ze średnią kampanii; produkty z jednej kampanii są na jednej karcie. Wcześniej trafiały do niej też produkty bez konwersji.
- Ponowne przeliczenie tego samego dnia zastępuje listę zamiast dublować karty; karty już obsłużone zostają.
- Karty zbiorcze dwóch różnych reguł w tej samej kampanii nie przesłaniają się nawzajem.
- **Chmura:** panel pokazuje „częściowy” i listę problemów, gdy przebieg się skończył, ale nie pobrał wszystkich źródeł, oraz czy wyszedł raport mailowy.
- **Chmura:** „Zaktualizuj ustawienia w chmurze” przenosi też odbiorców raportu, użytkowników i kalibrację (wcześniej tylko za pierwszym razem).
- Przeliczanie zużywa kilka razy mniej pamięci.

### 0.10.1 — 2026-12-29

- Naprawione pobieranie GA4: błąd „401 Request had invalid authentication credentials” pojawiał się po godzinie od połączenia konta Google, bo aplikacja nie odświeżała tokenu. Ponowne łączenie konta nie jest potrzebne.
- Instrukcja tokenu GitHub w panelu „Chmura” wymienia też wymagane uprawnienie **Workflows**.

### 0.10.0 — 2026-12-23

- **Chmura, etap 1 — poranny cykl bez włączonego komputera:** Dane → „Chmura” → „Przenieś do chmury”. Aplikacja zapisuje w Twoim **prywatnym** repo GitHub zaszyfrowane sekrety (ustawienia, klucze, połączenie Google, użytkownicy i kalibracja), workflow cyklu i uruchamia pierwsze pobranie 90 dni. Od tej chwili co rano GitHub Actions pobiera dane, przelicza listy, weryfikuje poprawki i wysyła raport; baza zostaje w wydaniu „data” tego repo. Status ostatniego przebiegu i przycisk „Uruchom cykl teraz” są w tym samym panelu.
- **Ochrona danych:** eksport podglądu web i ruchu do predykcji odmawia zapisu do publicznego repo (dane kont tylko do prywatnych).

### 0.9.0 — 2026-12-21

- **Serwer na VPS (P0-1):** nowa paczka „Serwer Linux” i instalacja jednym poleceniem na Ubuntu 24.04 / Debian 12 — HTTPS (Let's Encrypt), usługa działająca 24/7, poranny cykl o 7:00 bez włączonego komputera, codzienna aktualizacja o 6:30 z kopią bazy, zapora. Aplikacje na komputerach łączą się z serwerem przez „Zmień adres serwera”.
- Reset hasła na serwerze bez pulpitu: `sudo perfo-cli reset-password --email …` (nowe hasło i zdjęcie blokady). Link „Nie pamiętasz hasła?” za serwerem w sieci nie otwiera resetu — działa tylko na komputerze z serwerem.
- Blokada „pobieranie/przeliczanie” działa też między porannym cyklem a serwerem (osobne procesy).

Starsze wersje: [CHANGELOG.md](https://github.com/levelupstudioPL/performance-app-public/blob/main/CHANGELOG.md)
<!-- CHANGELOG:END -->

Pliki `PerfoDailyApp-*`, `latest.yml`, `latest-mac.yml` służą automatycznej aktualizacji aplikacji — nie pobieraj ich ręcznie.

## Po instalacji

1. Serwer otwiera przeglądarkę z kreatorem konta administratora (tylko u prowadzącego).
2. Admin w zakładce **Dane** łączy konto Google (Analytics + Ads), pobiera dane z API lub wgrywa CSV i klika *Przelicz* — pojawia się pierwsza lista.
3. Admin zakłada konta specjalistom i przypisuje im konta reklamowe (x-kom / Neonet).
4. Aplikacja desktopowa: na komputerze serwera łączy się sama, na innych wpisz adres serwera od prowadzącego.
5. Aplikacja aktualizuje się sama (Windows); na macOS pokazuje powiadomienie o nowej wersji z linkiem.

Dane serwera: `%LOCALAPPDATA%\PerfoDaily` (Windows) / `~/Library/Application Support/PerfoDaily` (macOS).

## Typowy dzień specjalisty

1. Rano ikona w zasobniku pokazuje np. „6” — sześć kart na dziś.
2. Otwiera listę: karty posortowane od najważniejszej, z gotowym krokiem do wykonania.
3. Wykonuje poprawki w Google Ads, odhacza *Zrobione*; to, co nie ma sensu — *Nie dotyczy* z powodem (uczy to aplikację, żeby nie wracała z tym samym).
4. Po tygodniu w widoku *Status* widzi, które poprawki zadziałały.
