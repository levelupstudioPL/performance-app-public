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
**Aktualna wersja: 0.8.2** (wszystkie wydania: [Releases](https://github.com/levelupstudioPL/performance-app-public/releases))

| System | Pobierz | Uwagi |
|---|---|---|
| Windows 10/11 | [PerfoDaily-Setup-0.8.2.exe](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.8.2/PerfoDaily-Setup-0.8.2.exe) | Serwer + aplikacja (typ „Serwer + aplikacja” u prowadzącego, „Tylko aplikacja” u specjalistów). SmartScreen: *Więcej informacji → Uruchom mimo to*. |
| macOS Apple Silicon (M1–M4) | [PerfoDaily-0.8.2-mac-arm64.dmg](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.8.2/PerfoDaily-0.8.2-mac-arm64.dmg) | Przeciągnij obie aplikacje do Applications; pierwsze uruchomienie: *prawy klik → Otwórz*. |
| macOS Intel | [PerfoDaily-0.8.2-mac-x64.dmg](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.8.2/PerfoDaily-0.8.2-mac-x64.dmg) | jw. |
<!-- DOWNLOADS:END -->

<!-- CHANGELOG:START — ten blok podmienia automatycznie workflow publikacji; nie edytuj ręcznie -->
## Serwer na VPS (zalecane dla zespołu)

Serwer działa 24/7, poranny cykl o 7:00 nie zależy od żadnego komputera, a aplikacje specjalistów łączą się z nim przez internet (HTTPS).

**Potrzebne:** VPS z Ubuntu 24.04 lub Debian 12 (min. 2 vCPU, 4 GB RAM, 40 GB SSD), subdomena (np. `perfo.twojadomena.pl`) z rekordem **A** wskazującym na IP serwera.

1. Zaloguj się na VPS przez SSH i uruchom:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/levelupstudioPL/performance-app-public/main/install.sh -o install.sh
   sudo bash install.sh perfo.twojadomena.pl
   ```
   Na końcu skrypt poprosi o e-mail i hasło administratora.
2. W Google Cloud (Dane logowania → klient OAuth typu **Aplikacja internetowa**) dodaj URI przekierowania `https://perfo.twojadomena.pl/api/google/callback`.
3. Otwórz `https://perfo.twojadomena.pl`, zaloguj się, w Ustawieniach wpisz klucze i połącz konto Google.
4. W aplikacji na komputerach: ekran logowania → **Zmień adres serwera** → `https://perfo.twojadomena.pl`.

Przydatne polecenia na serwerze: `sudo perfo-cli reset-password --email …` (nowe hasło, zdjęcie blokady), `sudo perfo-update` (aktualizacja teraz), `journalctl -u perfo-daily -f` (logi).

## Historia zmian

### 0.8.2 — 2026-12-21

- Naprawiony „Błąd serwera” przy przeliczaniu listy w trakcie pobierania danych z Google Ads (baza była zajęta przez pobieranie dużego konta). Pobieranie, przeliczanie i poranny cykl idą teraz po kolei; gdy coś już trwa, aplikacja mówi to wprost zamiast pokazywać błąd.

### 0.8.1 — 2026-12-21

- **„Nie pamiętasz hasła? Ustaw nowe”** na ekranie logowania: na komputerze, na którym działa serwer, od razu otwiera ustawianie nowego hasła i zdejmuje blokadę konta po zbyt wielu próbach (na innych komputerach podpowiada, by poprosić administratora).
- Naprawiona niewidoczna ikona Perfo Daily w zasobniku Windows (plik ikony nie trafiał do instalatora).

### 0.8.0 — 2026-12-21

- **Ruch Apple dla aplikacji „Predykcja zakupów”:** po porannym cyklu serwer liczy wyświetlenia kart produktu, koszyki i zakupy z GA4 oraz wyniki Shopping/PMax i wyszukiwane hasła z Google Ads dla linii Apple (iPhone, AirPods, Apple Watch; urządzenia i akcesoria osobno) i wypycha agregat dzień × konto × linia do repo predykcji. Konfiguracja i jednorazowe pobranie historii premier: Ustawienia Google → „Predykcja zakupów”. CLI: `python -m app.cli predykcja-ruch --od 2025-08-01`.
- Token GitHub dla predykcji trzymany w Menedżerze poświadczeń (jak pozostałe sekrety); błąd eksportu widać w alercie porannego cyklu.

### 0.7.0 — 2026-12-17

- **Skrót dnia (P1-6):** na zakładce „Dziś” krótkie podsumowanie poranka — per konto najważniejsza sprawa, zmiana kosztu i przychodu vs średnia 7 dni, praca zespołu i wyniki weryfikacji. Pisze go Claude (gdy jest klucz API, bez danych osobowych), w przeciwnym razie szablon.
- **Raport mailowy (P1-6):** lista mailingowa w Dane → Raport mailowy (odbiorca może dostawać tylko wybrane konto), wysyłka automatycznie po porannym przeliczeniu, test na wybrany adres. Wymaga wpisania serwera poczty (SMTP) i hasła skrzynki.
- **Merchant Center (P1-2):** po wpisaniu ID Merchant Center w Kalibracji konta aplikacja codziennie pobiera dostępność i odrzucenia produktów (Merchant API) — karty „Feed” opierają się na nich zamiast na niepełnych danych z Ads. Nowa reguła: sprzedający produkt odrzucony w Merchant Center. **Po aktualizacji rozłącz i połącz ponownie konto Google** (nowe uprawnienie tylko do odczytu) i włącz „Merchant API” w projekcie Google Cloud.
- **Sekrety w magazynie systemowym (P2-2):** na Windowsie hasła, klucze API i token Google są przechowywane w Menedżerze poświadczeń zamiast w pliku `.env` — przeniesienie odbywa się samo przy pierwszym uruchomieniu. Na macOS plik z uprawnieniami tylko dla właściciela (Pęk kluczy po podpisaniu aplikacji).
- Automatyczne dodawanie nowych kolumn bazy przy aktualizacji (bez utraty danych).

### 0.6.0 — 2026-12-17

- **Performance Max (P1-1):** pobieranie grup plików (asset groups) z kosztami, konwersjami i siłą reklamy. Nowe reguły: słaba siła grupy przy dużym wydatku, grupa poniżej progu opłacalności, grupa wydająca bez konwersji, spadek ROAS grupy.
- **Historia zmian z Google Ads (P1-3):** pobierana codziennie (30 dni wstecz). Nowa reguła „spadek przychodu po zmianie w kampanii” — kto, kiedy i co zmienił, przychód 7 dni przed vs po. Weryfikacja karty pokazuje, czy po „Zrobione” w Ads faktycznie była zmiana (i czyja). Automatyczne zmiany Google są pomijane.
- **Uczciwsza weryfikacja (P2-4):** efekt poprawki jest korygowany o zmianę tej samej metryki u podobnych obiektów, których nikt nie ruszał (grupa kontrolna, min. 5 obiektów) — sezonowość i zmiany całego konta nie udają już sukcesu ani porażki. Nowy wynik: „pogorszenie”.
- **Ceny konkurencji (P1-4):** połączenie z monitoringiem cen x-komu (dopasowanie po SKU). Nowa kategoria kart „Cena”: produkt nierentowny w kampanii i droższy od najtańszej konkurencji o ponad 5% (z informacją, czy to promocja konkurenta). Ustawienia i ręczne pobranie: Dane → Ceny konkurencji.

### 0.5.0 — 2026-12-17

- **Kopie zapasowe bazy:** codziennie przed porannym przeliczeniem (7 ostatnich) i przyciskiem „Zrób kopię teraz” (Dane, admin). Dodatkowa kopia na dysk sieciowy/OneDrive: `BACKUP_COPY_DIR` w `.env`.
- **Dane demo:** ostrzeżenie na koncie z danymi demo i przycisk „Usuń dane demo” (usuwa tylko wygenerowane wiersze i karty z nich policzone). Generowanie demo jest zablokowane, gdy w bazie są prawdziwe dane.
- **Kalibracja konta** (Dane): cele ROAS/CPA z rzeczywistymi wartościami z 28 dni obok, edycja marż kategorii z progiem opłacalności, lista kategorii z największym kosztem do szybkiego dodania, dni promocji jako zakresy (`2026-11-24..2026-12-01`). Naprawione: zmiana numeru usługi GA4 z ekranu konta nie była zapisywana.
- **Alert o porannym cyklu:** baner dla leada/admina i powiadomienie w aplikacji desktopowej, gdy cykl skończył się błędem albo nie było udanego cyklu od ponad doby; lista konkretnych problemów.
- **Trafność reguł** (Reguły): dla każdej reguły ile kart było na liście, zrobionych, odłożonych, odrzuconych (z powodami), trafność i skuteczność po weryfikacji; reguły do przeglądu na górze.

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
